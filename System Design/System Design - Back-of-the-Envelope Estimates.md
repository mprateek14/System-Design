

**Tags:** #SystemDesign #InterviewPrep #Scalability #CheatSheet

---

## 1. Latency Numbers (The "Jeff Dean" List)
*Memorize the order of magnitude (Powers of 10).*

| Operation | Time (Approx) | Human Analogy |
| :--- | :--- | :--- |
| **L1 Cache Reference** | 0.5 ns | Heartbeat |
| **L2 Cache Reference** | 5 ns | Yawn |
| **Mutex Lock / Unlock** | 100 ns | Making Coffee |
| **Main Memory (RAM) Ref** | 100 ns | |
| **Compress 1KB (Zippy)** | 10 μs | |
| **Send 2KB over 1 Gbps Network** | 20 μs | |
| **SSD Random Read** | 150 μs | |
| **Read 1 MB seq. from Memory** | 250 μs | |
| **Round Trip (Same Data Center)** | 500 μs (0.5 ms) | Walking to neighbor's house |
| **Read 1 MB seq. from SSD** | 1 ms | |
| **Disk Seek (HDD)** | 10 ms | |
| **Read 1 MB seq. from HDD** | 20 ms | |
| **Packet Round Trip (CA to Netherlands)** | 150 ms | Mailing a letter |

> [!NOTE] Key Takeaways
> * **RAM vs Disk:** RAM is ~1000x faster than Disk. (Reason for Caching).
> * **Seq vs Random:** Sequential access is much faster than random seeks. (Reason for Kafka/LSM Trees).
> * **Location:** Same DC (0.5ms) is ~300x faster than Cross-Region (150ms). (Reason for CDN/Edge).

---

## 2. Throughput Rules of Thumb
*Use these "safe" numbers to estimate server counts.*

| Component | Estimated Capacity (Single Node) |
| :--- | :--- |
| **Commodity Web Server** | 5,000 - 10,000 QPS (Stateless) |
| **SQL Database (MySQL/PG)** | 1,000 - 3,000 Writes/sec<br>10,000+ Reads/sec |
| **NoSQL (Cassandra/Dynamo)** | 10,000+ Writes/sec |
| **Cache (Redis)** | 100,000+ OPS |
| **Message Queue (Kafka)** | 100,000+ Msg/sec (per partition) |

---

## 3. Data Size Estimations
*Standard sizes for storage calculations.*

| Data Type | Size Estimate |
| :--- | :--- |
| **Boolean** | 1 byte |
| **Char** | 2 bytes |
| **Integer** | 4 bytes |
| **Long / Double** | 8 bytes |
| **Timestamp** | 8 bytes |
| **UUID** | 16 bytes (bin) / 36 bytes (str) |
| **Short URL (7 chars)** | 7 bytes |
| **User Metadata** | ~1 KB |
| **Thumbnail Img** | ~50 KB |
| **Hi-Res Img** | 2 - 5 MB |
| **Video (HD)** | 50 MB / minute |

---

## 4. Math Shortcuts
*Approximations for mental math.*

### Powers of Two
| Power | Exact | Interview Approx | Name |
| :--- | :--- | :--- | :--- |
| $2^{10}$ | 1,024 | **1 Thousand** ($10^3$) | 1 KB |
| $2^{20}$ | 1,048,576 | **1 Million** ($10^6$) | 1 MB |
| $2^{30}$ | 1,073,741,824 | **1 Billion** ($10^9$) | 1 GB |
| $2^{40}$ | ... | **1 Trillion** ($10^{12}$) | 1 TB |
| $2^{50}$ | ... | **1 Quadrillion** ($10^{15}$) | 1 PB |

### Time Constants
* **Seconds in a Day:** ~86,400 $\rightarrow$ Use **100,000** for fast division.
* **Requests per Month to QPS:** * Formula: `Requests / 2.5 million`
	* *Example:* 1 Billion req/month $\approx$ 400 QPS.

---

## 5. Availability (The Nines)

| Availability | Downtime / Year | Downtime / Day |
| :--- | :--- | :--- |
| **99%** | 3.65 days | ~15 mins |
| **99.9%** | 8.76 hours | ~1.5 mins |
| **99.99%** | 52.6 mins | ~9 secs |
| **99.999%** | 5.26 mins | ~0.8 secs |
| **99.9999%** | 31.5 secs | ~0.08 secs |

---