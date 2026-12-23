# 🚚 Cold-Chain Logistics AI Assistant

An AI-powered logistics intelligence and dispatch assistant that combines fleet telemetry, real-time weather information, and operational Standard Operating Procedures (SOPs) to help dispatchers monitor shipments, identify cargo-temperature violations, and make informed decisions.

## 📌 Project Overview

Managing temperature-sensitive shipments requires continuous monitoring of vehicle conditions, environmental factors, and compliance with operational guidelines.

This project addresses these challenges by building an autonomous AI-powered dispatch assistant that:

- Retrieves fleet and shipment information from Microsoft SQL Server.
- Monitors cargo-temperature conditions against SOP requirements.
- Integrates real-time weather information for shipment locations.
- Uses Retrieval-Augmented Generation (RAG) to retrieve relevant operational guidelines.
- Applies secure, read-only database access for AI agents.
- Maintains an audit trail of agent decisions and tool executions.
- Provides an interactive dispatcher interface using Streamlit.

## 🏗️ System Architecture

**High-level workflow:**

1. **Legacy Data Ingestion:** Historical fleet data is ingested into Microsoft SQL Server 2022 running inside Docker.
2. **SOP Ingestion:** Operational documents are processed and stored in Pinecone for semantic retrieval.
3. **Secure Data Access:** SQL views expose approved fleet information while restricting direct access to raw legacy tables.
4. **AI Agent Orchestration:** LangGraph coordinates the agent's reasoning and tool execution.
5. **External API Integration:** The agent retrieves local weather information to evaluate shipment risks.
6. **Audit Logging:** Agent activities and tool executions are recorded in SQL Server.
7. **Dispatcher Interface:** Streamlit provides an interactive interface for querying fleet conditions and receiving AI-generated insights.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| AI Orchestration | LangGraph |
| LLM Integration | Large Language Models |
| Database | Microsoft SQL Server 2022 |
| Vector Database | Pinecone |
| Retrieval | RAG (Retrieval-Augmented Generation) |
| Containerization | Docker |
| Cloud Infrastructure | AWS EC2 |
| External Integration | Weather API |
| Frontend | Streamlit |
| Deployment | Ubuntu, systemd |

## 📂 Project Structure

```text
cold-chain-logistics-ai-assistant/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── .streamlit/
│   └── config.toml
│
├── Misc/
│   └── Materials/
│
├── data/
│   ├── cache/
│   ├── policy/
│   ├── raw/
│   └── source/
│
├── docs/
│   └── instrutions.md
│
├── scripts/
│   ├── ingest_legacy_data.py
│   ├── ingest_sop_pinecone.py
│   └── setup_security_and_view.sql
│
├── src/
│   ├── agent_tools.py
│   ├── orchestrator.py
│   ├── prompts/
│   │   └── system_prompt.txt
│   └── ui.py
│
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.10+
- Docker
- Microsoft SQL Server 2022
- Pinecone account and API key
- Weather API credentials
- AWS EC2 instance (for cloud deployment)

### 1. Clone the Repository

```bash
git clone https://github.com/sankhlashubham30/cold-chain-logistics-ai-assistant.git

cd cold-chain-logistics-ai-assistant
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```powershell
venv\Scripts\activate
```

**Linux/macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root and configure the required credentials.

```env
# SQL Server Configuration
DB_SERVER=localhost
DB_PORT=1433
DB_NAME=master
DB_USER=your_database_username
DB_PASSWORD=your_database_password

# Pinecone Configuration
PINECONE_API_KEY=your_pinecone_api_key

# LLM Configuration
LLM_API_KEY=your_llm_api_key

# Weather API Configuration
WEATHER_API_KEY=your_weather_api_key
```

Use the actual variable names expected by the Python scripts. Never commit your `.env` file or expose real credentials.

### 5. Start SQL Server Using Docker

```bash
docker run -d \
  --name legacy-mssql \
  -e ACCEPT_EULA=Y \
  -e MSSQL_SA_PASSWORD="YOUR_STRONG_PASSWORD" \
  -p 1433:1433 \
  -v mssql_data:/var/opt/mssql \
  mcr.microsoft.com/mssql/server:2022-latest
```

### 6. Ingest Legacy Fleet Data

```bash
python scripts/ingest_legacy_data.py
```

This script loads the historical fleet dataset into the SQL Server database.

### 7. Ingest SOP Documents into Pinecone

```bash
python scripts/ingest_sop_pinecone.py
```

This processes operational guidelines and makes them available for semantic retrieval.

### 8. Configure Database Security

Execute:

```text
scripts/setup_security_and_view.sql
```

This configures restricted database access and the approved fleet data view for the AI agent.

### 9. Run the AI Agent

Run the agent tools and orchestrator:

```bash
python src/agent_tools.py
python src/orchestrator.py
```

### 10. Launch the Streamlit Application

```bash
streamlit run src/ui.py
```

Open the local application at:

```text
http://localhost:8501
```

## 🤖 Example Dispatcher Queries

### 1. Shipment Temperature Risk Analysis

```text
Find any active shipments near Los Angeles
(Latitude ~33.8, Longitude ~-118.1).

Check the local weather there, and tell me if the
current cargo temperature violates the SOP
for fresh perishables.
```

**Expected workflow:**
- Retrieve relevant active shipment records.
- Fetch local weather conditions.
- Retrieve applicable SOP temperature requirements.
- Compare shipment temperature with the relevant limits.
- Generate an explanation and identify potential risks.

### 2. Operational Knowledge Query

```text
I'm a new dispatcher on the night shift.
Can you quickly explain the difference between
a Tier 1 and Tier 2 escalation?
```

The agent can retrieve relevant operational guidelines from the SOP knowledge base to answer the question.

## 🔐 Security & Access Control

Security is an important part of this project.

- Raw legacy database tables are restricted from direct agent access.
- Dedicated database credentials provide controlled access.
- Approved SQL views expose the required fleet information.
- The agent is designed with read-only access to operational data.
- A dedicated audit table records agent activity and tool execution.
- API keys and database credentials are managed through environment variables.

## ☁️ AWS Deployment

The application can be deployed on an Ubuntu-based AWS EC2 instance.

Deployment involves:

1. Provisioning an EC2 instance.
2. Installing Python, Docker and required dependencies.
3. Configuring the SQL Server ODBC driver.
4. Cloning the GitHub repository.
5. Creating a Python virtual environment.
6. Installing project dependencies.
7. Configuring Streamlit as a systemd service.
8. Starting the service and configuring appropriate network access.

Default Streamlit port:

```text
8501
```

Ensure the EC2 security group allows only the intended application traffic. Avoid exposing SQL Server port 1433 publicly.

## 🎯 Key Learning Outcomes

- Building AI agents with LangGraph.
- Integrating LLMs with structured and unstructured data.
- Implementing RAG using Pinecone.
- Connecting Python applications with Microsoft SQL Server.
- Designing database access control and audit logging.
- Integrating external APIs into AI workflows.
- Containerizing database services using Docker.
- Deploying Python applications on AWS EC2.

## 👨‍💻 Author

**Shubham Sankhla**

- GitHub: [@sankhlashubham30](https://github.com/sankhlashubham30)
- LinkedIn: [sankhlashubham30](https://www.linkedin.com/in/sankhlashubham30/)

---

⭐ If you find this project interesting, consider giving the repository a star!
