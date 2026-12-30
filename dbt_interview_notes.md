# dbt Interview Notes (Snowflake focus)

<img width="975" height="1227" alt="image" src="https://github.com/user-attachments/assets/15f35f3c-80ba-44f8-9f2d-6334eac796ed" />


# dbt – on_schema_change in Incremental Models

## 1. What is on_schema_change?

It is a dbt configuration that controls how an incremental model handles
column additions, deletions and data type changes in the target table.

## 2. Available options

| Option | Behavior |
|---|---|
| `ignore` | Default. Does not synchronize schema changes. |
| `fail` | Stops the run when schemas differ. |
| `append_new_columns` | Adds new columns but does not remove old ones. |
| `sync_all_columns` | Adds, removes and updates column data types. |

## 3. Simple examples

### Example 1: ignore

Existing Snowflake table: `ID, NAME`

Updated dbt model: `ID, NAME, SALARY`

Result: SALARY is not added to the target table.

### Example 2: append_new_columns

    {{ config(
        materialized='incremental',
        on_schema_change='append_new_columns'
    ) }}

Result: SALARY is added to the target table.
If a column is removed from the model, it remains in the target.

### Example 3: sync_all_columns

    {{ config(
        materialized='incremental',
        on_schema_change='sync_all_columns'
    ) }}

Result: New columns are added, missing columns are removed,
and data type changes are synchronized.

### Example 4: fail

    {{ config(
        materialized='incremental',
        on_schema_change='fail'
    ) }}

Result: The dbt run fails if the schemas differ.

## 4. Production recommendations – Snowflake + dbt

| Scenario | Suggested option |
|---|---|
| Unexpected schema change | `fail` |
| Approved column addition | `append_new_columns` |
| Approved column deletion | `sync_all_columns` |
| Data type change | `sync_all_columns` after testing |

Preferred production configuration:

    {{ config(
        materialized='incremental',
        unique_key='id',
        on_schema_change='fail'
    ) }}

## 5. Important production points

- None of these options automatically backfill historical records.
- Newly added columns may contain NULL for existing records.
- Check downstream dependencies before deleting columns.
- Test schema changes in lower environments before production.
- Use a targeted backfill or full refresh when required.

### Full-refresh command

    dbt run --full-refresh --select my_model+

The `+` includes downstream models.
Evaluate execution cost and impact before running in production.

## 6. Interview answer

`on_schema_change` is a dbt incremental model configuration used to
handle schema changes in the target table.

It supports four options: ignore, fail, append_new_columns,
and sync_all_columns.

In production, I prefer fail to catch unexpected schema changes.
For approved column additions, I use append_new_columns.
For controlled deletions or data type changes, I use sync_all_columns
after impact analysis and testing.

Since these options do not backfill historical records, I perform
a targeted backfill or full refresh when required.

## 7. Memory trick

- Ignore → Do not synchronize.
- Fail → Stop execution.
- Append → Add new columns only.
- Sync → Add, remove and modify columns.

## In dbt  default materialization is view 

 ## By default, all Snowflake tables created by dbt are transient.
 By adding transient=false  in config block to specific model we can create  table as permanent table

<img width="1200" height="337" alt="image" src="https://github.com/user-attachments/assets/2a9a2318-4269-4cc8-a9b9-5c906c7486a4" />

<img width="1200" height="545" alt="image" src="https://github.com/user-attachments/assets/e83deb93-3321-4668-8d5b-dfa6f50fd6c0" />

<img width="1200" height="525" alt="image" src="https://github.com/user-attachments/assets/7074250b-8ef7-45f1-b5d8-891e78368283" />


# dbt – Circular Dependency (Chain Loop Error)

## 1. What is a Circular Dependency?

When Model A refers to Model B and Model B refers to Model A, dbt throws a circular dependency error.

### Model A

    SELECT * FROM {{ ref('model_b') }}

### Model B

    SELECT * FROM {{ ref('model_a') }}

### Dependency Flow

    Model A → Model B → Model A (Loop)

dbt cannot decide which model should execute first.

## 2. Solution – Using source() Instead of ref()

If Model B's table already exists in Snowflake, we can access it using source() to break the circular dependency.

### Step 1: Define source in sources.yml

    version: 2

    sources:
      - name: raw_data
        database: MY_DB
        schema: PUBLIC
        tables:
          - name: model_b

### Step 2: Model A

    SELECT *
    FROM {{ source('raw_data', 'model_b') }}

### Step 3: Model B

    SELECT *
    FROM {{ ref('model_a') }}

## 3. Updated Dependency Flow

    Existing Table (Model B)
             ↓
          Model A
             ↓
          Model B

Now dbt can execute the models without a circular dependency.

## 4. Difference Between ref() and source()

| ref() | source() |
|-------|----------|
| References a dbt model | References a declared source table |
| Creates model dependency | Does not create dependency on the dbt model |
| Controls execution order | Reads existing database data |

## 5. Important Point

- The source table must already exist.
- dbt will not automatically execute Model B before Model A.
- Model A reads the existing data of Model B.
- Prefer redesigning the dependency when possible.

## 6. Interview Answer

"When two dbt models reference each other using ref(), dbt throws
a circular dependency error because it cannot determine the
execution order.

We can break this loop by using source() instead of ref() to
access an existing Snowflake table directly.

However, we must ensure that the source table already exists
and contains the required data."

## 7. Memory Trick

- ref() → Model dependency.
- source() → Existing database table.
- Circular dependency → Break the loop.

# dbt Variables – Passing Variables at Runtime

## 1. What are dbt variables?

Variables help avoid hardcoding values in SQL models and make models reusable.

## 2. Define variables in dbt_project.yml

​```yaml
vars:
  country: 'USA'
​```

## 3. Use variables in a SQL model

**models/customers.sql**

​```sql
SELECT *
FROM customers
WHERE country = '{{ var("country") }}'
​```

## 4. Pass variables while running the model

​```bash
dbt run --select customers --vars '{"country": "UK"}'
​```

## 5. Compiled SQL

​```sql
SELECT *
FROM customers
WHERE country = 'UK'
​```

Runtime variables override values defined in dbt_project.yml.

## 6. Pass multiple variables

​```bash
dbt run --select customers --vars '{"country": "UK", "year": 2026}'
​```

## 7. Default variable value

​```sql
SELECT *
FROM customers
WHERE country = '{{ var("country", "INDIA") }}'
​```

If the variable is not provided anywhere, dbt uses INDIA.

## 8. Interview Answer

dbt variables are used to parameterize SQL models and avoid hardcoding.
We can define variables in dbt_project.yml or pass them at runtime
using the --vars flag. Runtime variables override project-level values.

## Memory Trick

- `var()` → Access the variable.
- `--vars` → Pass variables at runtime.
- `dbt_project.yml` → Define default project variables.
# dbt Performance Improvement

## Theory

dbt does not process data itself. It sends SQL to Snowflake, so **slow dbt usually means slow SQL or unnecessary work**.

Run time depends on five things:

1. **How much data** each model reads
2. **Materialization** (view, table, incremental)
3. **SQL quality** (joins, filters, columns)
4. **Warehouse size and threads**
5. **How many models** you run each time

**Golden rule:** measure first, then fix the slowest models. **Read less, build less, run less.**

## Step 1: Find the slow models

Check the dbt logs, job history or `target/run_results.json`. Then check Snowflake:

```sql
select query_id,
       left(query_text, 100)      as query_start,
       warehouse_name,
       total_elapsed_time / 1000  as seconds,
       partitions_scanned,
       partitions_total,
       bytes_spilled_to_remote_storage
from snowflake.account_usage.query_history
where query_text ilike '%"app": "dbt"%'
  and start_time >= dateadd(day, -7, current_timestamp)
order by total_elapsed_time desc
limit 20;
```

