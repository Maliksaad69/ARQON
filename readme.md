# ARQON
### Observe. Diagnose. Resolve.

**ARQON** is an open-source, self-hosted AI-powered infrastructure operations platform designed to monitor, investigate, diagnose, and resolve issues across locally running infrastructure.

It combines real-time system monitoring with autonomous AI agents to identify problems, investigate their root causes, and recommend or execute controlled remediation actions.

## Key Features

- **System Monitoring:** Monitor CPU, memory, disk, network, processes, and system health.
- **Container Monitoring:** Monitor Docker containers, resource usage, health, restarts, and logs.
- **Application Monitoring:** Monitor application availability, HTTP status codes, response times, and service health.
- **Security Monitoring:** Identify suspicious processes, exposed ports, and potential security issues.
- **AI-Powered Investigation:** Specialized agents investigate detected issues and analyze relevant evidence.
- **Root Cause Analysis:** Identify potential causes of infrastructure and application failures.
- **Automated Remediation:** Generate corrective action plans and execute approved operations.
- **Incident Management:** Track incidents, investigation results, remediation actions, and resolution status.
- **Local LLM Integration:** Run AI models locally without depending on paid external AI APIs.

## Architecture

ARQON follows an agent-based architecture using LangGraph to coordinate specialized agents.

```text
Local Infrastructure
        |
        v
Monitoring Engine
        |
        v
Incident Detection
        |
        v
Supervisor Agent
        |
        +----------------------+
        |          |           |
        v          v           v
     System   Container   Application
     Agent      Agent       Agent
        |          |           |
        +----------+-----------+
                   |
                   v
             RCA Agent
                   |
                   v
         Remediation Agent
                   |
                   v
          Approval & Execution
                   |
                   v
           Health Verification
                   |
                   v
          Incident Resolution
```

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Agent Orchestration | LangGraph |
| LLM Runtime | Ollama |
| LLM Integration | LangChain |
| System Monitoring | psutil |
| Container Monitoring | Docker SDK |
| Database | PostgreSQL |
| Frontend | React |

## Project Structure

```text
ARQON/
│
├── backend/
│   ├── main.py
│   ├── config.py
│   ├── llm.py
│   │
│   ├── agents/
│   │   ├── supervisor.py
│   │   ├── system_agent.py
│   │   ├── container_agent.py
│   │   ├── application_agent.py
│   │   ├── security_agent.py
│   │   ├── rca_agent.py
│   │   └── remediation_agent.py
│   │
│   ├── monitoring/
│   │   ├── system.py
│   │   ├── docker.py
│   │   ├── application.py
│   │   └── security.py
│   │
│   ├── incidents/
│   │   └── manager.py
│   │
│   ├── remediation/
│   │   ├── planner.py
│   │   └── executor.py
│   │
│   ├── tools/
│   │   ├── system_tools.py
│   │   ├── docker_tools.py
│   │   ├── application_tools.py
│   │   └── security_tools.py
│   │
│   └── utils/
│       └── logger.py
│
└── frontend/
```

## Team Work Distribution

### Saad — System & Container Monitoring

**Monitoring responsibilities**
- Linux CPU, RAM, and disk monitoring.
- Network monitoring.
- Process monitoring.
- System logs and health.
- Docker container health.
- Container CPU and memory usage.
- Container restarts, status, and logs.

**AI Agent responsibilities**
- System Monitoring Agent.
- Container Monitoring Agent.
- System Investigation Agent.

**Primary ownership**
- `monitoring/system.py`
- `monitoring/docker.py`
- `agents/system_agent.py`
- `agents/container_agent.py`
- `tools/system_tools.py`
- `tools/docker_tools.py`

### Abdullah — Application & Service Monitoring

**Monitoring responsibilities**
- Nginx monitoring.
- HTTP request statistics and error rates.
- Application response times.
- Active connections.
- Application health checks.
- Service availability.
- Application and service logs.

**AI Agent responsibilities**
- Application Monitoring Agent.
- Service Monitoring Agent.
- Application Investigation Agent.

**Primary ownership**
- `monitoring/application.py`
- `agents/application_agent.py`
- `tools/application_tools.py`

### Shared Responsibilities

Both developers will collaborate on the following components:

| Component | Responsibility |
|---|---|
| Local LLM Integration | Ollama and LangChain integration |
| Supervisor Agent | Agent coordination and workflow |
| RCA Agent | Root cause analysis |
| Remediation Agent | Planning and executing corrective actions |
| Incident Manager | Incident creation, tracking, and resolution |
| Security Monitoring | Security checks and investigation |
| FastAPI | Backend API integration |
| Frontend | Dashboard integration |
| Testing | End-to-end integration and validation |

## Development Workflow

Use Git feature branches to keep development organized.

| Branch | Purpose |
|---|---|
| `main` | Stable project version |
| `develop` | Integration branch |
| `feature/system-monitoring` | Saad's development |
| `feature/application-monitoring` | Abdullah's development |

Workflow:

1. Develop features in individual feature branches.
2. Push changes and create pull requests into `develop`.
3. Integrate and test both implementations.
4. Merge stable releases into `main`.

## Safety & Execution

ARQON is designed with controlled system operations in mind.

- Monitoring and diagnostic operations should be read-only.
- Remediation actions must use predefined and validated tools.
- Consequential actions require user approval.
- All remediation operations should be logged.
- The system should verify infrastructure health after remediation.
- AI agents must not have unrestricted shell access.

## Project Vision

Our goal is to build an open-source autonomous infrastructure operations platform that helps developers and organizations understand infrastructure problems, investigate incidents, and resolve operational issues through intelligent agents.

**ARQON — Observe. Diagnose. Resolve.**