
## System Architecture

```mermaid
flowchart TB
    Client["Browser / API Client"]

    subgraph Frontend["Frontend Layer"]
        Templ["Templ Templates"]
        HTMX["HTMX"]
        CSS["Bootstrap 5 / CSS"]
    end

    subgraph Backend["Go Backend - Gin"]
        Router["Gin Router & Middleware"]

        subgraph Application["Application Layers"]
            Handler["HTTP Handlers"]
            Service["Service Layer"]
            Repo["Repository Layer - GORM"]
        end

        Models["Domain Models"]
    end

    subgraph Persistence["Database Layer"]
        SQLite[("SQLite Database")]
        Accounts["Accounts"]
        Transactions["Transactions"]
        Transfers["Transfers - Bonus"]
    end

    Client --> Router
    Router --> Handler
    Handler --> Service
    Service --> Repo
    Service --- Models
    Repo --> SQLite

    Router --> Templ
    Templ --> HTMX
    Templ --> CSS
    HTMX --> Router

    SQLite --- Accounts
    SQLite --- Transactions
    SQLite --- Transfers

    classDef frontend fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef backend fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef database fill:#fef3c7,stroke:#d97706,color:#111827

    class Templ,HTMX,CSS frontend
    class Router,Handler,Service,Repo,Models backend
    class SQLite,Accounts,Transactions,Transfers database
```