| What you see | What it means |
|---|---|
| Partitions scanned close to total | Poor filtering (pruning) |
| Spilling to storage | Not enough memory for the query |
| Output rows far more than input | Join is multiplying rows |
| Long queue time | Too many queries on the warehouse |

---

## Scenario 1: Full table rebuild every night

**Problem:** A large sales table is rebuilt fully each run, although only a small part changes daily.

**Solution:** Make it incremental, so only recent data is processed.

```sql
{{ config(materialized='incremental', unique_key='sale_id') }}

select sale_id, sale_date, amount, updated_at
from {{ ref('stg_sales') }}

{% if is_incremental() %}
  where updated_at >= (select dateadd(day, -3, max(updated_at)) from {{ this }})
{% endif %}
```

**How to say it in an interview:**
> "One large model was rebuilding all history every night. I changed it to incremental with a unique key and a lookback window. Now each run processes only recent data."

---

## Scenario 2: Views stacked on views

**Problem:** A report is slow because it reads a view, built on a view, built on another view. All the logic runs again on every query.

**Solution:** Make the heavy or frequently used layer a table.

```yaml
models:
  sales_dw:
    staging:
      +materialized: view
    marts:
      +materialized: table
```

**How to say it in an interview:**
> "The dashboard was running the full chain of logic each time someone opened it. I materialized the heavy step and the mart as tables. The work now happens once per run, not once per user."

---

## Scenario 3: Incremental model is still slow

**Problem:** Only a few new rows arrive, but the `merge` scans the whole target table.

**Solution:** Limit the target scan and cluster on the date column.

```sql
{{ config(
    materialized='incremental',
    unique_key='sale_id',
    cluster_by=['sale_date'],
    incremental_predicates=["DBT_INTERNAL_DEST.sale_date >= dateadd(day, -7, current_date)"]
) }}
```

**Caution:** a row older than 7 days will not be matched, so it can be inserted twice. Choose the window from your data.

**How to say it in an interview:**
> "The source filter was fine, but the merge was scanning the full target. I added incremental predicates and clustering, after confirming that old rows do not change."

---

## Scenario 4: Poor SQL

**Problem:** The model selects all columns, joins first and filters later. It also repeats each order for every event.

```sql
-- Slow
select *
from {{ ref('stg_orders') }} o
join {{ ref('stg_events') }} e on o.customer_id = e.customer_id
where o.order_date >= '2026-01-01'
```

**Solution:** Select needed columns, filter early and reduce rows before joining.

```sql
-- Better
with orders as (
    select order_id, customer_id, amount
    from {{ ref('stg_orders') }}
    where order_date >= '2026-01-01'
),
events as (
    select customer_id, count(*) as event_count
    from {{ ref('stg_events') }}
    group by customer_id
)
select o.order_id, o.customer_id, o.amount, e.event_count
from orders o
left join events e on o.customer_id = e.customer_id
```

The two queries return different results by design. The second gives one row per order.

**How to say it in an interview:**
> "The Query Profile showed a join producing far more rows than the inputs. I aggregated the events to one row per customer before joining, which fixed both speed and duplicates."

---

## Scenario 5: Models wait in a queue

**Problem:** Each query is reasonably fast, but the whole job is long.

**Solution:** Increase `threads` to run independent models together. Give a bigger warehouse only to heavy models.

```bash
dbt build --threads 8
```

```sql
{{ config(snowflake_warehouse='TRANSFORM_L_WH') }}
```

**How to say it in an interview:**
> "Threads control how many models run in parallel, and warehouse size controls the power for queries. I did not increase the whole warehouse for one heavy model."

---

## Scenario 6: Running everything every time

**Problem:** A small code change or one source update rebuilds the whole project.

**Solution:** Run only what is needed.

```bash
# CI: only changed models and their children
dbt build --select state:modified+ --defer --state ./prod-artifacts

# Only one source and what depends on it
dbt build --select source:erp.sales+
```

**How to say it in an interview:**
> "We stopped building the full project in CI. With state:modified and defer, we build only changed models and their children."

---

## Full Interview Answer (about 1 minute)

> "For dbt performance, I first find the slowest models from run results and Snowflake query history. Then I open the Query Profile to see if the issue is scanning, spilling or a bad join.
>
> Based on that, I change materialization, for example to incremental for large tables. I improve the SQL by filtering early and selecting only needed columns. For large merges I use clustering or incremental predicates. Then I tune threads and warehouse size, and in CI I build only changed models.
>
> Finally I compare run time and credits before and after, and check that the data still matches."

---

## Tricky Questions

**Q. Will a bigger warehouse solve it?**
Sometimes, especially with spilling. It will not fix a wrong join or an unnecessary full rebuild, and it costs more per hour.

**Q. Is incremental always faster?**
No. For small tables, the merge and extra logic give little benefit and add complexity.

**Q. Does more threads always help?**
No. It helps only when models are independent. Too many threads can cause queueing.

---

## Memory Trick

**M-M-S-W-S** → **M**easure, **M**aterialization, **S**QL, **W**arehouse and threads, **S**elect only what changed.

Made from your two files (`DBT_by_me_.pdf`, `DBT_interview_questions.pdf`), in simple spoken English.
A few newer features were checked against dbt and Snowflake docs. **The sample code has not been run.** Try it in a dev schema first.

**Main topics follow this order** (short topics skip some parts): Concept → When to use → Syntax / code → How to say it → Memory trick → Q&A → Tricky question

## Contents

