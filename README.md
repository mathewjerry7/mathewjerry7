<div align="center">

# `Mathew Jerry Meleth`

**Data Engineer** · Cloud Data Platforms · LLM Orchestration · Privacy-First GenAI

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mathewjerrymeleth/)
[![Gmail](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mathewjerry07@gmail.com)

<br/>

`3+ yrs` shipping production data pipelines on **AWS** & **Azure** · `MS Information Management` @ **University of Washington** (4.0 GPA)

</div>

---

```json
{
  "role": "Data Engineer",
  "focus": ["cloud data platforms", "LLM orchestration", "privacy-first GenAI"],
  "currently": "MS Information Management @ UW — 4.0 GPA, iSchool Scholar",
  "shipped": ["7+ country data model", "multi-TB AWS pipelines", "HIPAA-inspired GenAI"],
  "obsessed_with": "making LLMs safe to trust with real, sensitive data"
}
```

---

## `01` — How I Architect Data Platforms

A pattern I've shipped across enterprise engagements: land raw heterogeneous sources, standardize into a
governed **medallion** structure, and expose analytics-ready marts as the *single source of truth*.

```mermaid
flowchart LR
    subgraph SRC["Raw Sources · 7+ countries"]
        A1[Sales]:::src
        A2[Inventory]:::src
        A3[Geospatial]:::src
        A4[External feeds]:::src
    end

    subgraph LAKE["Lakehouse · Databricks + ADLS"]
        B["🥉 Bronze<br/>raw / immutable"]:::bronze
        C["🥈 Silver<br/>conformed schemas"]:::silver
        D["🥇 Gold<br/>analytics-ready marts"]:::gold
    end

    subgraph OUT["Consumption"]
        E[Power BI<br/>exec dashboards]:::out
        F[SQL analytics<br/>ad-hoc + KPI]:::out
        G[Data contracts<br/>+ runbooks]:::out
    end

    A1 & A2 & A3 & A4 --> B --> C --> D --> E & F & G

    classDef src fill:#1f2937,stroke:#4b5563,color:#e5e7eb
    classDef bronze fill:#7c2d12,stroke:#c2410c,color:#fed7aa
    classDef silver fill:#374151,stroke:#9ca3af,color:#f3f4f6
    classDef gold fill:#78350f,stroke:#d97706,color:#fde68a
    classDef out fill:#164e63,stroke:#0891b2,color:#cffafe
```

> Built on **PySpark · Azure Data Factory · Databricks**, orchestrated through **Azure DevOps CI/CD**
> with data contracts and runbooks for long-term maintainability.

---

## `02` — Tech Stack

<table>
<tr>
<td valign="top" width="50%">

**☁️ Cloud & Big Data**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=FF9900)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Hadoop](https://img.shields.io/badge/Hadoop-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black)

AWS: `Lambda` `Step Functions` `Glue` `Athena` `S3` `CloudWatch`
Azure: `Data Factory` `Data Lake` `Databricks` `Key Vault`

</td>
<td valign="top" width="50%">

**🤖 AI / GenAI**

![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)

`LLM Orchestration` `Prompt Engineering`
`AI Safety & Guardrails` `Content Safety`
`Privacy-Preserving AI` `Data Minimization`

</td>
</tr>
<tr>
<td valign="top" width="50%">

**⚙️ Languages & Databases**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JS](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

![Postgres](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Cassandra](https://img.shields.io/badge/Cassandra-1287B1?style=flat-square&logo=apachecassandra&logoColor=white)

</td>
<td valign="top" width="50%">

**🔁 DevOps & Viz**

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white)
![CircleCI](https://img.shields.io/badge/CircleCI-343434?style=flat-square&logo=circleci&logoColor=white)

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)

</td>
</tr>
</table>

---

## `03` — Impact, By The Numbers

| Metric | Result | Context |
|:--|:--|:--|
| ⚡ Pipeline performance | **+40%** | Ingestion & transformation throughput (PySpark / ADF / Databricks) |
| 💰 Revenue recovered | **$250K** | Supply-chain leakage surfaced via integrated sales + geospatial data |
| ⏱️ Cycle time | **1 month → 2 days** | Automated EGALIM regulatory cost/inflation analysis, full auditability |
| 🚀 Ingestion latency | **−35%** | Multi-terabyte AWS pipelines (Step Functions · Lambda · Glue · Athena) |
| 🔧 Deployment efficiency | **+40%** | Migrated 20+ pipelines CircleCI → GitHub Actions |
| 🌍 Global reach | **7+ countries** | Single governed data model as source of truth for global reporting |

---

## `04` — Featured Project · MindEase

> **Privacy-First GenAI Mental Wellness Platform** — the hard constraint: *be genuinely helpful with an LLM
> while never persisting a user's conversation server-side.* If there's no sensitive data at rest, there's
> nothing to breach.

```mermaid
flowchart LR
    U([User]) --> P[Prompt pipeline]
    P --> G{Safety<br/>guardrails}
    G -->|risk detected| X[Escalation<br/>logic]
    G -->|pass| L[Azure OpenAI]
    L --> CS{Content<br/>Safety}
    CS -->|flagged| X
    CS -->|clean| R([Response])
    R -.->|encrypted summary only| S[(On-device<br/>store)]

    classDef node fill:#1e293b,stroke:#475569,color:#e2e8f0
    classDef guard fill:#4c1d95,stroke:#7c3aed,color:#ede9fe
    classDef safe fill:#064e3b,stroke:#059669,color:#d1fae5
    class U,P,L,R,S node
    class G,CS guard
    class X safe
```

- **Zero server-side chat storage** — only on-device encrypted summaries leave the client
- **Safety by default** — every response passes guardrails + Azure Content Safety before reaching the user
- **HIPAA-inspired & MHMD-aligned** data handling; hallucination-risk controls for a health-adjacent context
- Built on `Azure OpenAI` · `Functions` · `Key Vault` · `Content Safety` · defined latency/scalability/safety KPIs

**→ [github.com/mathewjerry7/MindEase](https://github.com/mathewjerry7/MindEase)**

---

## `05` — Experience

<details open>
<summary><b>🏢 Data Engineer — Mu Sigma Inc.</b> · <code>Aug 2021 – Jul 2024</code></summary>
<br/>

Designed a **global data model spanning 7+ countries**, standardizing heterogeneous schemas into
domain-oriented bronze/silver/gold layers as the single source of truth for global reporting.

- Architected cloud pipelines (PySpark · ADF · Databricks) — **+40%** ingestion/transformation performance
- Surfaced **$250K** in revenue leakage by integrating external sales, inventory & geospatial data
- Automated EGALIM regulatory analysis — **1 month → 2 days** with full auditability
- CI/CD in Azure DevOps + data contracts + runbooks — **+40%** release reliability
- `3x Star Performer` · mentored junior engineers via code review & architecture design

</details>

<details>
<summary><b>🚀 Data Engineer Intern — Rocket Mortgage</b> · <code>Jun 2025 – Sep 2025</code></summary>
<br/>

- Migrated **20+ CI/CD pipelines** CircleCI → GitHub Actions (HAL integration) — **+40%** deploy efficiency
- Designed AWS pipelines (Step Functions · Lambda · Glue · Athena · S3) on multi-TB data — **−35%** ingestion time
- Built automated logging, monitoring & error-handling — **+25%** operational visibility

</details>

<details>
<summary><b>💡 Software Engineer Intern — Adobe</b> · <code>May 2019 – Jun 2019</code></summary>
<br/>

- Automated customer data ingestion in Python — **−20%** manual effort
- Benchmarked CRMs (Salesforce · CleverTap) across 100+ beta testers to inform feature adoption

</details>

---

<div align="center">

### `let's build something`

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mathewjerrymeleth/)
[![Gmail](https://img.shields.io/badge/Say_hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mathewjerry07@gmail.com)

<sub>Open to Data Engineering & GenAI roles</sub>

</div>
