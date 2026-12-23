# Foundation Models and Amazon Bedrock

## Foundation Models

- **Giant, pre-trained transformer models** that get **fine-tuned** for specific tasks, or **applied directly** to new applications.
- Well-known examples outside AWS: **GPT-n** (OpenAI), **Claude** (Anthropic), **DALL-E** (OpenAI/Microsoft), **LLaMA** (Meta), **DeepSeek**, **Nova**.

### Foundation Models Available on AWS (via Bedrock)

| Model | Provider | Strength |
|---|---|---|
| **Jurassic-2** | AI21 Labs | Multilingual LLM for text generation (Spanish, French, German, Portuguese, Italian, Dutch) |
| **Claude** | Anthropic | Conversational LLM - question answering, workflow automation |
| **Stable Diffusion** | stability.ai | Image, art, logo, design generation |
| **Llama** | Meta | General-purpose LLM |
| **Amazon Titan** | Amazon | Text summarization, text generation, Q&A, embeddings, personalization, search |
| **Amazon Nova Pro** | Amazon | Portfolio of LLMs; **Nova Reels** specifically handles video |

## Amazon Bedrock

- An **API for generative AI foundation models** - invoke chat, text, or image models through one consistent interface.
- Use **pre-built** models, **your own fine-tuned** versions, or **entirely your own models**.
- **Third-party models bill you through AWS**, via their own pricing - Bedrock is the billing/access layer, not necessarily the pricing-setter for every model.
- Supports **RAG** (Retrieval-Augmented Generation) and **LLM agents** natively.
- **Serverless** - no infrastructure to provision.
- Can **integrate with SageMaker Canvas** - Canvas users can tap Bedrock/JumpStart foundation models directly.

### The Bedrock API Endpoints

Bedrock is split across **four distinct API endpoint groups**, each with a different job:

| Endpoint | Purpose | Key Actions |
|---|---|---|
| **`bedrock`** | Manage, deploy, train models | Model/console-level management |
| **`bedrock-runtime`** | **Perform inference** - execute prompts, generate embeddings | `Converse`, `ConverseStream`, `InvokeModel`, `InvokeModelWithResponseStream` |
| **`bedrock-agent`** | Manage, deploy, train **LLM agents and knowledge bases** | Agent/knowledge-base configuration |
| **`bedrock-agent-runtime`** | **Perform inference against agents and knowledge bases** | `InvokeAgent`, `Retrieve`, `RetrieveAndGenerate` |

> **Exam tip:** the **`-runtime`** suffix is the tell for "this one actually executes a prompt/query" vs. the **non-runtime** version, which is for **management/configuration**. `bedrock-runtime` for raw model inference, `bedrock-agent-runtime` for agent/knowledge-base inference - mixing these up is a common exam trap.

### IAM Permissions

- Must be used with an **IAM user** (or role) - **not the root account**.
- The caller needs relevant Bedrock permissions - managed policies: **`AmazonBedrockFullAccess`** or **`AmazonBedrockReadOnly`**.

### Model Access

- AWS has been **phasing out the need to explicitly request access** to specific models before use.
- Always check current **pricing** before using a model - `aws.amazon.com/bedrock/pricing` - since third-party model pricing varies and is billed through Bedrock.

### Playgrounds

- Bedrock provides **"playground" environments**: **Chat**, **Text**, and **Images** - interactive spaces to try prompts against a model before building anything.
- Requires model access first (usually already granted given the access-phase-out above).
- Also useful for **evaluating your own custom or imported models**, not just AWS-hosted ones.

## Exam Tips / Gotchas

- **Foundation Models** are the giant pre-trained base; **Bedrock** is AWS's managed API surface for using/customizing them - don't conflate the model itself with the service that serves it.
- Remember the **four-endpoint split**: `bedrock` (manage models) / `bedrock-runtime` (run models) / `bedrock-agent` (manage agents+KBs) / `bedrock-agent-runtime` (run agents+KBs).
- Bedrock is **serverless and third-party-inclusive** - you're not managing infrastructure, and non-Amazon models (Claude, Llama, Jurassic-2, Stable Diffusion) still bill through your AWS account.
- Root account should **never** be the one calling Bedrock - always an IAM user/role with `AmazonBedrockFullAccess` or `AmazonBedrockReadOnly`.

## Related

- [Fine-Tuning and Model Customization](04-Fine-Tuning-and-Model-Customization.md)
- [Retrieval Augmented Generation](05-Retrieval-Augmented-Generation.md)
- [Amazon SageMaker Fundamentals](01-Amazon-SageMaker-Fundamentals.md)
- [AWS IAM](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-IAM.md)
- [Machine Learning Comparisons & Tradeoffs](Machine-Learning-Comparisons-Tradeoffs.md)