1. What is dbt
2. Architecture and project structure
3. Models
4. ref() and the DAG
5. Sources and freshness
6. Seeds
7. Materializations
8. Incremental models
9. Snapshots (SCD Type 2)
10. Tests
11. Documentation
12. Jinja, variables and macros
13. Packages
14. Hooks and operations
15. Analyses
16. Commands and node selection
17. Snowflake-specific features
18. Python models
19. Deployment, CI/CD and access control
20. Real-time scenario questions
21. Rapid-fire tricky questions
22. Mistakes in the source material (don't say these)
23. One-page memory sheet

---

## 1. What is dbt

**Concept**
dbt (data build tool) does the **T** in ELT. Data is already loaded into Snowflake, and dbt transforms it there using SQL `select` statements.
You write only the `select`. dbt writes the `create table`, `create view` or `merge` around it.
It also brings software practices to SQL: Git, testing, documentation, reuse and lineage.

**When to use**
- You have raw data in a warehouse and need clean, tested reporting tables.
- Many people write SQL and you want one standard way of working.
- Not for extracting or loading data. Use Snowpipe, Fivetran, Informatica and so on for that.

**dbt Core vs dbt platform (dbt Cloud)**

| Point | dbt Core | dbt platform (Cloud) |
|---|---|---|
| What | Open-source command line tool | Hosted service |
| Development | Your editor and terminal | Browser IDE or CLI |
| Scheduling | Airflow, Snowflake Tasks, CI tool | Built-in job scheduler |
| Cost | Free | Paid plans |

**How to say it**
> "dbt is the transformation layer in our ELT pipeline. Ingestion tools load raw data into Snowflake, and dbt turns it into staging, intermediate and mart models. I write select statements, and dbt handles the DDL, the run order, testing and documentation. Everything is in Git, so every change is reviewed before it goes to production."

**Memory trick:** **T-G-T-D-L** → **T**ransform, **G**it, **T**est, **D**ocument, **L**ineage.

**Q&A**

**Q. How is dbt different from a traditional ETL tool?**
An ETL tool usually pulls data out, transforms it on its own server, then loads it. dbt moves no data out. It sends SQL to the warehouse, so the warehouse does the heavy work and scales it.

**Q. Why dbt instead of Snowflake stored procedures and tasks?**
With procedures, I have to manage the order, dependencies and tests myself. dbt builds the dependency graph from `ref()`, runs models in the right order, and gives lineage, tests and docs. Debugging is easier because each step is a small model, not one long procedure.

**Tricky Q. Does dbt store any data?**
No. dbt has no storage or compute of its own. All data and processing stay in Snowflake.

---

## 2. Architecture and project structure

**Concept**
A dbt project is a folder with SQL and YAML files. When you run a command, dbt reads the project, builds the dependency graph, turns Jinja into plain SQL (compile), and runs that SQL in Snowflake.

```
Raw data (Snowflake)
      |
  sources.yml
      |
  staging  (clean, rename)       -> views
      |
  intermediate (joins, logic)    -> ephemeral / views / tables
      |
  marts (facts, dimensions)      -> tables / incremental
      |
  BI, reports, AI apps
```

**Folder structure**

```
my_project/
├── dbt_project.yml      # project settings (required)
├── packages.yml         # external packages
├── models/
│   ├── staging/
│   ├── intermediate/
│   └── marts/
├── seeds/               # small CSV files
├── snapshots/           # history tracking
├── macros/              # reusable Jinja
├── tests/               # singular tests
├── analyses/            # compiled, not run
└── target/              # compiled SQL (don't commit)
```

**dbt_project.yml**

```yaml
name: sales_dw
version: '1.0.0'
profile: sales_dw          # must match a profile in profiles.yml

models:
  sales_dw:
    staging:
      +materialized: view
      +schema: stg
    marts:
      +materialized: table
      +schema: mart
```

**profiles.yml** (usually in `~/.dbt/`, not in the project)

```yaml
sales_dw:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: "{{ env_var('SNOWFLAKE_ACCOUNT') }}"
      user: "{{ env_var('SNOWFLAKE_USER') }}"
      password: "{{ env_var('SNOWFLAKE_PASSWORD') }}"   # prefer key pair or SSO
      role: TRANSFORMER
      warehouse: TRANSFORM_WH
      database: ANALYTICS_DEV
      schema: dbt_myname
      threads: 8
```

**Setup commands**

```bash
pip install dbt-core dbt-snowflake
dbt init        # create project
dbt debug       # check connection
dbt deps        # install packages
dbt build       # run + test
```

**Config priority:** model `config()` block **beats** YAML property file, which **beats** `dbt_project.yml`. The closer to the model, the stronger.

**How to say it**
> "Our project has three layers. Staging does light cleaning, one model per source table. Intermediate holds the business joins. Marts are the facts and dimensions used by reports. I set defaults by folder in dbt_project.yml and override only where a model needs it."

**Memory trick:** **S-I-M** → **S**taging, **I**ntermediate, **M**arts. "Wash, mix, serve."

**Q&A**

**Q. Difference between dbt_project.yml and profiles.yml?**
`dbt_project.yml` says *how to build*: folders, materializations, variables. It goes into Git. `profiles.yml` says *where to connect*: account, role, warehouse, schema. It holds credentials, so it stays out of Git.

**Q. What is a target?**
A named environment such as dev or prod inside a profile. The same code runs in a different database or schema just by changing `--target`.

**Tricky Q. I set `+schema: mart`. Why did dbt create `dbt_myname_mart`?**
By default dbt joins the target schema and the custom schema. This stops developers overwriting each other. To use the exact name in production, override the `generate_schema_name` macro.

```sql
{% macro generate_schema_name(custom_schema_name, node) -%}
  {%- if target.name == 'prod' and custom_schema_name is not none -%}
    {{ custom_schema_name | trim }}
  {%- elif custom_schema_name is none -%}
    {{ target.schema }}
  {%- else -%}
    {{ target.schema }}_{{ custom_schema_name | trim }}
  {%- endif -%}
{%- endmacro %}
```

---

## 3. Models

**Concept**
A model is one `.sql` file with one `select` statement. The file name becomes the table or view name.
You don't write `insert`, `create` or a semicolon at the end. dbt adds what is needed based on the materialization.

**Code: staging model** `models/staging/stg_orders.sql`

```sql
with source as (
    select * from {{ source('jaffle_shop', 'orders') }}
)

select
    id          as order_id,
    user_id     as customer_id,
    order_date,
    status
from source
```

**Code: mart model** `models/marts/dim_customers.sql`

```sql
{{ config(materialized='table') }}

with customers as (
    select * from {{ ref('stg_customers') }}
),
orders as (
    select customer_id,
           min(order_date) as first_order_date,
           count(*)        as order_count
    from {{ ref('stg_orders') }}
    group by customer_id
)

select
    c.customer_id,
    c.first_name,
    o.first_order_date,
    coalesce(o.order_count, 0) as order_count
from customers c
left join orders o on c.customer_id = o.customer_id
```

**How to say it**
> "A model is just a select statement saved as a file. I keep each model small with one clear job, using CTEs, so it is easy to test and debug. Raw tables are read only in staging, and every other model reads through ref."

**Memory trick:** **One file = one select = one object.**

**Q&A**

**Q. Can one file create two tables?**
No. One SQL model builds one object. For two outputs I write two models.

**Q. How do you run one model?**
`dbt run --select dim_customers`. With parents use `+dim_customers`, with children `dim_customers+`.

**Tricky Q. Can two models have the same file name in different folders?**
Not in the same project. Model names must be unique, because `ref()` looks up by name.

---

## 4. ref() and the DAG

**Concept**
`ref('model_name')` is how one model reads another. It does two jobs:
1. Fills in the correct database and schema for the current environment.
2. Records the dependency, so dbt knows what to build first.

All these dependencies form the **DAG** (Directed Acyclic Graph): one-way arrows with no loops.

**Syntax**

```sql
select * from {{ ref('stg_orders') }}
select * from {{ ref('some_package', 'some_model') }}
```

**Forced dependency** (when the `ref` is inside an `if` block)

```sql
-- depends_on: {{ ref('upstream_parent_model') }}
```

**How to say it**
> "I never hardcode table names. With ref, the same code points to dev objects in dev and prod objects in prod, and dbt works out the run order itself. That same graph gives us lineage, so before changing a model I can see what depends on it."

**Memory trick:** **ref = Right name + Right order.**

**Q&A**

**Q. ref() vs source()?**
`source()` reads raw tables that dbt did not build. `ref()` reads models, seeds and snapshots that dbt built.

**Tricky Q. What if model A refs B and B refs A?**
dbt stops with a cycle error before running anything. I move the shared logic into a third model that both can use.

**Tricky Q. A model has a ref only inside `is_incremental()`. What happens?**
At parse time dbt may not see that dependency and can raise an error. I add the `-- depends_on:` comment with the ref at the top.

---

## 5. Sources and freshness

**Concept**
A source is a raw table loaded by another tool. You declare it once in YAML, then read it with `source()`.
You get lineage from the raw table, tests on raw data, and a **freshness** check to confirm data is still arriving.

**Code** `models/staging/sources.yml`

```yaml
version: 2

sources:
  - name: jaffle_shop
    database: raw
    schema: jaffle_shop        # default is the source name
    tables:
      - name: orders
        loaded_at_field: _etl_loaded_at
        freshness:
          warn_after:  {count: 12, period: hour}
          error_after: {count: 24, period: hour}
        columns:
          - name: id
            data_tests: [unique, not_null]
      - name: customers
```

```sql
select * from {{ source('jaffle_shop', 'orders') }}
-- compiles to: raw.jaffle_shop.orders
```

```bash
dbt source freshness
dbt test --select source:jaffle_shop
dbt run --select source:jaffle_shop+
```

In the newest versions, `loaded_at_field` and `freshness` are written under a `config:` block. Check which form your project's version uses.

**How to say it**
> "We declare raw tables as sources, so there is one place to change if a table moves. We also set freshness rules. In the pipeline we run source freshness first, so if the load has stopped we know before reports show old numbers."

**Memory trick:** Fresh milk → **warn** = "use it soon", **error** = "don't use it".

**Q&A**

**Q. Does a normal `dbt run` check freshness?**
No. It is a separate command, `dbt source freshness`. I add it as the first step of the job.

**Tricky Q. Freshness passed. Is the data correct?**
Not necessarily. Freshness only checks how old the latest row is. It does not check row counts or values, so I still need tests.

---

## 6. Seeds

**Concept**
Seeds are small CSV files kept in the `seeds/` folder. `dbt seed` loads them as tables.
Good for data that is small, rarely changes and has no source system, such as country codes or status mappings.

**Code** `seeds/country_codes.csv`

```
country_code,country_name
IN,India
US,United States
```

```bash
dbt seed
dbt seed --select country_codes
dbt seed --full-refresh      # needed when columns change
```

```sql
select o.*, c.country_name
from {{ ref('stg_orders') }} o
left join {{ ref('country_codes') }} c using (country_code)
```

**How to say it**
> "I use seeds only for small reference mappings that the business changes now and then. They are version controlled, so we can see who changed a mapping and when. I don't use seeds to load large or sensitive data."

**Memory trick:** A seed is **small**. You don't plant a tree as a seed.

**Q&A**

**Q. Can we load a 5 million row file with seeds?**
We should not. It is slow and bloats the Git repo. Use `COPY INTO` or Snowpipe.

**Tricky Q. Should PII go into a seed?**
No. A seed file sits in Git, where everyone with repo access can read it, and history keeps it even after deletion.

---

## 7. Materializations

**Concept**
Materialization means **how dbt saves the model** in the warehouse. The default is **view**.

| Type | What happens | Use when | Avoid when |
|---|---|---|---|
| **view** | Saves only the query | Light staging logic, need latest data | Heavy logic queried often |
| **table** | Rebuilds full table each run | Marts, dashboards | Very large data, rebuild too slow |
| **incremental** | Adds or updates only new rows | Large fact and event tables | Small tables (extra complexity) |
| **ephemeral** | No object; becomes a CTE | Small reusable step | You need to query it, or many models use it |
| **materialized view / dynamic table** | Platform keeps it refreshed | Need automatic refresh | Logic the platform doesn't support |

| | View | Table | Incremental |
|---|---|---|---|
| Build time | Fastest | Slowest | Medium |
| Query speed | Slower | Fast | Fast |
| Freshness | Latest | As of last run | As of last run |
| Complexity | Low | Low | Medium |

**Syntax**

```sql
{{ config(materialized='table') }}
```

```yaml
models:
  sales_dw:
    marts:
      +materialized: table
```

**Ephemeral example**

```sql
-- int_valid_orders.sql
{{ config(materialized='ephemeral') }}
select * from {{ ref('stg_orders') }} where status <> 'returned'
```

**Dynamic table** (on Snowflake, dbt uses this instead of materialized view)

```sql
{{ config(
    materialized='dynamic_table',
    target_lag='10 minutes',
    snowflake_warehouse='TRANSFORM_WH',
    on_configuration_change='apply'
) }}

select customer_id, sum(amount) as total_amount
from {{ ref('stg_payments') }}
group by customer_id
```

`on_configuration_change`: **apply** (change it, default), **continue** (warn and leave it), **fail** (stop the run).

**How to say it**
> "I start with a view. If queries become slow, I make it a table. If the table takes too long to rebuild, I move to incremental. So I add complexity only when I have a reason."

**Memory trick:** **V → T → I** = "**V**iew first, **T**able when slow to read, **I**ncremental when slow to build."

**Q&A**

**Q. Why not make everything a table?**
Every run would rebuild everything, which costs compute and time. Staging models that only rename columns are fine as views.

**Q. When would you choose a dynamic table over incremental?**
When I want Snowflake to manage refresh with a target lag and I don't want to write the incremental filter. I choose incremental when I need control over when it runs and how rows are merged.

**Tricky Q. Can you select from an ephemeral model in Snowflake?**
No. No object exists. It is pasted as a CTE into the models that ref it, so it is also hard to debug.

**Tricky Q. Is a view always cheaper than a table?**
No. A view costs nothing to build but runs its query every time someone reads it. A heavy view read all day can cost far more than one table build.

---

## 8. Incremental models (most asked)

**Concept**
The first run builds the full table. Later runs process only the new or changed rows that your filter picks, and add them to the same table.
This cuts run time and warehouse cost on large data.

**`is_incremental()` is true only when all four are true:**
1. The target object already exists as a table.
2. The model is materialized as `incremental`.
3. `--full-refresh` is not used.
4. dbt is in a run that really executes (not just parsing).

**Code: standard pattern**

```sql
{{ config(
    materialized='incremental',
    unique_key='order_id',
    incremental_strategy='merge',
    on_schema_change='append_new_columns'
) }}

select order_id, customer_id, status, amount, updated_at
from {{ ref('stg_orders') }}

{% if is_incremental() %}
  -- look back 3 days to catch late rows
  where updated_at >= (select dateadd(day, -3, max(updated_at)) from {{ this }})
{% endif %}
```

`{{ this }}` means the current target table.

**Strategies on Snowflake**

| Strategy | What it does | Use when |
|---|---|---|
| `merge` (default) | Update matching keys, insert new | Rows can change |
| `append` | Only insert | Logs and events that never change |
| `delete+insert` | Delete matching keys, insert again | Reload whole groups, e.g. a day |
| `insert_overwrite` | Empties the whole table and reinserts (on Snowflake) | Full overwrite, table object kept |
| `microbatch` | Processes by time batches | Very large time-series data |

**What merge looks like**

```sql
merge into fct_orders t
using new_rows s
   on t.order_id = s.order_id
when matched then update set t.status = s.status, t.amount = s.amount
when not matched then insert (order_id, status, amount)
                      values (s.order_id, s.status, s.amount);
```

**Useful configs**

```sql
{{ config(
    materialized='incremental',
    unique_key=['order_id', 'line_id'],
    merge_update_columns=['status', 'amount'],
    incremental_predicates=["DBT_INTERNAL_DEST.order_date > dateadd(day, -7, current_date)"],
    cluster_by=['order_date']
) }}
```

- `unique_key`: how to match rows. Can be one column or a list.
- `merge_update_columns`: update only these columns.
- `incremental_predicates`: limit how much of the **target** is scanned during merge.

**on_schema_change (when columns change)**

| Value | Behaviour |
|---|---|
| `ignore` (default) | New column is not added to the target |
| `fail` | Run stops with an error |
| `append_new_columns` | Adds new columns, keeps removed ones |
| `sync_all_columns` | Adds new and drops missing columns |

**None of these fills old rows.** Old rows show NULL in the new column.

**Full refresh**

```bash
dbt run --full-refresh --select fct_orders+
```

```sql
{{ config(full_refresh=false) }}   -- protect a huge table from accidental rebuild
```

Use full refresh when logic changes, history was corrected, or a new column needs old values.

**Backfill one new column without full refresh** `macros/backfill_order_channel.sql`

```sql
{% macro backfill_order_channel() %}
  {% set sql %}
    update {{ ref('fct_orders') }} t
       set order_channel = s.order_channel
      from {{ ref('stg_orders') }} s
     where t.order_id = s.order_id
       and t.order_channel is null
  {% endset %}
  {% do run_query(sql) %}
  {% do log('Backfill done', info=True) %}
{% endmacro %}
```

```bash
dbt run-operation backfill_order_channel
```

**How to say it**
> "For large fact tables we use incremental models. We filter on the updated timestamp with a lookback window for late records, and merge on a unique key so there are no duplicates. We test that key for unique and not null. When logic changes, we run a full refresh in a planned window."

**Memory trick:** **F-U-L-S** → **F**ilter, **U**nique key, **L**ookback, **S**chema change. Cover all four in any incremental answer.

**Q&A**

**Q. What happens without `unique_key`?**
dbt only inserts. A row that changed at the source appears twice.

**Q. How do you handle late arriving data?**
I reprocess a lookback window, for example the last 3 days, and rely on the unique key to update instead of duplicate. I also schedule a periodic full refresh if the business accepts the cost.

**Q. Your incremental model is still slow. What do you check?**
First, is the filter applied early, before joins? Second, is the merge scanning the whole target? I add `incremental_predicates` and clustering. Third, I check the Query Profile for partition pruning and spilling.

**Tricky Q. Merge fails with "Duplicate row detected". Why?**
The new batch has two rows with the same key, so Snowflake can't decide which one to use. I remove duplicates in the model:

```sql
qualify row_number() over (partition by order_id order by updated_at desc) = 1
```

**Tricky Q. Does `unique_key` create a unique constraint?**
No. It is only used to match rows. Snowflake standard tables don't enforce unique constraints, so I add a `unique` test.

**Tricky Q. `unique_key` column has NULLs. What happens?**
NULL never equals NULL in a join, so those rows can be inserted again and again. I keep key columns `not_null` or build a surrogate key.

---

## 9. Snapshots (SCD Type 2)

**Concept**
Source systems often overwrite values, so history is lost. A snapshot keeps every version of a row.
dbt adds `dbt_valid_from` and `dbt_valid_to`. The current row has `dbt_valid_to` = NULL (unless you set `dbt_valid_to_current`).

| order_id | status | dbt_valid_from | dbt_valid_to |
|---|---|---|---|
| 1 | pending | 2024-01-01 | 2024-01-02 |
| 1 | shipped | 2024-01-02 | NULL |

**Two strategies**
- **timestamp** (preferred): compares an `updated_at` column.
- **check**: compares listed columns. Use when there is no reliable timestamp.

**Newer YAML style (dbt 1.9+)** `snapshots/orders_snapshot.yml`

```yaml
snapshots:
  - name: orders_snapshot
    relation: source('jaffle_shop', 'orders')
    config:
      schema: snapshots
      unique_key: id
      strategy: timestamp
      updated_at: updated_at
      hard_deletes: invalidate     # ignore | invalidate | new_record
```

**Older SQL style (still seen in many projects)**

```sql
{% snapshot tickets_snapshot %}
{{ config(
    target_schema='snapshots',
    unique_key='ticket_id',
    strategy='check',
    check_cols=['ticket_status'],
    invalidate_hard_deletes=True
) }}
select * from {{ ref('tickets') }}
{% endsnapshot %}
```

```bash
dbt snapshot
dbt snapshot --select orders_snapshot
```

**Reading current rows**

```sql
select * from {{ ref('orders_snapshot') }} where dbt_valid_to is null
```

**How to say it**
> "Our source overwrites the status, so we use a snapshot to keep history. This gives SCD Type 2. We use the timestamp strategy where there is a trustworthy updated_at, and check strategy otherwise. Reports can then tell what the value was on any date we captured."

**Memory trick:** Snapshot = **photo album**. One photo per change you *saw*.

**Q&A**

**Q. timestamp vs check?**
Timestamp compares one column, so it is faster and also safe when new columns appear. Check compares column values, so I list only the columns that matter.

**Q. How are deleted source rows handled?**
By default they are ignored. With `hard_deletes: invalidate` the row is closed. With `new_record` a new row marked as deleted is added.

**Tricky Q. Status changed three times between two snapshot runs. How many versions are captured?**
Only the last state. A snapshot is not CDC; it sees data only when it runs. For every change I need CDC or Snowflake Streams.

**Tricky Q. Can you full-refresh a snapshot to fix it?**
`--full-refresh` does not rebuild snapshots. This protects history, which usually can't be created again from the source.

---

## 10. Tests

**Concept**
A test is a `select` that looks for bad rows. **Zero rows = pass. Any row = fail.**

```
dbt tests
├── Data tests  (check real data)
│   ├── Generic  : reusable, declared in YAML
│   └── Singular : one SQL file in tests/
└── Unit tests  (check logic with sample input, dbt 1.8+)
```

**Four built-in generic tests:** `unique`, `not_null`, `accepted_values`, `relationships`.

**Code: generic tests**

```yaml
version: 2

models:
  - name: stg_orders
    columns:
      - name: order_id
        data_tests: [unique, not_null]
      - name: status
        data_tests:
          - accepted_values:
              values: ['placed', 'shipped', 'completed', 'returned']
      - name: customer_id
        data_tests:
          - relationships:
              to: ref('stg_customers')
              field: customer_id
```

The key `tests:` is the old name and still appears in many projects. Newer versions prefer test inputs nested under `arguments:`.

**Severity and limits**

```yaml
      - name: amount
        data_tests:
          - not_null:
              config:
                where: "order_date >= dateadd(day, -7, current_date)"
                severity: error
                warn_if: ">0"
                error_if: ">100"
```

**Singular test** `tests/assert_positive_total_payments.sql`

```sql
select order_id, sum(amount) as total_amount
from {{ ref('stg_payments') }}
group by order_id
having sum(amount) < 0
```

**Custom generic test** `tests/generic/positive_value.sql`

```sql
{% test positive_value(model, column_name) %}
select * from {{ model }}
where {{ column_name }} < 0
{% endtest %}
```

```yaml
      - name: amount
        data_tests: [positive_value]
```

**Unit test**

```yaml
unit_tests:
  - name: test_cents_to_dollars
    model: stg_payments
    given:
      - input: source('stripe', 'payments')
        rows:
          - {id: 1, amount: 500}
    expect:
      rows:
        - {payment_id: 1, amount_usd: 5.00}
```

**Commands**

```bash
dbt test
dbt test --select stg_orders
dbt test --select test_type:generic
dbt test --select test_type:singular
dbt test --select test_type:unit
```

**How to say it**
> "Every primary key has unique and not null tests, and foreign keys have relationship tests. Business rules that are special go into singular tests, and if we repeat one, we turn it into a generic test. We use dbt build, so a failed test stops bad data from reaching downstream models."

**Memory trick:** **UNAR** → **U**nique, **N**ot null, **A**ccepted values, **R**elationships.

**Q&A**

**Q. Generic vs singular test?**
Generic is a parameterised test that I apply in YAML to many columns. Singular is one SQL query written for one specific rule.

**Q. Data test vs unit test?**
A data test checks the data we actually have. A unit test checks my SQL logic using small fake input, so I mostly run it in development and CI.

**Tricky Q. All tests pass but the report is wrong. How?**
Tests check only what I asked them to check. A wrong join can duplicate amounts while keys still look fine. I add reconciliation tests comparing totals with the source.

**Tricky Q. Does `relationships` fail on NULL foreign keys?**
No, NULLs are skipped. Add `not_null` if NULL is not allowed.

---

## 11. Documentation

**Concept**
dbt builds a documentation site from your project and warehouse metadata: descriptions, columns, compiled SQL and the lineage graph.

**Code**

```yaml
models:
  - name: dim_customers
    description: "One row per customer."
    columns:
      - name: customer_id
        description: "Primary key."
      - name: order_status
        description: '{{ doc("order_status") }}'
```

```markdown
{% docs order_status %}
placed, shipped, completed or returned
{% enddocs %}
```

```sql
{{ config(persist_docs={"relation": true, "columns": true}) }}  -- comments into Snowflake
```

```bash
dbt docs generate
dbt docs serve
```

**How to say it**
> "Documentation lives next to the code in YAML, so it is updated in the same pull request. The generated site shows lineage, which helps with impact analysis and onboarding new people."

**Memory trick:** **generate** = make it, **serve** = show it.

**Tricky Q. Does dbt write docs from SQL comments?**
No. Descriptions come from YAML and doc blocks. Column types and table details come from the warehouse.

---

## 12. Jinja, variables and macros

**Concept**
Jinja is a templating language that lets you use logic inside SQL. A macro is a reusable block, like a function.
Jinja runs first and produces plain SQL. Only that SQL goes to Snowflake.

| Symbol | Meaning | Example |
|---|---|---|
| `{{ }}` | Prints a value | `{{ ref('orders') }}` |
| `{% %}` | Logic | `{% if %}`, `{% for %}`, `{% set %}` |
| `{# #}` | Comment | `{# note #}` |

**Variables**

```yaml
# dbt_project.yml
vars:
  start_date: '2024-01-01'
```

```sql
where order_date >= '{{ var("start_date", "2024-01-01") }}'
```

```bash
dbt run --vars '{"start_date": "2025-01-01"}'
```

**Environment logic**

```sql
{% if target.name == 'dev' %}
  where order_date >= dateadd(day, -7, current_date)   -- less data in dev
{% endif %}
```

**Macro with parameter and default**

```sql
{% macro cents_to_dollars(column_name, scale=2) %}
    ({{ column_name }} / 100)::numeric(16, {{ scale }})
{% endmacro %}
```

```sql
select id as payment_id,
       {{ cents_to_dollars('amount') }} as amount_usd
from {{ source('stripe', 'payments') }}
```

**Macro with a loop**

```sql
{% set methods = ['bank_transfer', 'credit_card', 'gift_card'] %}

select
    order_id,
    {% for m in methods %}
    sum(case when payment_method = '{{ m }}' then amount else 0 end) as {{ m }}_amount
    {%- if not loop.last %},{% endif %}
    {% endfor %}
from {{ ref('stg_payments') }}
group by order_id
```

`loop.last` stops an extra comma at the end.

**Macro with condition**

```sql
{% macro filter_by_date(column_name, from_date=none) %}
    {% if from_date %}
        {{ column_name }} >= '{{ from_date }}'::date
    {% else %}
        {{ column_name }} >= current_date
    {% endif %}
{% endmacro %}
```

```sql
select * from {{ ref('stg_orders') }}
where {{ filter_by_date('order_date', '2024-01-01') }}
```

**How to say it**
> "When the same SQL logic appears in many models, I move it into a macro, so a fix is done in one place. I don't overuse Jinja, because readable SQL matters more. I check the output with dbt compile."

**Memory trick:** **Curly-curly prints, curly-percent thinks, curly-hash hides.**

**Q&A**

**Q. Macro vs model?**
A model creates data in the warehouse. A macro only generates SQL text that models or commands use.

**Q. How do you debug Jinja?**
Run `dbt compile` and read the SQL in `target/compiled/`. Inside macros I use `{{ log(value, info=True) }}`.

**Tricky Q. `var()` vs `env_var()`?**
`var()` is a project variable from `dbt_project.yml` or `--vars`. `env_var()` reads the operating system environment, used for account names and secrets.

**Tricky Q. Why does `run_query` sometimes fail with "None has no table"?**
During parsing, dbt doesn't run queries. I wrap the result handling in `{% if execute %}`.

```sql
{% set results = run_query('select distinct payment_method from ' ~ ref('stg_payments')) %}
{% if execute %}
  {% set methods = results.columns[0].values() %}
{% else %}
  {% set methods = [] %}
{% endif %}
```

---

## 13. Packages

**Concept**
A package is a dbt project that you install to reuse its macros, tests and models. Common ones: `dbt_utils`, `dbt_expectations`, `audit_helper`, `codegen`.

**Code** `packages.yml` (same level as `dbt_project.yml`)

```yaml
packages:
  - package: dbt-labs/dbt_utils
    version: [">=1.1.0", "<2.0.0"]
```

```bash
dbt deps      # installs into dbt_packages/
```

```sql
{{ dbt_utils.date_spine(
    datepart="day",
    start_date="cast('2024-01-01' as date)",
    end_date="cast('2025-01-01' as date)"
) }}
```

```sql
select {{ dbt_utils.generate_surrogate_key(['order_id', 'line_id']) }} as order_line_key, *
from {{ ref('stg_order_lines') }}
```

**How to say it**
> "Before writing a macro, I check if dbt_utils already has it. We fix the version range so an upgrade doesn't surprise us in production."

**Memory trick:** **deps = dependencies.** Add to YAML, then `deps`.

**Tricky Q. You added a package and get "macro not found". Why?**
I forgot `dbt deps`, or I called the macro without the package name prefix.

---

## 14. Hooks and operations

**Concept**
Hooks are SQL that runs automatically at set points. An operation is a macro you run by hand with `dbt run-operation`.

| Hook | Runs |
|---|---|
| `pre-hook` | Before a model, seed or snapshot is built |
| `post-hook` | After it is built |
| `on-run-start` | Once, at the start of the run |
| `on-run-end` | Once, at the end of the run |

**Code**

```sql
{% macro insert_audit(action_name) %}
  insert into raw.jaffle_shop.dbt_audits (audit_type) values ('{{ action_name }}')
{% endmacro %}
```

```yaml
# dbt_project.yml
on-run-start: "{{ insert_audit('run_start') }}"
on-run-end:   "{{ insert_audit('run_end') }}"

models:
  +pre-hook:  "{{ insert_audit('model_start') }}"
  +post-hook: "{{ insert_audit('model_end') }}"
```

```sql
{{ config(post_hook="alter table {{ this }} set data_retention_time_in_days = 1") }}
```

**Grants** (use the config, not a hook)

```yaml
models:
  sales_dw:
    marts:
      +grants:
        select: ['REPORTER']
```

**How to say it**
> "We use hooks for things dbt doesn't do by itself, such as audit logging or applying a policy. For access we use the grants config, because it is cleaner than writing grant statements in post-hooks."

**Memory trick:** **pre/post = per model. on-run = per run.**

**Tricky Q. 100 models and a project-level post-hook. How many times does it run?**
100 times, once per model. `on-run-end` runs once.

---

## 15. Analyses

**Concept**
SQL files in `analyses/` are **compiled but not executed**. No table or view is created.
Useful for one-off and audit queries that still need `ref()`.

```sql
-- analyses/running_total_by_account.sql
select account_id, txn_date,
       sum(amount) over (partition by account_id order by txn_date
                         rows unbounded preceding) as running_total
from {{ ref('fct_journal_entries') }}
```

```bash
dbt compile --select running_total_by_account
```

**How to say it**
> "I keep audit and ad-hoc queries in analyses, so they are version controlled and environment-aware. I copy the compiled SQL and run it in Snowflake."

**Memory trick:** Analysis = **written, not built.**

---

## 16. Commands and node selection

| Command | Use |
|---|---|
| `dbt debug` | Check setup and connection |
| `dbt deps` | Install packages |
| `dbt parse` | Read project, find errors |
| `dbt compile` | Create SQL without building |
| `dbt run` | Build models |
| `dbt test` | Run tests |
| `dbt seed` | Load CSVs |
| `dbt snapshot` | Capture history |
| `dbt build` | Seeds, models, snapshots and tests in DAG order |
| `dbt ls` | List selected resources |
| `dbt docs generate` | Build documentation |
| `dbt source freshness` | Check source age |
| `dbt run-operation` | Run a macro |
| `dbt retry` | Rerun from the point of failure |
| `dbt clean` | Delete target and packages folders |

**Selectors**

| Syntax | Meaning |
|---|---|
| `-s my_model` | Only this model |
| `-s +my_model` | Model and all parents |
| `-s my_model+` | Model and all children |
| `-s 2+my_model` | Model and two levels of parents |
| `-s @my_model` | Model, children, and all parents of those children |
| `-s tag:daily` | By tag |
| `-s path:models/marts` | By folder |
| `-s source:jaffle_shop+` | Source and everything after it |
| `-s model_a model_b` | **Space** = union (either) |
| `-s tag:daily,path:models/marts` | **Comma** = intersection (both) |
| `--exclude my_model` | Leave out |

Useful flags: `--target prod`, `--full-refresh`, `--fail-fast`, `--threads 8`, `--vars`.

**Memory trick:** **Plus on the left = look back (parents). Plus on the right = look ahead (children).** **Comma = and. Space = or.**

**Q&A**

**Q. `dbt run` vs `dbt build`?**
`run` builds only models. `build` also handles seeds, snapshots and tests in order, and skips downstream models when an upstream test fails.

**Q. `compile` vs `run`?**
`compile` only produces the SQL. `run` executes it and creates objects.

**Tricky Q. What does `threads` do? Is it the warehouse size?**
Threads is how many models dbt runs at the same time, only for models that don't depend on each other. Warehouse size is the compute power given to the queries. They are different settings.

---

## 17. Snowflake-specific features

```sql
{{ config(materialized='table', transient=false) }}    -- permanent table
{{ config(materialized='view', secure=true) }}         -- secure view
{{ config(query_tag='dbt_finance') }}                  -- track in QUERY_HISTORY
{{ config(snowflake_warehouse='BIG_WH') }}             -- bigger warehouse for one model
{{ config(copy_grants=true) }}                         -- keep grants on rebuild
{{ config(cluster_by=['order_date']) }}                -- clustering for large tables
```

**dbt Projects on Snowflake**
Snowflake can now store and run a dbt project as its own object, so you don't need a separate server to run it. It can be scheduled with Snowflake Tasks. `dbt docs serve` is not supported there.

```sql
EXECUTE DBT PROJECT analytics.dbt.sales_dw
  ARGS = 'build --select marts --target prod';
```

**Tricky Q. What type of table does dbt create in Snowflake by default?**
**Transient.** It has no Fail-safe and at most 1 day of Time Travel, so storage is cheaper. That is fine for data I can rebuild. For data I can't rebuild, I set `transient=false`.

**Tricky Q. Secure view: why not make every view secure?**
Secure views hide the definition and limit some optimizations, so they can be slower. I use them only for sensitive data.

---

## 18. Python models

**Concept**
On Snowflake, a `.py` model runs using Snowpark. The function returns a DataFrame, which dbt saves. Use it when logic is hard in SQL, such as ML features or complex text processing.
Supported materializations are `table` and `incremental`.

```python
def model(dbt, session):
    dbt.config(materialized="incremental", unique_key="order_id")
    df = dbt.ref("stg_orders")

    if dbt.is_incremental:
        sql = f"select max(updated_at) from {dbt.this}"
        max_ts = session.sql(sql).collect()[0][0]
        df = df.filter(df.updated_at >= max_ts)

    return df
```

**How to say it**
> "I prefer SQL. I use a Python model only when SQL becomes too complex, for example for a library based calculation. It still uses ref, so it stays in the same lineage."

**Tricky Q. In Python models is it `is_incremental()`?**
It is `dbt.is_incremental`, without brackets.

---

## 19. Deployment, CI/CD and access control

**Typical flow**

```
feature branch -> develop in own schema -> pull request
   -> CI: build only changed models -> review -> merge to main
   -> scheduled production job
```

**Git basics**

```bash
git checkout -b feature/add-order-channel
git add .
git commit -m "Add order channel"
git push -u origin feature/add-order-channel
```

**Slim CI** (build only what changed)

```bash
dbt build --select state:modified+ --defer --state ./prod-artifacts
```

- `state:modified+`: changed models and their children.
- `--defer`: read unchanged parents from production instead of rebuilding them.

**Production job**

```bash
dbt deps
dbt source freshness
dbt build --target prod
dbt docs generate
```

**Model access (dbt Core)**
`private`, `protected` (default), `public` control which models may `ref` a model. This is different from user permissions.

**User access (dbt platform)**

| Type | Meaning |
|---|---|
| License based | **Developer** (develop, run jobs), **Read-Only** (view docs and results), **IT** (manage users and billing) |
| Role based (RBAC, Enterprise plan) | Users are in groups; groups get permission sets per project |

SSO mapping can add users to groups from Okta or Microsoft Entra ID.
**Data access** is still controlled by Snowflake roles.

**How to say it**
> "Developers work in their own schema. A pull request triggers slim CI, which builds and tests only changed models and their children. After review we merge, and a scheduled job builds production with a service role that developers don't use directly."

**Memory trick:** **B-P-C-M-R** → **B**ranch, **P**ull request, **C**I, **M**erge, **R**un.

**Q&A**

**Q. How do you schedule dbt?**
dbt platform jobs, Airflow, Snowflake Tasks with dbt Projects on Snowflake, or a CI tool.

**Q. How do you roll back a bad change?**
Revert the commit, merge, and run the affected models again. For an incremental table I may need a full refresh or Snowflake Time Travel to restore data. Reverting code alone does not fix data already written.

---

## 20. Real-time scenario questions

Use this shape: **Problem → Check → Fix → Prevent.**

### S1. The nightly run grew from 30 minutes to 3 hours
**Check:** I look at model timings in `run_results.json` or the job history to find the slowest models, then open the Query Profile in Snowflake.
**Fix:** Common causes are full table rebuilds on grown data, views stacked on views, or poor pruning. I move big tables to incremental, turn heavy views into tables, and cluster where needed.
**Prevent:** I tag queries with `query_tag` and watch run time trend for each model.

### S2. Duplicate rows in a fact table
**Check:** Run the unique test, then see if duplicates come from the source or from my join.
**Fix:** Correct the join or add `qualify row_number()`, set the right `unique_key`, then full refresh that model.
**Prevent:** `unique` and `not_null` tests on the grain, and `dbt build` so failures block downstream.

### S3. A new source column is missing in the target
**Check:** The model is incremental with `on_schema_change='ignore'`, which is the default. Also check the column is selected in staging.
**Fix:** Set `append_new_columns`, then backfill with a macro or full refresh.
**Prevent:** Choose `on_schema_change` on purpose for every incremental model.

### S4. Dashboard shows yesterday's data, but the job is green
**Check:** `dbt source freshness`. The job can succeed while no new data arrived.
**Fix:** Get the ingestion fixed, then rerun from the source: `dbt build -s source:jaffle_shop+`.
**Prevent:** Freshness step at the start of the job with alerts.
# dbt Incremental Model: Late Arriving Records

## Problem
Some rows are **missing** from the incremental table, but the dbt job shows **success**.

## Root Cause
The model picks only rows newer than the latest row already in the table.

```sql
{% if is_incremental() %}
  where updated_at > (select max(updated_at) from {{ this }})
{% endif %}
```

**Example**

| order_id | updated_at | Reached Snowflake |
|---|---|---|
| 101 | Dec 28, 10:00 | Dec 28 |
| 102 | Dec 28, 15:00 | Dec 28 |
| 103 | Dec 28, 12:00 | Dec 29 (late) |

After Dec 28, the maximum `updated_at` is **15:00**. Order 103 has **12:00**, which is older, so it is **skipped**.

## Simple Solution

### Step 1: Add a lookback window and unique key
Read the last 3 days again. `unique_key` updates existing rows and inserts missing ones, so there are no duplicates.

```sql
{{ config(materialized='incremental', unique_key='order_id') }}

select order_id, amount, updated_at, _loaded_at
from {{ ref('stg_orders') }}

{% if is_incremental() %}
  where updated_at >= (
      select dateadd(day, -{{ var('lookback_days', 3) }}, max(updated_at))
      from {{ this }}
  )
{% endif %}

qualify row_number() over (partition by order_id order by updated_at desc) = 1
```

### Step 2: Backfill the old missing rows
Run once with a bigger window.

```bash
dbt run --select fct_orders --vars '{lookback_days: 30}'
```

If you don't know how old the gap is, run a full refresh.

```bash
dbt run --full-refresh --select fct_orders
```

### Step 3: Prevent it from happening again
Filter on **load time** (when the row reached Snowflake). A late row still has a new load time.

```sql
{% if is_incremental() %}
  where _loaded_at > (select max(_loaded_at) from {{ this }})
{% endif %}
```

Add a test to find orders that are in the source but not in the target.
File: `tests/assert_orders_match_source.sql`

```sql
select s.order_id
from {{ ref('stg_orders') }} s
left join {{ ref('fct_orders') }} t on s.order_id = t.order_id
where t.order_id is null
  and s._loaded_at < dateadd(hour, -24, current_timestamp)
```

## How to Say It in an Interview

> "In an incremental model, late arriving records can be missed. This happens when we filter only on rows greater than the maximum updated_at. The job succeeds, but some rows never reach the target.
>
> To fix it, I add a lookback window, for example 3 days, with a unique key. dbt reads recent data again and merges it, so there are no duplicates. Then I backfill the old gap with a bigger window or a full refresh.
>
> To prevent it, I filter on load time where it is available, and I add a test that compares the target with the source."

## Follow-up Question

**Q. Why not use a 90-day lookback?**
Each run would read and merge much more data, so it becomes slow and costly. I choose the window based on how late the data really arrives.

## Memory Trick
**Look back → Merge → Check**
### S5. Late records are missing from the incremental table
**Check:** The filter uses `> max(updated_at)`, so older rows arriving late are skipped.
**Fix:** Add a lookback window with a unique key, then backfill the gap.
**Prevent:** Filter on load time where available, and reconcile counts with the source.

### S6. One model fails in the middle of production
**Check:** Read the error and the compiled SQL in `target/`.
**Fix:** Correct it and use `dbt retry`, so finished models are not rebuilt.
**Prevent:** CI on every pull request.

### S7. You must rename a column used by many reports
**Check:** Look at lineage to find all children and exposures.
**Fix:** Add the new name and keep the old one for a while, inform users, then remove the old one.
**Prevent:** Model contracts or versions for important public models.

```yaml
models:
  - name: dim_customers
    config:
      contract: {enforced: true}
    columns:
      - name: customer_id
        data_type: number
        constraints:
          - type: not_null
```

### S8. Migrating stored procedures to dbt
**Steps:** Map sources and outputs, split the procedure into staging, intermediate and mart models, replace hardcoded names with `ref` and `source`, add tests, then run both in parallel and compare results with `audit_helper` before switching.

### S9. Snowflake cost from dbt is high
**Check:** Which models and warehouses use the most credits, using query tags and query history.
**Fix:** Incremental for big rebuilds, right-sized warehouse per model, fewer unnecessary runs, short auto-suspend, and smaller data in dev.

---

## 21. Rapid-fire tricky questions

| Question | Short answer |
|---|---|
| Default materialization? | View |
| Default incremental strategy on Snowflake? | merge |
| Default `on_schema_change`? | ignore |
| Default table type in Snowflake? | Transient |
| Which materialization creates no object? | Ephemeral |
| Does `dbt run` run tests? | No. `dbt build` does |
| Does `dbt compile` create tables? | No |
| Test passes when it returns? | Zero rows |
| Is `unique_key` a constraint? | No |
| Does a new column get old values? | No, NULL until backfill or full refresh |
| Can dbt ingest data from an API? | Not its job. Use an ingestion tool (seeds are only for small CSVs) |
| First run of an incremental model uses the filter? | No, it loads everything |
| Changed incremental logic. Are old rows updated? | No, full refresh needed |
| Snapshot captures every change? | No, only state at run time |
| Where is compiled SQL? | `target/compiled/` |
| Where is executed SQL? | `target/run/` |
| `+model` or `model+` for children? | `model+` |
| Are tests run on sources? | Yes, with `dbt test` |

**"Explain your dbt project" (60-second answer)**
> "We use dbt on Snowflake in an ELT setup. Raw data is loaded by ingestion tools and declared as sources with freshness checks. Staging models clean the data as views, intermediate models apply business logic, and marts are tables or incremental facts. We test keys and relationships, snapshot the dimensions that change, and share common logic through macros. Code is in Git with pull requests and CI, and a scheduled job runs dbt build in production."

Change this to match your real project. Say only what you have actually done. For anything else say "I know how it works, I have not used it in production."

---

## 22. Mistakes in the source material (don't say these)

Some of your pages (including the part marked "from ChatGPT, code not tested") have errors.

| In the material | Correct |
|---|---|
| `pip install dbt` | `pip install dbt-core dbt-snowflake` |
| Connection details in `dbt_project.yml`; `profiles.yml` in project folder | Connection is in `profiles.yml`, usually in `~/.dbt/` |
| `dbt snapshot --models x` | `dbt snapshot --select x` |
| dbt "caching" stores model results to speed up runs | Don't claim this. Use incremental models and good SQL |
| Add indexes on join columns | Snowflake standard tables have no indexes. Use clustering and pruning |
| Docs are generated from SQL comments | From YAML descriptions and doc blocks |
| `status == 'active'` in SQL | `status = 'active'` |
| `{% include "macros/x.sql" %}` | Not needed. Macros are available everywhere |
| `source('sales_data')` | `source()` needs two names: source and table |
| `f"..."` strings in Jinja | Join with `~` |
| `dbt_macro('name')` | Call directly: `{{ name() }}` |
| `dbt_utils.run_sql(...)` | Use `run_query(...)` |
| `generate_series()` as a dbt function | Use `dbt_utils.date_spine` |
| `{{ execution_date }}` | Use `var()` or `run_started_at` |
| `{% if environment == 'production' %}` | `{% if target.name == 'prod' %}` |
| `{{ var(ABC) }}` | Quotes: `{{ var('ABC') }}` |
| `dbt_utils.dimensions(5)` | `dbt_utils.group_by(5)` |
| Loops that leave a trailing comma | Use `{% if not loop.last %},{% endif %}` |

---

## 23. One-page memory sheet

| Topic | Remember |
|---|---|
| dbt | **T** of ELT |
| Layers | **S-I-M**: Staging, Intermediate, Marts |
| ref | Right name + right order |
| Materializations | View → Table → Incremental |
| Incremental | **F-U-L-S**: Filter, Unique key, Lookback, Schema change |
| Snapshot | Photo album = SCD2 |
| Tests | **UNAR**; zero rows = pass |
| Jinja | Curly prints, percent thinks, hash hides |
| Selectors | Left plus = parents, right plus = children |
| CI/CD | **B-P-C-M-R**: Branch, PR, CI, Merge, Run |
| Scenario answer | Problem → Check → Fix → Prevent |

**Last-day revision order:** Incremental → Materializations → Tests → Snapshots → ref/source → Macros → Scenarios.
