# flowchart_DDE_phase_2
Building a flowchart
flowchart LR
    subgraph Clients
      A1[UI / curl / Jupyter / Locust]
    end

    A1 --> G[FastAPI Query Gateway\n- async pool, retries\n- timeouts, pagination\n- optional Redis cache]

    subgraph CockroachDB Cluster (RF=3)
      CR1[(Node 1)]
      CR2[(Node 2)]
      CR3[(Node 3)]
      style CR1 fill:#f6f6ff,stroke:#888
      style CR2 fill:#f6f6ff,stroke:#888
      style CR3 fill:#f6f6ff,stroke:#888
    end

    G <-- SQL (DistSQL) --> CR1
    G <-- SQL (DistSQL) --> CR2
    G <-- SQL (DistSQL) --> CR3

    subgraph Ingestion / ETL
      ETL[Python loaders\nidempotent batches\nCOPY/IMPORT]
    end
    ETL --> CR1
    ETL --> CR2
    ETL --> CR3

    subgraph Observability
      ADM[CRDB Admin UI / Logs]
      MON[(Prometheus/Grafana)\n(optional)]
    end
    CR1 --> ADM
    CR2 --> ADM
    CR3 --> ADM
    G --> MON

    %% Optional semantic search sidecar
    subgraph Semantic Search (optional)
      EMB[Embedding Service\n(SBERT/OpenAI)]
      VS[(OpenSearch/Elasticsearch\nVector Index)]
    end

    %% Two sync choices: periodic pull or CDC
    ETL -. periodic changed rows .-> EMB
    EMB --> VS

    %% Future: CDC directly from CRDB
    CR1 -. CRDB changefeed (future) .-> EMB

    G -->|/search| VS
    VS -->|ASIN list| G
    G --> CR1
