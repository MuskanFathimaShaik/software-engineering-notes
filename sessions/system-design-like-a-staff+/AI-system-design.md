# AI System Design

## 1. What is AI System Design?

AI System Design is the process of designing systems around AI models to make them **reliable, safe, scalable, and cost-effective**.

Unlike traditional software, AI models can produce different outputs for the same input. Therefore, AI systems need additional mechanisms to control, evaluate, and improve their behavior.

## 2. AI vs. Traditional System Design

| Dimension | Traditional Systems | AI Systems |
|---|---|---|
| Behavior | Mostly deterministic | Probabilistic |
| Feedback | Monitor application health | Continuously evaluate answer quality |
| Data | Databases and APIs | Also embeddings, vector databases, and knowledge pipelines |
| Control | Validate inputs | Validate inputs and outputs using guardrails |

## 3. Four Key Differences

### 3.1 Behavior: Deterministic vs. Probabilistic

- **Deterministic:** Same input under the same conditions produces the same output.
- **Probabilistic:** AI can produce different responses for the same input depending on context, model configuration, and randomness.

Ways to manage variability:
- Temperature tuning.
- Prompt templates.
- Response validators.
- Structured outputs (e.g., JSON).

**Key takeaway:** We cannot guarantee identical AI responses, but we can constrain and validate their behavior.

### 3.2 Feedback: One-time Deployment vs. Continuous Evaluation

Traditional systems focus on uptime, errors, and response time.

AI systems also need continuous evaluation of answer quality.

Important metrics:
- Accuracy: Are answers correct?
- Hallucination rate: How often does AI generate unsupported information?
- Bias: Does the system produce unfair results?
- Data drift: Have real-world data patterns changed?
- Latency: How long does a response take?
- Cost per query: How much does each request cost?

AI improvement cycle:

**Deploy → Monitor → Evaluate → Improve → Redeploy**

Improvements may involve updating prompts, knowledge sources, retrieval logic, or retraining the model.

**Key takeaway:** An AI system must remain useful and accurate after deployment, not just stay online.

### 3.3 Data: Static Inputs vs. Embedded Knowledge

AI systems depend heavily on the quality, freshness, and organization of their data.

Important concepts:

- **Embeddings:** Numerical representations of information that capture semantic meaning.
- **Vector Database:** Stores and searches embeddings based on semantic similarity.
- **Fine-tuning:** Further trains an existing model using selected examples to adapt its behavior or capabilities.
- **Data Pipeline:** Processes, cleans, updates, and prepares data for AI systems.
- **Data Lineage:** Tracks where data comes from and how it changes.

Example: When an internal company policy changes, the system should update the relevant document embeddings so the AI can retrieve current information.

**Key takeaway:** Data pipelines and knowledge management are important parts of AI architecture.

### 3.4 Control: Input Validation vs. Output Guardrails

Traditional applications validate inputs before processing.

AI applications must also validate generated outputs because model responses are less predictable.

**Guardrails:** Mechanisms that constrain, check, or reject AI behavior to reduce unsafe, incorrect, or out-of-scope responses.

Types of guardrails:
- Policy checks: Prevent prohibited responses or actions.
- Schema validation: Ensure outputs follow expected structures.
- Content filters: Detect unsafe or inappropriate content.
- Domain restrictions: Keep responses within the intended scope.
- Human escalation: Send uncertain or sensitive cases to a human.

**Key takeaway:** Validate both inputs and AI-generated outputs. Guardrails reduce risk but cannot guarantee perfect safety or correctness.

## 4. Example: AI-Powered Support Assistant

**Problem:** A product team wants an AI assistant to reduce customer support tickets.

### Define measurable goals (SLOs)

Example targets:
- 95% of answers should be grounded in internal documentation.
- Hallucination rate should remain below 5%.

These are illustrative targets, not universal standards.

### Architectural decisions

