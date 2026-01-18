
# **Hash Indexes – Deep Dive for System Design Interviews**

Hash indexes are a fundamental indexing technique used to enable fast lookups, especially in databases and caching systems. Understanding them deeply is crucial for system design interviews, particularly when discussing database indexing, caching strategies, or distributed key-value stores.

---

## **1. What is a Hash Index?**
A **hash index** is a data structure that uses a **hash function** to compute the location of a key in a hash table. This allows **constant-time average complexity (O(1))** for lookups, making it much faster than tree-based indexes (e.g., B-Trees) for point queries.

### 💡 **Real-World Example:**  
- Imagine designing a **URL shortener** like Bit.ly. Given a short URL (e.g., `bit.ly/xyz123`), we need to quickly retrieve the original URL. A hash index can store `{shortURL → longURL}` mappings efficiently.

---

## **2. How Hash Indexes Work**

### **Step 1: Hash Function**
A **hash function** converts a key into a numeric hash value. For example:
```plaintext
hash("apple") →  1245
hash("banana") → 8763
```
These numeric values act as **array indices** for fast retrieval.

### **Step 2: Collision Handling**
Since multiple keys may produce the same hash value, we need a **collision resolution strategy**:
1. **Chaining:** Store values in a linked list at each index.
2. **Linear Probing:** If a slot is occupied, check the next available one.
3. **Double Hashing:** Apply another hash function to find a new index.

### 💡 **Example in a Key-Value Store (e.g., Redis)**  
- Redis uses **hash tables** internally to index data.
- If we store `userId → userProfile`, a hash index allows **constant-time lookups**.

---

## **3. Hash Index vs. B-Tree Index**

| Feature        | Hash Index (O(1))  | B-Tree Index (O(log N)) |
|---------------|------------------|----------------|
| **Lookup Time** | Fast (O(1))     | Slower (O(log N)) |
| **Range Queries** | ❌ Not Efficient  | ✅ Efficient |
| **Memory Usage** | Higher         | Lower |
| **Use Case** | Key-value lookups | Ordered data queries |

### 🔹 **When to Use a Hash Index?**
- When lookups are **point queries** (e.g., `SELECT * FROM users WHERE id = ?`).
- When **range queries are not needed** (e.g., `WHERE age BETWEEN 20 AND 30` is inefficient).
- In high-performance caching solutions (e.g., **Memcached, Redis**).

### 🔹 **When Not to Use a Hash Index?**
- When **range scans** are frequent.
- When dealing with **ordered retrieval** (e.g., paginated queries).

---

## **4. Distributed Hash Indexing in Large-Scale Systems**

In large-scale systems, **single-server hash tables don't scale**, so we use **distributed hashing** with **consistent hashing**.

### 💡 **Example: Designing a Distributed Cache (e.g., Facebook's Memcached setup)**
- Assume a system has **10 cache servers**, and we use `hash(key) % 10` to distribute keys.
- If a server is added/removed, **most keys get remapped**, causing cache misses.
- **Solution: Consistent Hashing** ensures minimal remapping, improving efficiency.

---

## **5. Observability & Trade-offs in System Design**

When using hash indexes in real-world applications, consider:

1. **Memory Overhead** – Hash tables consume more memory than B-Trees.
2. **Collisions Impact Performance** – High collision rates can degrade lookup speed.
3. **Limited Operations** – No range queries, sorting, or ordering support.
4. **Rehashing Cost** – When resizing, rehashing is **expensive and slows down queries**.

### ✅ **Optimizations:**
- Use **better hash functions** to reduce collisions (e.g., MurmurHash).
- Tune **load factor** to avoid excessive memory usage.
- Implement **hybrid indexes** (e.g., use a hash index for hot data, B-Tree for range queries).

---

## **6. Common System Design Interview Scenarios**

Here are some interview questions where **hash indexes** play a key role:

1. **How would you design a URL shortener?**
   - Use a **hash index** (`shortURL → longURL`) for O(1) lookups.

2. **How would you design a caching layer for a database?**
   - Use a **hash index** (e.g., Redis hash tables) for quick lookups.
   - Handle cache eviction with **LRU (Least Recently Used)** policy.

3. **How would you scale a distributed key-value store?**
   - Use **consistent hashing** for **load balancing** across multiple servers.

---

## **Final Takeaway**

- **Hash indexes are great for exact lookups but poor for range queries.**
- **They are widely used in NoSQL databases, caches, and key-value stores.**
- **Collision handling and memory efficiency must be carefully managed.**
- **In distributed systems, consistent hashing solves scalability issues.**


---

## **Personal Notes**

- Basic structure is a log. Essentially an append only file. Consider it to be in form of key value pair.
- Write time O(1) but read is O(n) in log.
- To speed things up we use indexes for these logs.
- Indexes are read fast but write heavy, so db's don't create them automatically. You create them according to your app use cases.


- Hash index is also key value pair. Key is unique identifier for the record. But value contains the memory offset where record is stored in the log.
- Since log is append only, we can update the memory offset everytime the value is updated.
- This hash index can stay in the memory. Log is persistent storage.
- Log is appending so we have to prevent disk from running out of storage. For this we use compaction and segmentation.
	- First we can break log into segments as it reaches a certain size and then do new writes in new segment.
	- Then do compaction - keep the most updated value for all keys and delete the older ones. Once this process is done, we can delete the original segments and use new compacted ones.
	- Remember original segments are never modified. Whatever we do is written to a new file.
	- Once we have the segments, we can also do segment merging to reduce even more duplicates.
	- Now each segment can have its own hash index. To find a key, the most recent segment is checked first. This process doesn't take much time because we have removed all duplicates and size is not as huge anymore.

- Hash index is in memory. So it will be lost in case of a crash. We can't expect to read each segment again to make a hash index whenever a system is restarted. To prevent this,  a snapshot of hash index of each segment is kept in disk.

- Con #1 - Hash index is in memory. If there are too large amount of keys, it gets difficult.
- Con #2 - Range queries can not be performed for obvious reasons.


	To address these issues,  we have LSM Trees.
