- follows medallion architecture (silver/bronze/gold) depending on how clean data is 
- why tables? tables hold information about the files.so for analytics they're needed indeed
- parquet format (unlike csv which stores row after row, this stores column by column)
- why parquet?
	- analytics read a few cols across many rows 
	- compression works better(a column full of webp, webp, avif, webp compresses to nothing)
 	- files carry min/max stat per chunk 
	- its an open standard so clichouse can read it 


parquet is not human readable though 
- iceberg helps being the layer which sits on top of many paquet files and iceberg converts them to table 
- 

---

scope :


- Accept image uploads and store immutable originals in MinIO.
- Validate images and quarantine invalid ones.
- Extract metadata: dimensions, format, EXIF, dominant colors, perceptual hashes.
- Generate optimized renditions in different sizes and formats.
- Store structured metadata in Parquet files managed by Apache Iceberg.
- Maintain operational state, job history and lineage in PostgreSQL.
- Load curated analytical data into ClickHouse.
- Support incremental processing, retries, backfills and idempotency.
- Support Kafka-based usage events.
- Include data quality checks, observability, compaction and throughput testing.

---
object storage: miniIO,
db : pg
table format: iceberg
file format: parquet
iceberg catalog : rest catalog implementation
analytics: clickhouse
orchestration : temporal + our own go
metrics : prom
local infra: docker compose

---

temporal, miniIO,pg,iceberg,clickhouse,kafka,prom

---
NOTE: temporal has its own persistence requirements
Yes. Run Temporal’s dev server separately; it uses its own embedded persistence, so your application only needs one PostgreSQL database. No separate Temporal DB required locally.
---
