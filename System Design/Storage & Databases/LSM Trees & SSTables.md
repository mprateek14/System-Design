# Log-Structured Merge (LSM) Trees and SSTables – In-Depth Guide  

## 🚀 Introduction  

When designing **high-throughput, write-optimized** storage systems, traditional **B-Trees** struggle with frequent disk writes and random I/O. **Log-Structured Merge (LSM) Trees** solve this problem by batching writes, reducing random disk access, and optimizing for sequential I/O.  

### 📌 Key Takeaways:  
✅ **LSM Trees optimize write-heavy workloads** by batching and merging data efficiently.  
✅ **SSTables (Sorted String Tables)** store LSM Tree data in a format optimized for fast reads and range queries.  
✅ **Databases like Apache Cassandra, LevelDB, and RocksDB** use LSM Trees to handle large-scale data.  

---

# 📜 1. Understanding LSM Trees  

### 🔹 **What is an LSM Tree?**  
An **LSM (Log-Structured Merge) Tree** is a **write-optimized** data structure designed to handle **large amounts of writes efficiently**. Instead of modifying disk structures directly (like a B-Tree), an LSM Tree:  
- **Writes data sequentially to an in-memory buffer (MemTable)**.  
- **Flushes full MemTables to immutable SSTables on disk**.  
- **Merges SSTables in the background to optimize space and read performance**.  

---

## 🔹 2. Core Components of LSM Trees  

### 🏗️ **1. MemTable (In-Memory Table)**
- A **sorted in-memory structure** (often implemented as a **Red-Black Tree or Skip List**).  
- New writes go **directly into the MemTable**.  
- When the MemTable is **full**, it is **flushed** to disk as an SSTable.  

### 💾 **2. SSTables (Sorted String Tables)**
- **Immutable disk-based storage files** containing sorted key-value pairs.  
- Used to **persist data efficiently**.  
- **Merges are performed periodically** to keep SSTables optimized.  

### 🔄 **3. Compaction Process**
- **Reduces the number of SSTables** by merging older tables.  
- Removes **deleted** or **overwritten** values.  
- Improves **read efficiency** by reducing the number of files to search.  

### 🗑️ **4. Write-Ahead Log (WAL)**
- Every write is **logged before inserting into the MemTable**.  
- Prevents data loss if the system crashes before MemTable is flushed.  

---

# 🔥 3. How LSM Trees Work?  

### **📝 Write Path**
1️⃣ **Insert data into MemTable (sorted structure in memory).**  
2️⃣ **MemTable grows until it reaches a size limit.**  
3️⃣ **MemTable is flushed to disk as a new SSTable.**  
4️⃣ **Write-Ahead Log (WAL) ensures crash recovery.**  

### **🔎 Read Path**
1️⃣ **Check MemTable for the key.**  
2️⃣ **If not found, search recent SSTables.**  
3️⃣ **If still not found, go to older SSTables.**  
4️⃣ **Use Bloom Filters to quickly skip unnecessary SSTables.**  

### **🔄 Compaction Process**
1️⃣ **Pick multiple small SSTables.**  
2️⃣ **Merge them into a larger SSTable.**  
3️⃣ **Delete obsolete SSTables to save space.**  
4️⃣ **Ensure data is kept sorted and up-to-date.**  

---

# 📊 4. LSM Trees vs. B-Trees  

| Feature       | LSM Trees 🌳 | B-Trees 🌴 |
|--------------|-------------|-------------|
| **Write Performance** | ✅ **Fast (Batching & Sequential Writes)** | ❌ Slow (Random Disk Writes) |
| **Read Performance** | ❌ Slower (Multiple SSTables to check) | ✅ Fast (One disk lookup) |
| **Storage Efficiency** | ✅ **Compaction removes stale data** | ❌ More space used (No compaction) |
| **Use Cases** | ✅ **High-write workloads** | ✅ **Balanced read-write workloads** |

---

# 📚 5. Why Do Databases Use LSM Trees?  

### ✅ **Advantages**
- **Super fast writes** due to batching.  
- **Efficient storage usage** with periodic compaction.  
- **Designed for large-scale distributed systems.**  

### ❌ **Disadvantages**
- **Reads are slower** due to multiple SSTables.  
- **Compaction can cause high disk I/O.**  

📌 **Examples of Databases Using LSM Trees**:  
- **Apache Cassandra**  
- **RocksDB (used in MyRocks for MySQL, Facebook, etc.)**  
- **Google Bigtable**  
- **LevelDB (used in Chrome, Ethereum, etc.)**  

---

# 🎯 6. Common System Design Interview Questions  

### ❓ **Why are LSM Trees better for write-heavy workloads?**  
> LSM Trees use **sequential writes** and **batch updates**, avoiding expensive disk seeks.  

### ❓ **What is the role of compaction in an LSM Tree?**  
> Compaction **merges smaller SSTables into larger ones**, removing old values and optimizing reads.  

### ❓ **Why are Bloom Filters used in LSM Trees?**  
> Bloom Filters **quickly determine if a key exists** in an SSTable, avoiding unnecessary disk lookups.  

---

## 🎯 Conclusion  

- **LSM Trees are optimized for write-heavy workloads** by **batching writes** and **using sequential disk I/O**.  
- **SSTables store data efficiently** but require periodic **compaction** to remove stale entries.  
- **LSM Trees trade slower reads for ultra-fast writes**, making them ideal for distributed databases.  
