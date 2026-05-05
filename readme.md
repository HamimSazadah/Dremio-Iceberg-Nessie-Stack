# Modern Big Data Technology Stack (Dremio)

After discussing Trino, this section covers Dremio, one of the modern big data tools widely used in recent projects.

Dremio is often chosen due to its:
- Easy installation and configuration
- User-friendly web UI
- Built-in acceleration and semantic layer

However, the Community Edition has limitations, especially around RBAC (Role-Based Access Control).

## Trino vs Dremio Comparison
| Aspect | Trino | Dremio |
| ---------------------------- | ---------------------------------------- | ---------------------------------------------------- |
| **Tool Type** | Distributed SQL Query Engine | Data Lakehouse Platform (Query + Semantic Layer) |
| **Primary Focus** | Federated multi-source query | BI-ready lakehouse with acceleration |
| **Use Case** | Data engineers, ad-hoc queries | Data analysts, BI, dashboards |
| **UI** | ❌ No built-in UI | ✅ Full web-based UI |
| **Query Engine** | Pure SQL engine | SQL engine + optimizer + acceleration |
| **Performance Optimization** | Depends on source & tuning | Built-in **Reflections (materialized acceleration)** |
| **Caching / Acceleration** | ❌ Not native | ✅ Supported (Reflections) |
| **Semantic Layer** | ❌ Not available | ✅ Available (datasets, virtual datasets) |
| **Data Catalog** | External (Hive, Nessie, Glue, etc.) | Built-in catalog |
| **Iceberg Support** | ✅ Native | ✅ Native |
| **Nessie Support** | ✅ Native | ⚠️ Limited (OSS partial, Enterprise via Arctic) |
| **S3 / MinIO Support** | ✅ Native | ✅ Native |
| **Federated Query** | ✅ Very strong | ⚠️ Available but lake-focused |
| **Connectors** | Extensive (MySQL, Kafka, Hive, etc.) | More limited than Trino |
| **BI Integration** | External tools (Superset, Tableau) | BI-friendly (built-in) |
| **User Management** | Basic | More advanced |
| **Deployment** | Lightweight | Heavier (requires more resources) |
| **Learning Curve** | More technical (engineer-oriented) | More user-friendly |
| **Open Source** | 100% OSS | OSS + Enterprise |
| **Main Strength** | Flexible, lightweight, strong federation | Fast BI + acceleration |
| **Main Weakness** | No UI & no native acceleration | Resource-heavy, some features are enterprise-only |

## Services Overview
| Service | URL | Function | Username | Password |
| ------------- | ------------------------------------------------ | ------------------ | -------- | ----------- |
| MinIO Console | [http://localhost:9001](http://localhost:9001) | Object Storage | admin | password123 |
| Nessie API | [http://localhost:19120](http://localhost:19120) | Versioned Metadata | - | - |
| Dremio UI | [http://localhost:9047](http://localhost:9047) | Query Engine / UI | - | - |
| PostgreSQL | - | OLTP Database | nessie | nessie |
## How to Run
1. Start all services:
    ```bash
    docker compose up -d
    ```
2. Create a bucket:
   - Open MinIO UI → http://localhost:9001
   - Create bucket: `iceberg-warehouse`
3. Setup Dremio:
   - Open http://localhost:9047
   - Create user and login
4. Configure Data Sources:
   - Add Sample Source
   - Add Nessie Source
![conn](img/nessie-conn.png)![conn](img/nessie-conn2.png)
Connection properties:
    ```properties
    fs.s3a.path.style.access=true
    fs.s3a.endpoint=minio:9000
    dremio.s3.compat=true
    ```
    - **Disable**: Encrypt connection
1. Format sample dataset ![format1](img/format.png)![format1](img/format2.png)
## Dremio Query Example
```sql
-- Create Iceberg table in Nessie from sample data
CREATE TABLE nessie.main.customer AS
SELECT *
FROM Samples."samples.dremio.com".tpcds_sf1000.customer;
```
After execution:
- Data will be stored in MinIO (Iceberg warehouse)
- Metadata managed by Nessie
## Notes
- Dremio Reflections significantly improve query performance for BI workloads
- OSS version lacks full RBAC and governance features
- Suitable for:
  - Self-service analytics
  - Data exploration
  - Dashboard acceleration
## References
https://docs.dremio.com/current/get-started/
## Closing

Happy exploring :) 🚀