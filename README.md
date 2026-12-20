# northstar-health-ca-central-1-baseline
Baseline AWS Pricing Calculator estimate ($89.01/mo) and serverless reference architecture in ca-central-1 for a Canadian healthcare intake portal (PIPEDA/PHIPA).
```mermaid
flowchart LR
    User([Patients & Clinicians])

    subgraph AWS ["AWS Cloud — Canada (Central) / ca-central-1"]
        S3["Amazon S3<br/>Standard Storage (250 GB)<br/>50k PUT / 200k GET / 100 GB Out<br/><b>$6.69/mo</b>"]
        Lambda["AWS Lambda<br/>ARM (arm64) • 512 MB • 250 ms<br/>2M requests/mo (Free Tier applied)<br/><b>$0.20/mo</b>"]
        Proxy["Amazon RDS Proxy<br/>Connection Pooling<br/>2 vCPUs (bundled with RDS)"]
        RDS["Amazon RDS for PostgreSQL<br/>db.t4g.small • Single-AZ<br/>50 GB gp3 + Database Insights<br/><b>$73.51/mo (incl. Proxy)</b>"]
        CW["Amazon CloudWatch<br/>10 GB Logs Ingested • 1-mo Retention<br/>Logs Insights + Metrics/Alarms<br/><b>$8.60/mo</b>"]
    end

    User -- "Upload / Download PDFs<br/>(HTTPS)" --> S3
    User -- "API Requests" --> Lambda
    Lambda -- "Read / Write Docs" --> S3
    Lambda -- "Pooled SQL Connections" --> Proxy
    Proxy -- "PostgreSQL (TCP 5432)" --> RDS
    Lambda -. "Logs & Metrics" .-> CW
    RDS -. "Logs & DB Insights" .-> CW

    style AWS fill:#f8fafc,stroke:#94a3b8,stroke-width:2px
    style S3 fill:#ecfdf5,stroke:#10b981,stroke-width:1.5px
    style Lambda fill:#fff7ed,stroke:#f97316,stroke-width:1.5px
    style Proxy fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px
    style RDS fill:#eff6ff,stroke:#2563eb,stroke-width:2px
    style CW fill:#fef2f2,stroke:#ef4444,stroke-width:1.5px
```
aws-cost-estimate-northstar-health/
├── README.md                                  # Architecture diagram, cost table & pre-sales notes
└── exports/
    ├── northstar-health-ca-central-1-baseline.csv
    └── northstar-health-ca-central-1-baseline.pdf
