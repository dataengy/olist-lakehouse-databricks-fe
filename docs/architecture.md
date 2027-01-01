**EN** | [RU](architecture.ru.md)

# Architecture: databricks-fe

*Planned.* This page shows the target of the setup as far as its README states it. What the
README does not name is shown as open and is decided by [spec 001](../specs/001-databricks-fe-deployment/spec.md).
The system context and the other setups: `docs/architecture/c4/README.md` in the parent project
[olist-lakehouse](https://github.com/dataengy/olist-lakehouse).

## Data path

```mermaid
flowchart LR
    src[/"Olist dataset"/] --> ws["Databricks Free Edition<br/>workspace"]
    k[["Kafka<br/>optional"]] -.-> ws
    iam["AWS IAM<br/>optional"] -.-> ws
    dbt["dbt package<br/>of the shared core"] -->|"runs SQL in"| ws
    ws --> t[("Tables")]
    t -.-> ice[("Iceberg<br/>optional")]
```

## C4 level 2 — containers

```mermaid
C4Container
    title databricks-fe — containers (planned, to be validated)
    Person(eng, "Engineer")
    System_Ext(src, "Olist dataset")
    System_Ext(aws, "AWS account", "Optional: IAM for access to external resources")
    System_Ext(kafka, "Kafka", "Optional: source of order events")
    System_Boundary(s, "databricks-fe setup") {
        Container(ws, "Workspace", "Databricks Free Edition", "Notebooks, jobs and SQL; limits to be validated")
        Container(dbt, "Transformations", "dbt package of the shared core", "Core models and marts; where dbt runs is open")
        ContainerDb(tb, "Tables", "Databricks", "Raw, core and mart tables; Iceberg optional")
        Container(lim, "Limits record", "Markdown", "What the edition allows, as tested")
    }
    Rel(eng, ws, "Develops and runs")
    Rel(eng, lim, "Writes after each test")
    Rel(ws, src, "Reads source files")
    Rel(dbt, ws, "Builds models", "SQL")
    Rel(ws, tb, "Writes and queries")
    Rel(ws, kafka, "Reads events", "optional")
    Rel(ws, aws, "Uses roles", "optional")
```

## Deployment

The workspace is hosted by Databricks; nothing is installed by the setup. The optional integrations live outside it. What the edition allows is partly documented and not tested (parent question 11): every node marked optional may turn out to be impossible.

From the [documentation](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations), read on 2027-01-01: compute is serverless only; outbound internet access is limited to a set of trusted domains; there is no private networking and no custom workspace storage; above the quota compute stops for the rest of the day, in extreme cases of the month; the edition is meant for non-commercial use. A self-hosted Kafka broker is therefore probably out of reach.

```mermaid
C4Deployment
    title databricks-fe — deployment (planned, to be validated)
    Deployment_Node(dbx, "Databricks Free Edition", "hosted workspace") {
        Container(ws, "Workspace", "Databricks", "Notebooks, jobs, SQL")
        ContainerDb(tb, "Tables", "Databricks", "Managed by the platform")
    }
    Deployment_Node(aws, "AWS account", "optional") {
        Container(iam, "IAM roles", "AWS IAM", "Access to external resources")
    }
    Deployment_Node(kn, "Kafka", "optional; hosting open") {
        Container(k, "Topics", "Kafka", "Order events")
    }
    Rel(ws, tb, "Reads and writes")
    Rel(ws, iam, "Uses", "optional")
    Rel(ws, k, "Consumes", "optional")
```

## Differences from the local core

| Capability | Local core | This setup |
|---|---|---|
| Runtime | Compose profiles on one machine | a hosted workspace; nothing runs locally |
| Tables | Iceberg written by Spark | the platform's tables; Iceberg optional |
| Transformation | dbt | dbt package of the shared core |
| Broker | Redpanda or Kafka | Kafka, optional |
| Orchestration, serving, semantic layer, BI | Airflow or Dagster, ClickHouse, MetricFlow and Cube, Metabase | not stated |
| First deliverable | a running profile | a tested list of the edition's limits |

## Open points

- The limits of the edition for external storage, Kafka connectivity, Iceberg and AWS IAM (parent question 11). External locations, IAM credentials and managed Iceberg tables are not in the documented list and need a test.
- Whether the SQL of the shared core runs on Databricks: it was checked on DuckDB and ClickHouse only.
- Orchestration, serving, the semantic layer and BI: the README names none.
- What `make run` means for a hosted workspace: which objects it creates and how it is repeated.

**EN** | [RU](architecture.ru.md)
