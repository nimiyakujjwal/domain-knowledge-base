# Interview Q&A — System Design & Data Engineering

> **Domain:** Technology  
> **Sub-topic:** System Design, Data Platforms, Cloud Architecture  
> **Difficulty:** Mixed  
> **Last updated:** 2026-06-19

---

## Question Bank

---

### Q1. Design a real-time fraud detection system for a payments company processing 50,000 transactions per second.

**What the interviewer is testing:** System design depth; ability to handle scale, latency, and reliability trade-offs.

**Model Answer:**

Start by clarifying requirements:
- Latency: must a decision block the transaction (synchronous <100ms) or run async (flagging post-authorisation)?
- False-positive tolerance: high FP rates frustrate customers; FN rates cause losses.
- Model type: rules-based, ML, or hybrid?

**Architecture (synchronous path):**

```
Payment Event → Kafka Topic → Stream Processor (Flink / Spark Streaming)
                                     ↓
                           Feature Enrichment
                           (user history, velocity, geolocation)
                                     ↓
                           ML Inference Service (low-latency, <20ms)
                           (served via REST or gRPC, model in memory)
                                     ↓
                           Decision → Allow / Block / Step-Up Auth
                                     ↓
                           Write result to decision DB + audit log
```

**Key design decisions:**
- **Feature store** (Redis/Feast) for pre-computed user-level features (30-day spend velocity, device fingerprint) — avoids expensive real-time DB joins.
- **Model serving:** ONNX or TorchServe with <20ms p99; multiple replicas behind a load balancer.
- **Rules engine** alongside ML: rules catch known fraud patterns without model latency; ML catches novel patterns.
- **Exactly-once semantics** in Kafka to ensure no transaction is evaluated twice or missed.
- **Circuit breaker:** if ML service is unavailable, fall back to rules-only — never block all transactions.

**Key Points to Hit:**
- Define latency and consistency requirements upfront
- Feature store as a distinct layer
- Fallback / degraded mode (resilience)
- Mention model drift monitoring and feedback loop for retraining

**Follow-up Questions to Expect:**
- "How would you retrain the model without taking the system offline?"
- "How do you handle concept drift?"
- "How would you handle 10× traffic spike during a sales event?"

---

### Q2. What is the CAP theorem and how does it influence database choice?

**What the interviewer is testing:** Distributed systems fundamentals; ability to map theory to practical technology choices.

**Model Answer:**

The CAP theorem states that a distributed data store can guarantee at most two of the following three properties simultaneously:

- **Consistency (C):** Every read receives the most recent write (or an error).
- **Availability (A):** Every request receives a non-error response — even if it's not the most recent data.
- **Partition Tolerance (P):** The system continues operating even if network partitions occur (some nodes can't reach others).

Since network partitions are unavoidable in distributed systems, the real trade-off is **CP vs. AP**:

| Trade-off | Databases | When to choose |
|---|---|---|
| CP (Consistency + Partition Tolerance) | HBase, Zookeeper, etcd, MongoDB (strong mode), CockroachDB | Financial transactions, inventory counts, distributed locks |
| AP (Availability + Partition Tolerance) | Cassandra, DynamoDB (eventually consistent), CouchDB | Shopping carts, social media feeds, DNS, session data |

**Important nuances:**
- PACELC extends CAP: even without a partition, systems trade off Latency vs. Consistency.
- Modern databases often offer tunable consistency (DynamoDB's `ConsistentRead`, Cassandra's quorum levels) — you choose on a per-query basis.
- RDBMS (Postgres, MySQL) are CA in theory but can't be in a distributed setup — they sacrifice partition tolerance or use synchronous replication to preserve consistency.

**Key Points to Hit:**
- P is always required; real choice is C vs. A
- Concrete examples mapped to real databases
- Mention PACELC as a more nuanced model if senior

---

### Q3. Explain the difference between ETL and ELT. When would you use each?

**What the interviewer is testing:** Data engineering fundamentals; pragmatic judgement on tooling.

**Model Answer:**

**ETL (Extract → Transform → Load)**  
Data is extracted from source, transformed in an intermediate layer (e.g. a Spark cluster or custom code), then loaded into the target.
- Best when: transformation is complex or requires data from multiple sources mid-pipeline, target system has limited compute, or data must be anonymised before loading for compliance reasons.
- Tools: Apache Spark, Informatica, Talend, custom Python.

**ELT (Extract → Load → Transform)**  
Raw data is loaded into the target warehouse first; transformations run inside the warehouse using SQL.
- Best when: target is a powerful columnar warehouse (Snowflake, BigQuery, Redshift) where compute is cheap and elastic; the raw data is valuable to preserve; iterative transformation via dbt is preferred.
- Tools: Fivetran / Airbyte (ingest) + dbt (transform) is the modern stack.

**Trade-offs:**

| Dimension | ETL | ELT |
|---|---|---|
| Raw data preserved | No — transformed before load | Yes — bronze/raw layer always available |
| Warehouse cost | Lower (pre-filtered) | Higher (store + compute raw data) |
| Iteration speed | Slower (redeploy pipeline) | Faster (re-run dbt model) |
| Compliance | Easier to mask PII pre-load | Requires warehouse-level governance |

**Key Points to Hit:**
- ELT is the default in modern cloud-native stacks — mention Fivetran + dbt
- ETL is not obsolete — PII masking, complex multi-source joins before load, streaming still use it
- Medallion architecture fits naturally with ELT

---

### Q4. Tell me about a time you had to make a technical decision with incomplete information under time pressure.

**What the interviewer is testing:** Behavioural — technical judgement, risk management, communication.

**Model Answer (STAR):**

**Situation:** During a data platform migration to Snowflake, two weeks before the go-live cutover, we discovered that a critical legacy ETL job was using a non-standard date function not supported in Snowflake SQL. The job processed daily sales reports consumed by the finance team at 6am.

**Task:** I had to decide: rewrite the transformation in dbt (correct long-term but risky given timeline) or apply a compatibility shim in a Python UDF (faster but adds technical debt).

**Action:** I did a rapid spike (2 hours): I profiled the affected data volume (18 months of sales), estimated rewrite effort (~1.5 days), and stress-tested the UDF approach in a dev environment. I then documented both options with risks, shared them in a Slack thread with the lead engineer and data owner, and recommended the dbt rewrite because the UDF would become a maintenance burden on every future Snowflake upgrade. I committed to owning the rewrite personally with a clear delivery checkpoint at 24 hours.

**Result:** Rewrite completed in 22 hours. The go-live ran on schedule. The dbt model has since been extended three times with no regressions.

**Key Points to Hit:**
- Time-boxed spike before deciding (evidence-based, not gut)
- Communicated options transparently with trade-offs
- Took personal ownership of the riskier-but-correct path

---

## Tips for This Topic

- For system design: always clarify requirements before drawing boxes. Scale (QPS, data volume) changes the answer.
- DORA metrics (deployment frequency, lead time, MTTR, change failure rate) are the standard framework for discussing DevOps maturity — know them.
- If asked about cloud cost, mention FinOps and right-sizing — signals commercial awareness.
