```mermaid
flowchart LR
  %% ===== HOST =====
  H["LLM Host / Client"]

  %% ===== MCP SERVERS =====
  subgraph MCP["MCP Servers"]
    MCP_BUS["MCP bus (tools/list, tools/call)"]
    P["planning_server.py"]
    A["assemble_server.py"]
    E["execution_server.py"]
    C["connection_server.py"]
  end

  %% ===== SERVICES & ORCHESTRATION =====
  subgraph SVC["Services & Orchestration"]
    O["orchestrator.py (Flask REST)"]
    GRPC_HUB["gRPC hub (sync)"]
    MQ["RabbitMQ (AMQP)"]
    W["exec_worker (gRPC + AMQP)"]
  end

  %% ===== RETRIEVAL =====
  subgraph RET["Retrieval"]
    RET_HUB["retrieval hub"]
    F["FAISS index"]
    EMB["Embeddings store"]
  end

  %% ===== TESTING =====
  subgraph QA["Testing"]
    U["Pytest unit"]
    CT["Contract tests (MCP)"]
    E2E["E2E via Docker Compose (stubs)"]
  end

  %% ===== OBSERVABILITY =====
  subgraph OBS["Observability"]
    LOG_BUS["logging / metrics bus"]
    LOGS["Structured logs"]
    METRICS["Metrics"]
  end

  %% ---- Fan-out / Fan-in 连接（更少的线） ----
  H --> MCP_BUS
  MCP_BUS --> P
  MCP_BUS --> A
  MCP_BUS --> E
  MCP_BUS --> C

  H --> O

  O --> GRPC_HUB --> W
  O --> MQ --> W

  O --> RET_HUB
  RET_HUB --> F
  RET_HUB --> EMB

  U --> O
  CT --> MCP_BUS
  E2E --> O

  O --> LOG_BUS
  W --> LOG_BUS
  LOG_BUS --> LOGS
  LOG_BUS --> METRICS

  DOCKER["docker-compose.yml"]
  DOCKER -.-> MCP
  DOCKER -.-> SVC
  DOCKER -.-> RET
  DOCKER -.-> MQ


```
