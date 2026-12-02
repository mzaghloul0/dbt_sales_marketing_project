# Sales & Marketing Data Warehouse

End-to-end data engineering project with **PostgreSQL**, **dbt** and **Power BI**, containerized with **Docker**.

The raw data comes from **Kaggle** (CSV files on sales, customers, reviews, interactions, campaigns and support). dbt cleans it, builds a star schema in PostgreSQL, and Power BI visualizes the results.

## Architecture

![Project architecture](docs/architecture.png)

1. **Seeds:** The Kaggle CSV files are stored in `seeds/`. `dbt seed` loads them into the database.
2. **Raw Data:** The raw data is stored unchanged in the `raw` schema in PostgreSQL.
3. **Staging:** dbt cleans the data. The models are `ephemeral` and are not persisted.
4. **Marts:** dbt builds dimensions and facts in the `core`, `sales`, `marketing` and `support` schemas.
5. **Visualization:** Power BI reads the marts from PostgreSQL and displays them in dashboards.

**Docker** runs PostgreSQL and dbt.

| Schema | Content |
|---|---|
| `raw` | raw data from the CSV files |
| `core` | shared dimensions |
| `sales`, `marketing`, `support` | facts and dimensions per business area |
| `data_quality` | data quality check views |

**Tech Stack:** PostgreSQL · dbt-core · dbt-postgres · Python · Docker · Power BI

## Prerequisites

Only **Docker Desktop** is required. Check:

```bash
docker --version
```

If it is not installed: [download Docker Desktop](https://docs.docker.com/get-docker/), install and start it.

## Getting Started

```bash
git clone <repo-url>
cd dbt_sales_marketing_project
cp docker/.env.example docker/.env
docker compose -f docker/docker-compose.yml up --build
```

`docker/.env.example` is a template for the database credentials. In the copy `docker/.env`, set the user and password used to create the PostgreSQL database in the container.

## Useful Commands

| Command | Purpose |
|---|---|
| `docker compose -f docker/docker-compose.yml run --rm dbt dbt run` | build models |
| `docker compose -f docker/docker-compose.yml run --rm dbt dbt test` | run tests |
| `docker compose -f docker/docker-compose.yml down` | stop |