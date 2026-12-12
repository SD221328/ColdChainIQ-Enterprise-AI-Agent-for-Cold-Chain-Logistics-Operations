# ColdChain IQ -Enterprise AI Agent for Cold Chain Logistics Operations
### Agentic AI | LangGraph | RAG | SQL Server | Streamlit | AWS

An AI-powered logistics assistant that enables control-tower operators to interact with fleet telemetry using natural language, retrieve relevant operational policies, and identify potential cold-chain compliance risks.

---

## 1. Project Overview

Logistics companies manage large volumes of fleet data, including GPS coordinates, vehicle temperatures, delivery schedules, route conditions, and shipment risks.

Traditional monitoring systems often rely on static dashboards and manual SQL queries, making it difficult for operators to quickly identify operational issues and consult compliance documentation.

This project demonstrates an **Agentic AI-powered logistics assistant** that integrates structured fleet data, Standard Operating Procedures (SOPs), and external weather information into a unified natural-language interface.

The assistant can:
- Query fleet telemetry using natural-language questions.
- Retrieve relevant SOP documentation through Retrieval-Augmented Generation (RAG).
- Fetch external weather information using the Open-Meteo API.
- Identify potential temperature and route-related compliance risks.
- Generate context-grounded operational recommendations.
- Maintain conversation state and record agent activity.

## 2. System Architecture

The application follows a three-layer architecture:

1. **Presentation Layer – Streamlit**
   - Interactive chat interface.
   - Displays agent responses and execution details.

2. **Orchestration Layer – LangGraph**
   - ReAct-based agent orchestration.
   - Conditional tool execution and routing.
   - Conversation state management using MemorySaver.

3. **Data and Tool Layer**
   - SQL Server: Fleet telemetry and shipment information.
   - Pinecone: SOP document embeddings and semantic retrieval.
   - Open-Meteo: External weather information.

### Architecture Diagram

```mermaid
flowchart TD
    A[Control Tower Operator] --> B[Streamlit Interface]
    B --> C[LangGraph ReAct Agent]

    C --> D{Tool Selection}

    D --> E[SQL Server Fleet Tool]
    D --> F[Pinecone SOP RAG Tool]
    D --> G[Open-Meteo Weather Tool]

    E --> H[Fleet Telemetry]
    F --> I[SOP Documents]
    G --> J[Weather Information]

    H --> K[Agent Reasoning]
    I --> K
    J --> K

    K --> L[Operational Recommendations]
    L --> B

    C --> M[Audit Logging]
```

## 3. Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Agent Framework | LangGraph |
| Agent Architecture | ReAct |
| LLM | DeepSeek |
| Database | Microsoft SQL Server |
| Vector Database | Pinecone |
| Embeddings | Sentence Transformers |
| RAG | Semantic Search |
| Weather API | Open-Meteo |
| User Interface | Streamlit |
| State Management | LangGraph MemorySaver |
| CI/CD | GitHub Actions |
| Cloud Deployment | AWS EC2 |

## 4. Key Features

### A. Natural-Language Fleet Analytics

Integrated SQL Server with the AI agent to retrieve fleet and shipment information without requiring operators to manually write SQL queries.

The database contains operational fields such as:
- GPS coordinates and vehicle locations.
- IoT temperature readings.
- Fuel consumption and ETA.
- Traffic and port congestion.
- Route risk and delivery disruptions.
- Supplier and driver-related information.

A dedicated database view, `FDE_views.vw_active_fleet`, provides an approved interface to active fleet information.

### B. SOP-Based Retrieval-Augmented Generation

Developed a document retrieval pipeline to make operational policies accessible to the AI agent.

**Workflow:**

1. Ingest SOP documents.
2. Extract and process document content.
3. Split documents into chunks.
4. Generate embeddings.
5. Store embeddings in Pinecone.
6. Retrieve the top-2 relevant chunks for a user query.
7. Provide retrieved policy context to the agent for grounded responses.

The demo SOP includes the following operational rules:

| Scenario | Configured SOP |
|---|---|
| Fresh perishables | Maintain temperature between 0°C and 4°C |
| Temperature above 4°C | Contact the driver and activate auxiliary cooling |
| ETA delay above 1 hour | Divert to emergency cold storage |
| Congestion severity above 7 | Divert active shipments |

*These are the example operational policies configured for this project, not universal cold-chain regulations.*

### C. External Weather Intelligence

Integrated the Open-Meteo API to retrieve weather information using geographical coordinates.

The agent uses:
- Ambient temperature.
- Wind speed.
- Location-based weather information.

The demonstration includes a simple congestion heuristic:

- Wind speed above 10 km/h → congestion index of 8.5.
- Wind speed at or below 10 km/h → congestion index of 2.5.

**Note:** This is a demonstration heuristic, not a trained or validated traffic-prediction model.

### D. Agent Orchestration with LangGraph

Implemented a ReAct-style agent using LangGraph.

The agent:
- Interprets user queries.
- Determines which tools are required.
- Executes the selected tools.
- Uses retrieved information for further reasoning.
- Produces a consolidated response.
- Maintains conversation state through MemorySaver.

Conditional routing enables the agent to call tools only when required.

### E. Database Security and Audit Logging

Implemented database-level access controls using a dedicated read-only database role.

Key considerations:
- Restrict access to approved database views.
- Avoid granting unnecessary write permissions.
- Record agent activities and tool execution details.
- Maintain an audit trail of operational interactions.

