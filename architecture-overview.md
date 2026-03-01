```mermaid
flowchart LR
    A[mempool monitoring] --> B[blockchain nodes]
    B --> C[attack analyzer]
    C --> D[sandwich detector]
    D --> E[alert system]
    E --> F[transaction database]
    F --> G[user dashboard]
```