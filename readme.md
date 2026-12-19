# ARQON
### Observe. Diagnose. Resolve.

**ARQON** is an open-source, self-hosted AI-powered infrastructure operations platform designed to monitor, investigate, diagnose, and resolve issues across locally running infrastructure.

It combines real-time infrastructure monitoring with autonomous AI agents to detect problems, investigate root causes, and recommend or execute controlled remediation actions.

## Key Features

- **System Monitoring:** Monitor CPU, memory, disk, network, processes, and system health.
- **Container Monitoring:** Monitor Docker containers, resource usage, health, restarts, and logs.
- **Application Monitoring:** Monitor Nginx, HTTP requests, response times, error rates, and application availability.
- **Security Monitoring:** Identify suspicious processes, exposed ports, and potential security issues.
- **AI-Powered Investigation:** Specialized agents investigate detected issues and analyze relevant evidence.
- **Root Cause Analysis:** Identify potential causes of infrastructure and application failures.
- **Automated Remediation:** Generate corrective action plans and execute approved operations.
- **Incident Management:** Track incidents, investigation results, remediation actions, and resolution status.
- **Local AI Inference:** Run local language models through llama.cpp without relying on paid external AI APIs.

## Architecture

ARQON uses LangGraph to coordinate specialized AI agents and manage investigation and remediation workflows.

```text
             Local Infrastructure
                      |
                      v
               Monitoring Engine
                      |
                      v
                Incident Manager
                      |
                      v
                Supervisor Agent
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        System    Container   Application
        Agent       Agent       Agent
          |           |           |
          +-----------+-----------+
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
| LLM Runtime | llama.cpp https://llama.app/ |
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

The development workload is divided equally between Saad and Abdullah. Each developer owns three specialized agents, two monitoring modules, and two tool files.

### Saad — System & Container Operations

**Monitoring Responsibilities**

- Linux CPU, RAM, and disk monitoring.
- Network monitoring.
- Process monitoring.
- System logs and health.
- Docker container health and status.
- Container CPU and memory usage.
- Container restarts and logs.

**AI Agent Responsibilities**

1. System Monitoring Agent.
2. Container Monitoring Agent.
3. Root Cause Analysis (RCA) Agent.

**Primary Ownership**

```text
monitoring/
├── system.py
└── docker.py

agents/
├── system_agent.py
├── container_agent.py
└── rca_agent.py

tools/
├── system_tools.py
└── docker_tools.py
```

### Abdullah — Application & Security Operations

**Monitoring Responsibilities**

- Nginx monitoring.
- HTTP request statistics and error rates.
- Application response times.
- Active connections.
- Application health checks.
- Service availability.
- Application and service logs.
- Security checks and exposed ports.
- Suspicious processes and security events.

**AI Agent Responsibilities**

1. Application Monitoring Agent.
2. Security Monitoring Agent.
3. Remediation Agent.

**Primary Ownership**

```text
monitoring/
├── application.py
└── security.py

agents/
├── application_agent.py
├── security_agent.py
└── remediation_agent.py

tools/
├── application_tools.py
└── security_tools.py
```

### Shared Responsibilities

| Component | Responsibility |
|---|---|
| Supervisor Agent | Coordinates agents and investigation workflows. |
| Incident Manager | Creates, tracks, and resolves incidents. |
| LLM Integration | Integrates local models using llama.cpp. |
| FastAPI Integration | Connects monitoring, agents, and frontend APIs. |
| Frontend | Develops the ARQON dashboard. |
| Integration | Connects all agents and tools into one workflow. |
| Testing | Validates monitoring, investigation, and remediation. |

## AI Agent Workflow

1. Monitoring collectors continuously gather infrastructure metrics.
2. Rule-based checks detect abnormal conditions.
3. The Incident Manager creates and records incidents.
4. The Supervisor Agent determines which specialized agents should investigate.
5. Specialized agents collect and analyze additional evidence.
6. The RCA Agent identifies likely root causes.
7. The Remediation Agent prepares a corrective action plan.
8. The user approves consequential actions.
9. Approved actions are executed through predefined tools.
10. The system verifies recovery and updates the incident status.

## Safety & Execution

- Monitoring and diagnostic operations should be read-only.
- AI agents must not have unrestricted shell access.
- Remediation must use predefined and validated tools.
- Consequential operations require human approval.
- All remediation actions must be logged.
- Infrastructure health must be verified after remediation.

## Project Vision

Our goal is to build an open-source autonomous infrastructure operations platform that helps developers and organizations monitor their systems, investigate incidents, identify root causes, and resolve operational issues through intelligent AI agents.

**ARQON — Observe. Diagnose. Resolve.**