- **RAG:** Retrieves relevant internal documents and supplies them to the AI model as context.
- **Vector Database:** Stores and searches document embeddings.
- **Guardrails:** Checks generated responses for safety and correctness requirements.
- **Observability:** Tracks answer quality, data freshness, latency, cost, and user feedback.

### Business impact

Measure:
- Support tickets avoided.
- Human escalation rate.
- Answer quality.
- Cost per query.
- Response latency.

**Key takeaway:** A successful AI system must generate useful answers safely, reliably, and at a cost the business can justify.

## 5. Three Types of AI System Design

### 5.1 Machine Learning (ML) Systems

**Purpose:** Learn patterns from historical data to make predictions or classifications.

Examples:
- Fraud detection.
- Customer churn prediction.
- Sales forecasting.
- Product recommendations.

Focus areas:
- Data collection and labeling.
- Model training and deployment.
- Model evaluation.
- A/B testing.
- Model drift detection.

Common evaluation metrics: Precision, Recall, and AUC.

### 5.2 Generative AI Systems

**Purpose:** Generate new content based on instructions and available context.

Examples:
- Chatbots.
- AI coding assistants.
- Document summarization.
- Image generation.
- Customer support assistants.

Focus areas:
- Prompt engineering.
- Context management.
- RAG and embeddings.
- Output guardrails.
- Token usage, latency, and cost.

### 5.3 Agentic AI Systems

**Purpose:** Plan tasks, call tools, interact with APIs, and execute multi-step workflows.

Example: An ERP assistant prepares a purchase order by:
1. Searching approved suppliers.
2. Retrieving product information.
3. Checking availability.
4. Preparing the purchase order.
5. Requesting user approval.
6. Creating the purchase order after authorization.

Focus areas:
- Tool orchestration (functions and APIs).
- State management and memory.
- Multi-step workflows.
- Permissions and safety controls.
- Preventing unintended actions and endless execution loops.

### Comparison

| Type | Main Purpose | Example |
|---|---|---|
| Machine Learning | Predict or classify | Predict customer churn |
| Generative AI | Generate content | Summarize sales reports |
| Agentic AI | Plan and execute actions | Prepare a purchase order |

## 6. Which Skills Should a Staff+ Engineer Learn?

A Staff+ engineer needs broad understanding across all three areas, with deeper expertise depending on the organization's requirements.

- **ML:** Understand data pipelines, model training, evaluation, and drift.
- **Generative AI:** Understand prompts, RAG, embeddings, guardrails, and token costs.
- **Agentic AI:** Understand tool calling, workflow orchestration, state, permissions, and safety.

The goal is to understand how these systems work, where they fail, and how to make architectural decisions.

## 7. Important Terminology

| Term | Meaning |
|---|---|
| Deterministic | Same input and conditions produce the same output |
| Probabilistic | Output involves uncertainty or randomness |
| Temperature | Controls randomness in AI-generated responses |
| Embeddings | Numerical representations of information |
| Vector Database | Stores and searches embeddings |
| RAG | Retrieves relevant information and provides it as context to an AI model |
| Hallucination | AI generates information unsupported by reliable evidence |
| Guardrails | Mechanisms that constrain and validate AI behavior |
| Model Drift | Model performance changes as real-world data or patterns change |
| Observability | Monitoring system health, AI quality, performance, and cost |
| Fine-tuning | Further training a model on selected examples |

## 8. Staff+ Engineering Mindset

- Design the complete system, not just the AI model.
- Anticipate unpredictable model behavior.
- Continuously evaluate AI quality after deployment.
- Keep knowledge sources accurate and up to date.
- Apply output guardrails and appropriate permissions.
- Balance reliability, safety, latency, and cost.
- Choose architecture based on actual product requirements.

**Final takeaway:** AI System Design is about building reliable systems around probabilistic models. Understand how behavior, feedback, data, and control differ from traditional software, and learn to recognize the trade-offs across ML, Generative AI, and Agentic AI.