### F. Streamlit Interface and Cloud Deployment

Built a Streamlit-based interface for interacting with the agent.

Configured a GitHub Actions workflow using `workflow_dispatch` to automate deployment to an AWS EC2 Ubuntu instance over SSH.

The deployment workflow includes:
1. Checking out the repository.
2. Connecting to the EC2 instance.
3. Pulling the latest code.
4. Activating the Python virtual environment.
5. Restarting the Streamlit application.

## 5. Functional Testing and Results

The system was tested using simulated logistics scenarios to evaluate tool integration, retrieval, and agent reasoning.

### Test Case 1: Temperature Compliance – Los Angeles

**Query:** Find active shipments near Los Angeles, check local weather, and identify whether cargo temperatures violate the configured SOP.

**Observed result:**
- The agent retrieved active fleet information from SQL Server.
- A shipment temperature of **-8.3°C** was identified.
- The configured acceptable range was 0–4°C.
- The agent flagged potential freezing damage and overcooling risk.
- SOP context was retrieved to support the compliance assessment.

### Test Case 2: Weather Intelligence

**Observed API output:**

| Parameter | Result |
|---|---:|
| Ambient temperature | 25.3°C |
| Wind speed | 13.9 km/h |
| Configured congestion index | 8.5/10 |
| Wind threshold | 10 km/h |

Since the observed wind speed exceeded the configured threshold, the demonstration heuristic assigned a high congestion index.

### Test Case 3: Missing Data – Miami

**Query:** Identify the current Miami port congestion index and determine the relevant SOP action.

**Observed result:**
- No active Miami shipments were found.
- No corresponding Miami congestion index was available.
- The nearest identified fleet units were approximately 500 km north of Miami.
- The agent communicated the lack of supporting data instead of fabricating a congestion value.

### Results Summary

| Evaluation | Observed Outcome |
|---|---|
| SQL Server integration | Successful functional test |
| SOP retrieval | Top-2 context retrieval |
| Weather API integration | Successful functional test |
| Temperature risk detection | -8.3°C violation identified |
| Missing-data handling | No unsupported Miami index generated |
| Streamlit interface | Implemented |
| AWS deployment workflow | Configured |

*These are scenario-based functional test observations. No model accuracy, precision, recall, F1-score, response-latency benchmark, or quantified business-impact measurement was reported.*

## 6. Project Workflow

```text
Raw Logistics Dataset
        |
        v
SQL Server Database
        |
        v
Approved Fleet Database Views
        |
        +--------------------+
        |                    |
        v                    v
   Fleet SQL Tool       SOP Documents
        |                    |
        |                    v
        |               Embeddings
        |                    |
        |                    v
        |                 Pinecone
        |                    |
        +---------+----------+
                  |
                  v
           LangGraph Agent
                  |
          Open-Meteo API
                  |
                  v
         Agent Reasoning
                  |
                  v
       Operational Recommendations
                  |
                  v
          Streamlit Interface
                  |
                  v
          AWS EC2 Deployment
```

## 7. Installation and Setup

### Prerequisites

- Python 3.10+
- Microsoft SQL Server
- Pinecone account and API key
- LLM API credentials
- AWS EC2 instance (optional, for deployment)
- Git

### Step 1: Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_PROJECT_FOLDER>
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Activate it on Linux/macOS:

```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root.

```env
# LLM Configuration
DEEPSEEK_API_KEY=your_deepseek_api_key

# Pinecone Configuration
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=your_index_name

# SQL Server Configuration
DB_SERVER=your_server
DB_NAME=your_database
DB_USERNAME=your_read_only_username
DB_PASSWORD=your_password
```

Use the actual environment variable names expected by your implementation. Never commit API keys, database passwords, or SSH private keys to GitHub.

### Step 5: Run the Application

```bash
streamlit run app.py
```

Replace `app.py` with the actual Streamlit entry-point filename if it differs in your repository.

## 8. Deployment

The application includes a GitHub Actions workflow for manual deployment to AWS EC2.

Configure the required GitHub environment secrets:

- `EC2_HOST`
- `EC2_USER`
- `EC2_SSH_KEY`

The workflow connects to the EC2 instance, updates the application code, activates the virtual environment, and restarts the Streamlit service.

Ensure that the EC2 security group, SSH access, application dependencies, and environment variables are configured appropriately before deployment.

## 9. Limitations and Future Improvements

- **Validated congestion prediction:** Replace the demonstration wind-speed heuristic with a model trained on historical traffic and weather data.
- **Evaluation:** Introduce quantitative RAG evaluation, tool-selection accuracy, hallucination checks, and response-latency benchmarks.
- **Scalability:** Optimize infrastructure resources and application deployment for larger workloads.
- **Observability:** Add structured monitoring, error tracking, and performance metrics.
- **Security:** Strengthen secret management, access controls, and tamper-evident audit logging.
- **Data freshness:** Connect the system to continuously updated fleet telemetry rather than relying solely on the historical dataset.

## 10. Learning Outcomes

- Building tool-using AI agents with LangGraph.
- Integrating LLMs with structured SQL databases.
- Implementing document-based RAG with Pinecone.
- Designing natural-language interfaces for enterprise data.
- Applying database access controls and audit logging.
- Integrating external APIs into agent workflows.
- Deploying Python applications using GitHub Actions and AWS EC2.

---

**Project Category:** Agentic AI | Retrieval-Augmented Generation | AI Forward Deployed Engineering

