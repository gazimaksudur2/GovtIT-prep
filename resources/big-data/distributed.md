# Hadoop and distributed computation

[Big data](README.md) · [Core resources](../README.md)

## Essential — separate storage from computation

The Hadoop Distributed File System (HDFS) splits a large file into blocks held on DataNodes. The NameNode manages the namespace and metadata linking files to blocks and their locations. A client obtains block locations from the metadata service, then reads content from the relevant DataNodes. Replication can place copies on separate nodes or racks.

YARN manages cluster resources and schedules application work. MapReduce is a computation model. A task can run near the data it reads to reduce network traffic. The [Apache HDFS architecture guide](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html) explains these storage roles.

## Worked numerical — blocks and replicas

Assume a 650 MiB file, a 128 MiB block size, three replicas per block and enough distinct storage nodes. Ignore metadata and filesystem overhead.

1. Five complete blocks hold 640 MiB. A sixth holds the remaining 10 MiB.
2. Logical blocks = ceiling(650/128) = 6. Stored block copies = 6 × 3 = 18.
3. Replicated content = (5 × 128 + 10) × 3 = 1,950 MiB. The partial final block stores its actual content. Multiplying 18 by the maximum block size would overestimate it.

Many tiny files can burden the metadata service even when their total byte size is modest. Replication improves availability after certain node failures. Keep separate recoverable history for accidental deletion.

## Worked trace — MapReduce totals

Suppose validated input records contain a branch and a posted amount. Two workers read separate partitions. The aim is one sum per branch.

```text
Input 1     (North,40) (East,20) (North,10)
Input 2     (East,30) (North,15)

Map         emit (branch, amount) for each accepted record
Shuffle     North → [40,10,15]     East → [20,30]
Reduce      North → 65             East → 50
```

Map produces key-value pairs. Partitioning sends equal keys to the same reducer. Shuffle and grouping bring their values together. Reduce combines the group. Sum of outputs = 115, the original total. See the [Apache MapReduce tutorial](https://hadoop.apache.org/docs/stable/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html).

A **combiner** can perform optional local aggregation. Worker 1 could send (North,50) for its two North records. The result must remain correct if the combiner runs zero or multiple times. An extremely popular key can overload one reducer even when the input files have equal size. This is data skew.

## Important — compare execution models

A traditional Hadoop MapReduce job uses map and reduce stages with intermediate data transferred between workers. Chaining jobs often materializes results in storage. Spark can arrange several transformations as a directed acyclic graph and reuse cached partitions across repeated work. It can also spill to disk. A distributed engine still pays for coordination, network transfers and uneven partitions. For a small branch report, a single SQL query may be simpler.

## Original written practice

**Question 1.** Why is averaging the two workers' local North averages incorrect?

**Model answer.** The local averages are 25 and 15. Their simple mean is 20, but the correct result is 65/3 ≈ 21.67. Send pairs of sum and count, (50,2) and (15,1), then divide combined sum by combined count.

**Question 2.** A 256 MiB file uses 128 MiB blocks and a replication factor of three. Is an extra empty block needed?

**Model answer.** No. Two full blocks give six stored copies and 768 MiB of replicated content. The ceiling of an exact integer remains that integer.
