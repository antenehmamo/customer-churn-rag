# customer-churn-rag

A retrieval-augmented generation (RAG) pipeline for customer-churn analysis, built on AWS CDK (Java). Support tickets, call transcripts, and churn reports dropped into S3 are automatically chunked, embedded, and indexed into a Bedrock Knowledge Base, which a query API uses to answer questions with grounded, cited responses.

## Architecture

```mermaid
flowchart TB
    subgraph Ingestion["Document ingestion"]
        direction LR
        Docs["Support tickets,<br/>call transcripts,<br/>churn reports"] -->|upload| S3[("S3 Bucket<br/>ChurnDocumentsBucket")]
        S3 -->|"ObjectCreated event"| IngestFn["IngestTriggerFunction<br/>Java Lambda"]
        IngestFn -->|"StartIngestionJob"| KB
    end

    subgraph KBCore["Bedrock Knowledge Base"]
        KB{{"Knowledge Base<br/>customer-churn-knowledge-base"}}
        Titan["Titan Embed Text v2<br/>embedding model"]
        KB --> Titan
        KB --> OSS[("OpenSearch Serverless<br/>vector collection<br/>churn-rag-kb")]
    end

    IndexFn["VectorIndexCreatorFunction<br/>Python Lambda,<br/>CloudFormation custom resource"] -.->|"creates k-NN index<br/>at deploy time"| OSS

    subgraph QueryFlow["Query"]
        direction LR
        Client(["Client"]) -->|"POST /query"| API["HTTP API<br/>API Gateway v2"]
        API --> QueryFn["QueryFunction<br/>Java Lambda"]
        QueryFn -->|"RetrieveAndGenerate"| KB
        KB -->|"retrieved chunks"| Nova["Amazon Nova Lite<br/>generation model"]
        Nova -->|"grounded answer"| QueryFn
        QueryFn -->|"answer + sessionId"| Client
    end
```

**Ingestion path:** documents land in the `ChurnDocumentsBucket`, which triggers `IngestTriggerFunction` on every `ObjectCreated` event. It calls `bedrock:StartIngestionJob`, and the Knowledge Base chunks the new documents (fixed-size, 500 tokens, 20% overlap), embeds them with Titan Embed Text v2, and writes the vectors into the OpenSearch Serverless collection.

**Query path:** a client calls `POST /query` on the HTTP API with `{ "question": "..." }`. `QueryFunction` forwards it to Bedrock's `RetrieveAndGenerate`, which retrieves the most relevant chunks from the Knowledge Base and generates a grounded answer with Amazon Nova Lite.

**Index bootstrap:** CloudFormation has no native resource for an OpenSearch Serverless vector index, so `VectorIndexCreatorFunction` (Python) is invoked once at deploy time via a custom resource to create the k-NN index the Knowledge Base depends on.

## Project structure

```
src/main/java/com/example/churnrag/
├── ChurnRagApp.java              # CDK app entrypoint
├── ChurnRagStack.java            # Full stack definition
└── lambda/
    ├── IngestTriggerHandler.java # S3 -> StartIngestionJob
    └── QueryHandler.java         # POST /query -> RetrieveAndGenerate
lambda/index-creator/index.py     # CFN custom resource: creates the OpenSearch Serverless vector index
```

## Deploying

Requires Node 18+ (for the AWS CDK CLI) and Java 21.

```bash
npm install -g aws-cdk

./gradlew lambdaJar   # builds the fat jar deployed as the Lambda handlers' code
cdk synth              # validate the stack
cdk deploy              # deploy to your configured AWS account/region
```

`lambdaJar` is deliberately separate from the `shadowJar` task that packages the CDK app itself (`./gradlew run`) — bundling `aws-cdk-lib` into the deployed Lambda artifact pushes it past Lambda's 250MB unzipped size limit.

## Usage

```bash
curl -X POST "$API_ENDPOINT/query" \
  -H "Content-Type: application/json" \
  -d '{"question": "Why are enterprise customers churning this quarter?"}'
```

Upload documents to the `ChurnDocumentsBucket` (see the `DocumentBucketName` stack output) to add them to the knowledge base — ingestion kicks off automatically.

## Example queries

Tested against a real deployment with one sample support ticket ingested (a customer hit
with a 40% invoice increase from an unannounced plan auto-upgrade, now evaluating
competitors). Responses below are real output, not illustrative.

**Grounded, with full context:**

```bash
curl -X POST "$API_ENDPOINT/query" \
  -H "Content-Type: application/json" \
  -d '{"question": "Which ticket number is this about?"}'
```
```
The ticket number in question is 4471. This ticket pertains to a customer from Example
Corp, who reported a 40% increase in their monthly invoice due to an automatic plan tier
upgrade, without prior notice. The customer expressed dissatisfaction with the lack of
advance notice and mentioned they are evaluating competitors and considering cancellation
if pricing transparency does not improve. The resolution provided a partial credit and
explained the auto-upgrade policy, but the customer remains unsatisfied. The root cause
category is billing transparency/surprise charges, and the churn risk is high.
```

**Correctly declines to fabricate a detail that isn't in the source document:**

```bash
curl -X POST "$API_ENDPOINT/query" \
  -H "Content-Type: application/json" \
  -d '{"question": "How much was the credit the customer received?"}'
```
```
The search results do not provide specific information about the amount of credit the
customer received. The resolution only mentions that a partial credit was issued, but the
exact amount is not specified. Therefore, I cannot provide the exact amount of credit the
customer received based on the available information.
```

**Correctly declines on an out-of-scope question rather than hallucinating:**

```bash
curl -X POST "$API_ENDPOINT/query" \
  -H "Content-Type: application/json" \
  -d '{"question": "What is the customer'"'"'s phone number?"}'
```
```
The model cannot find sufficient information to answer the question about the customer's
phone number. The provided search result does not include any details about the
customer's contact information.
```

### Known quirk: Nova Lite scaffolding leak on some direct-lookup phrasings

A handful of short, direct-lookup questions reliably produce a malformed answer where
Nova Lite leaks what looks like internal tool-call scaffolding ahead of (or instead of)
an actual answer, e.g. asking `"What is the support ticket number?"` verbatim returns:

```
Action: GlobalDataSource.search(query="What is the support ticket number?")

Response: Support Ticket #4471
```

Rephrasing fixes it reliably (`"Which ticket number is this about?"` above answers
cleanly), and most phrasings never trigger it at all. This looks like a model-level quirk
tied to Nova Lite being a lightweight model, not a bug in the retrieval/generation wiring
-- worth knowing about if you see oddly-formatted answers rather than assuming the
pipeline is broken.
