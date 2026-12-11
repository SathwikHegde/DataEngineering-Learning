
Section 20: Spark Physical Execution & Performance Tuning

This guide breaks down how the Spark Catalyst Optimizer executes queries under the hood, how to read Spark UI metrics, and which cluster tuning settings matter most on Databricks. Aligned with the Data Engineer Associate certification blueprint, it shows how to spot execution bottlenecks, fix small-file fragmentation, and optimize distributed data layouts.
Refer to image_b9238b.png for the runtime execution timeline and module order.

Technical Overview

• Total Duration: 16 minutes
• Total Modules: 3
• Core Focus: Spark execution hierarchy, small-file fragmentation, shuffle latency, data skew fixes, and disk spill troubleshooting.

Curriculum Breakdown


136. Distributed Execution Mechanics (4 min)

• Execution Hierarchy: Traces how PySpark DataFrame and Spark SQL queries break down into physical execution units on a cluster:
\(\text{Application}\longrightarrow \text{Job}\longrightarrow \text{Stage}\longrightarrow \text{Task}\)
• Lazy Evaluation & Operator Pipelining: The Catalyst Optimizer inspects your query plan and fuses consecutive narrow transformations (such as select() and filter()) into a single physical stage—avoiding extra data serialization and keeping data in CPU cache.
• Driver-Executor Architecture: The Driver node manages the SparkSession and schedules the execution graph (DAG), while Executor nodes process individual data partitions in parallel across worker CPU cores.

137. I/O Optimization & File Fragmentation (5 min)

• The Small File Problem: Frequent streaming and micro-batch writes often generate thousands of tiny, kilobyte-sized Parquet files. Too many small files slow down queries by triggering cloud storage API rate limits and metadata listing delays.
• Data Skipping with _delta_log: Delta Lake stores file-level min/max column statistics in its transaction log. During query planning, Spark checks these stats and skips irrelevant Parquet files before reading any data from disk.
• Auto-Compaction & Optimized Writes: Enabling spark.databricks.delta.optimizeWrite.enabled and spark.databricks.delta.autoCompact.enabled automatically merges small outputs into evenly sized ~1 GB files during writes, keeping table storage healthy.

138. Network Exchanges, Partitions & Memory Management (6 min)

• Wide Transformations & Shuffles: Operations that redistribute data across nodes (such as groupBy(), join(), and distinct()) trigger a network Exchange (shuffle)—typically the biggest I/O bottleneck in distributed Spark jobs.
• Data Skew: Happens when uneven partition keys send a massive share of data to a single task. Most worker cores sit idle while waiting for one slow "straggler" task to finish.
• Disk Spilling: When an executor runs out of JVM execution memory during a heavy shuffle or skewed join, Spark writes temporary partition data to local SSDs. While this prevents Out-of-Memory (OOM) crashes, disk I/O significantly slows down execution.

Core Certification Exam Concepts

• Narrow vs. Wide Transformations: Narrow transformations (map(), filter()) compute results inside existing partitions with zero network movement. Wide transformations (repartition(), join()) move data across the network via an Exchange shuffle, creating stage boundaries in the DAG.
• Adaptive Query Execution (AQE): Optimizes query plans dynamically at runtime using live statistics. AQE automatically merges tiny shuffle partitions, splits skewed partitions into smaller tasks, and converts Sort-Merge Joins (SMJ) into fast Broadcast Hash Joins (BHJ) when runtime table sizes fall below the broadcast threshold.
• Spotting Data Skew in the Spark UI: The clearest sign of data skew in the Spark UI is a wide gap between the Max Task Time and the Median (or 75th Percentile) Task Time within a stage.
← Back to Section 19: Delta Sharing & Lakehouse Federation | Next Section: Section 21: Advanced Databricks Workflows →
Would you like to adjust the format (such as an ultra-compact exam cheat sheet or bullet-only summary), or test yourself with a practice question on Adaptive Query Execution (AQE) and Spark UI metrics?
