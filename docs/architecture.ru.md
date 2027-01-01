[EN](architecture.md) | **RU**

# Архитектура: databricks-fe

*План.* Страница показывает цель сетапа настолько, насколько она описана в его README. То,
чего README не называет, показано как открытое и решается [спецификацией 001](../specs/001-databricks-fe-deployment/spec.ru.md).
Контекст системы и остальные сетапы: `docs/architecture/c4/README.md` в родительском проекте
[olist-lakehouse](https://github.com/dataengy/olist-lakehouse). Подписи внутри схем оставлены английскими: это имена компонентов и команд.

## Путь данных

```mermaid
flowchart LR
    src[/"Olist dataset"/] --> ws["Databricks Free Edition<br/>workspace"]
    k[["Kafka<br/>optional"]] -.-> ws
    iam["AWS IAM<br/>optional"] -.-> ws
    dbt["dbt package<br/>of the shared core"] -->|"runs SQL in"| ws
    ws --> t[("Tables")]
    t -.-> ice[("Iceberg<br/>optional")]
```

## C4, уровень 2 — контейнеры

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

## Развёртывание

Рабочее пространство размещает Databricks; сетап ничего не устанавливает. Необязательные интеграции находятся вне его. То, что редакция разрешает, описано в документации частично и не проверено (вопрос 11 родителя): любой узел с пометкой optional может оказаться невозможным.

Из [документации](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations), прочитано 2027-01-01: вычисления только serverless; исходящий доступ в интернет ограничен набором доверенных доменов; частных сетей и собственного хранилища рабочей области нет; сверх квоты вычисления останавливаются до конца дня, в крайних случаях — месяца; редакция предназначена для некоммерческого использования. Свой брокер Kafka поэтому, вероятно, недоступен.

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

## Отличия от локального ядра

| Возможность | Локальное ядро | Этот сетап |
|---|---|---|
| Среда выполнения | профили Compose на одной машине | размещённое рабочее пространство; локально ничего не работает |
| Таблицы | Iceberg, который пишет Spark | таблицы платформы; Iceberg необязательно |
| Трансформации | dbt | dbt-пакет общего ядра |
| Брокер | Redpanda или Kafka | Kafka, необязательно |
| Оркестрация, отдача данных (serving), семантический слой, BI | Airflow или Dagster, ClickHouse, MetricFlow и Cube, Metabase | не указано |
| Первый результат | работающий профиль | проверенный список ограничений редакции |

## Открытые пункты

- Ограничения редакции для внешнего хранилища, подключения к Kafka, Iceberg и AWS IAM (вопрос 11 родителя). Внешних расположений, учётных данных IAM и управляемых таблиц Iceberg в описанном списке нет, их надо проверить.
- Работает ли SQL общего ядра на Databricks: он проверен только на DuckDB и ClickHouse.
- Оркестрация, витрины, семантический слой и BI: README не называет ничего.
- Что значит `make run` для размещённого рабочего пространства: какие объекты он создаёт и как повторяется.

[EN](architecture.md) | **RU**
