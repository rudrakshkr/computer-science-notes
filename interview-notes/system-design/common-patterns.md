# Common Patterns in System Design

**Source:** [Hello Interview – Common Patterns](https://www.hellointerview.com/learn/system-design/in-a-hurry/patterns)

---

## Introduction

System design patterns are reusable solutions to commonly occurring problems in distributed systems.

Just like DSA patterns help identify approaches to coding problems, system design patterns help identify architectural solutions.

Multiple patterns can be combined to design a single system.

---

## 1. Pushing Real-Time Updates

### Problem

How do we notify users immediately when something changes on the server?

### Examples

- WhatsApp messages
- Live notifications
- Stock price updates
- Live cricket scores
- Collaborative document editing

### Solutions

| Technique | Working | Best For |
|---|---|---|
| Short Polling | Client repeatedly requests updates at fixed intervals | Infrequent updates |
| Long Polling | Server holds the request until an update or timeout occurs | Near real-time notifications |
| Server-Sent Events (SSE) | Server continuously pushes updates over an HTTP connection | Live scores, dashboards |
| WebSockets | Persistent bidirectional communication | Chat, multiplayer games |

### Server-Side Approaches

- **Pub/Sub:** Publishers send events to channels, and subscribers receive those events.
- **Stateful Servers:** Servers maintain active connections and related application state.
- **Consistent Hashing:** Can route related users or resources to the same server.

### Example — Nexus Messaging App

1. User A sends a message through WebSocket.
2. The server stores the message in PostgreSQL.
3. The server publishes an event through Redis Pub/Sub.
4. The server connected to User B receives the event.
5. User B receives the message instantly.

### Challenges

- Maintaining millions of concurrent connections.
- Handling disconnected users.
- Delivering updates across multiple servers.
- Recovering missed messages after reconnection.

> Start with polling when it satisfies the requirements. Move to SSE or WebSockets when lower latency or frequent communication is required.

---

## 2. Managing Long-Running Tasks

### Problem

Some operations take too long to complete within a normal HTTP request.

Keeping the client waiting can cause timeouts and consume server resources.

### Examples

- Video encoding
- AI image generation
- PDF generation
- Bulk email processing
- Large file processing

### Solution — Asynchronous Processing

Separate request acceptance from task execution using a message queue and background workers.

### Working

1. Client submits a request.
2. Server validates the request.
3. Server creates a job and adds it to a queue.
4. Server returns a job ID with HTTP `202 Accepted`.
5. A background worker processes the job.
6. Worker updates the job status in the database.
7. Client receives the result through polling, SSE or WebSockets.

### Job States

- PENDING
- PROCESSING
- COMPLETED
- FAILED

### Important Concepts

- **Worker Pool:** Multiple workers processing jobs concurrently.
- **Retries:** Reattempt temporarily failed jobs.
- **Dead Letter Queue (DLQ):** Stores repeatedly failed jobs for investigation.
- **Idempotency:** Retrying a job should not produce duplicate side effects.
- **Backpressure:** Control incoming jobs when workers cannot keep up.

### Advantages

- Faster initial API response.
- Independent scaling of workers.
- Better handling of traffic spikes.
- Isolation of expensive operations.

### Disadvantages

- Additional infrastructure.
- More complicated error handling.
- Users may need to wait for the final result.

### Technologies

Redis + BullMQ, RabbitMQ, Amazon SQS, Kafka.

> Keep short and simple operations synchronous unless there is a clear reason to introduce background processing.

---

## 3. Dealing with Contention

### Problem

Contention occurs when multiple requests compete to access or modify the same resource simultaneously.

This can lead to race conditions and inconsistent data.

### Example

A product has only one item remaining.

1. User A reads stock = 1.
2. User B reads stock = 1.
3. User A successfully places an order.
4. User B also successfully places an order.
5. Two orders are created for one available item.

This is a **race condition**.

### Solutions

#### A. Atomic Operations

Perform the check and modification in a single database operation.

```sql
UPDATE products
SET stock = stock - 1
WHERE id = 101 AND stock > 0
RETURNING stock;
```

If no rows are returned, the product is unavailable.

#### B. Database Transactions

Group multiple operations together so that either all succeed or all fail.

Example:

- Deduct inventory.
- Create order.
- Create order items.

If any operation fails, roll back the transaction.

Transactions still require appropriate isolation or concurrency controls.

#### C. Pessimistic Locking

Lock the resource before modifying it.

```sql
SELECT *
FROM products
WHERE id = 101
FOR UPDATE;
```

Run inside a transaction. Conflicting writers must wait until the lock is released.

- Useful when conflicts are frequent.
- Can cause blocking and deadlocks.

#### D. Optimistic Locking

Assume conflicts are uncommon and verify that the data hasn't changed before updating it.

```sql
UPDATE products
SET stock = stock - 1,
    version = version + 1
WHERE id = 101
AND version = 5
AND stock > 0;
```

If the update fails, fetch the latest data and retry if appropriate.

- Useful when conflicts are rare.
- Avoids holding locks while application logic runs.
- May require multiple retries.

#### E. Distributed Locks

Coordinate access to shared resources across multiple servers.

Technologies:

- Redis
- ZooKeeper

Use expiry and ownership checks to handle failures safely.

#### F. Queue-Based Serialization

Process conflicting requests sequentially by routing them to the same ordered queue or partition with a single active processor.

#### G. Two-Phase Commit (2PC)

Coordinates transactions across multiple participating databases or services.

1. **Prepare:** Participants confirm whether they can commit.
2. **Commit:** The coordinator instructs participants to commit or abort.

Provides atomic coordination but introduces additional latency and potential blocking.

### Optimistic vs Pessimistic Locking

| Optimistic Locking | Pessimistic Locking |
|---|---|
| Detect conflicts during updates | Prevent conflicting updates using locks |
| Suitable for low contention | Suitable for high contention |
| Requires retries | May require waiting |
| Uses version checks | Uses database locks |

> Start with database-level solutions before introducing distributed coordination.

---

## 4. Scaling Reads

### Problem

The system receives more read requests than the database can efficiently handle.

### Examples

- Instagram feed
- Product listings
- YouTube video metadata
- News websites
- User profiles

Read-heavy applications may have read-to-write ratios of 10:1, 100:1 or higher.

### Solutions

#### A. Database Indexing

Create indexes on frequently queried columns to reduce unnecessary scanning.

```sql
CREATE INDEX idx_orders_user_id
ON orders(user_id);
```

**Trade-off:** Faster reads but additional storage and write overhead.

#### B. Denormalization

Store redundant or precomputed data to reduce expensive joins and calculations.

Example:

Store `likesCount` directly on a post instead of counting every like whenever the post is requested.

**Trade-off:** Additional effort to keep duplicated data consistent.

#### C. Read Replicas

Maintain copies of the primary database and distribute read requests across them.

- Primary database handles writes.
- Read replicas handle eligible reads.

**Trade-off:** Replication lag can cause stale reads.

#### D. Distributed Caching

Store frequently accessed data in memory using Redis or Memcached.

### Cache-Aside Pattern

1. Application checks the cache.
2. If data exists, return it (cache hit).
3. Otherwise, fetch it from the database (cache miss).
4. Store the result in the cache with a TTL.
5. Return the result.

#### E. CDN

Cache content geographically closer to users.

Useful for images, videos, JavaScript files and cacheable API responses.

### Challenges

- **Cache Invalidation:** Removing outdated cached data.
- **Replication Lag:** Replicas temporarily serving older data.
- **Hot Keys:** A single cache key receiving excessive traffic.
- **Cache Stampede:** Multiple requests hitting the database simultaneously after a popular cache entry expires.

### General Approach

1. Optimize database queries.
2. Add appropriate indexes.
3. Consider denormalization.
4. Introduce read replicas.
5. Add caching where beneficial.
6. Use CDNs for suitable content.

> Read replicas distribute database queries, while caching can eliminate repeated database queries entirely.

---

## 5. Scaling Writes

### Problem

Incoming write requests exceed the processing capacity of a database or storage system.

### Examples

- Millions of Instagram likes
- Chat messages
- IoT sensor data
- Application logs
- Advertisement clicks

### Solutions

#### A. Horizontal Partitioning (Sharding)

Distribute rows across multiple database servers using a shard key.

Example:

```javascript
const shardId = userId % 3;
```

| User ID | Shard |
|---|---|
| 1 | Shard 1 |
| 2 | Shard 2 |
| 3 | Shard 0 |
| 4 | Shard 1 |

Each shard handles a portion of the total write workload.

**Challenges:**

- Cross-shard queries.
- Data redistribution when adding servers.
- Uneven workload distribution.
- Distributed transactions.

#### B. Vertical Partitioning

Separate different columns or functional groups of data into different tables or storage systems.

Example:

- User authentication data.
- User profile information.
- User activity history.

Each can be optimized or scaled independently.

#### C. Batching

Combine multiple writes into a single operation.

```sql
INSERT INTO logs (message)
VALUES ('event1'),
       ('event2'),
       ('event3');
```

Reduces network and per-operation overhead.

**Trade-off:** Individual writes may experience additional waiting time.

#### D. Write Queues

Temporarily buffer writes during traffic spikes and process them asynchronously.

Example:

- Incoming requests = 10,000 per second.
- Processing capacity = 7,000 per second.
- Queue grows by 3,000 requests every second.

A queue handles temporary spikes. Sustained overload requires more capacity or reduced incoming traffic.

#### E. Load Shedding

Reject, delay or discard lower-priority requests when the system becomes overloaded.

Example:

During a flash sale, prioritize order processing over analytics events.

### Choosing a Good Shard Key

A good shard key should:

- Distribute traffic evenly.
- Have many distinct values (high cardinality).
- Keep frequently accessed related data together.
- Avoid creating hotspots.

| Shard Key | Potential Issue |
|---|---|
| Timestamp with range sharding | Recent writes overload one shard |
| Country | Uneven user distribution |
| User ID with hashing | Generally distributes users well |
| Post ID | Viral posts may create hotspots |

> Read replicas primarily improve read capacity. Sharding can distribute both reads and writes.

---

## 6. Handling Large Blobs

### Problem

Uploading large files through application servers consumes bandwidth, memory and server resources.

**BLOB:** Binary Large Object.

### Examples

- YouTube videos
- Instagram images
- Google Drive documents
- Dropbox files

### Solution

Use object storage for file contents and a traditional database for metadata.

| Data | Storage |
|---|---|
| Actual video/image | Amazon S3 |
| File name | PostgreSQL |
| File size | PostgreSQL |
| Owner ID | PostgreSQL |
| Object key | PostgreSQL |
| Upload status | PostgreSQL |

### Presigned URL

A temporary URL that grants permission to perform a specific operation on a storage object.

It allows clients to interact directly with storage without exposing permanent credentials.

### Upload Flow

1. Client requests an upload URL from the backend.
2. Backend authenticates the user.
3. Backend creates a pending metadata record.
4. Backend generates a presigned URL.
5. Client uploads the file directly to S3.
6. Storage sends an upload completion event.
7. Backend verifies the upload and updates its status.

### Download Flow

1. Client requests access to a file.
2. Backend verifies permissions if required.
3. Backend provides an appropriate download URL.
4. Client downloads the file through a CDN or directly from storage.

### Multipart Upload

Divide a large file into smaller chunks and upload them independently.

Advantages:

- Parallel uploads.
- Resumable transfers.
- Retry only failed chunks.
- Easier progress tracking.

### Challenges

- Synchronizing database metadata with object storage.
- Handling incomplete uploads.
- Cleaning up orphaned files.
- Managing permissions and URL expiry.
- Maintaining file lifecycle policies.

### Technologies

Amazon S3, Google Cloud Storage, Azure Blob Storage, CloudFront, Cloudflare.

> Let application servers manage permissions and metadata while object storage handles file transfers.

---

## 7. Multi-Step Processes

### Problem

A business operation involves multiple dependent steps, possibly across different services.

If one step fails, the system must recover without leaving inconsistent state.

### Example — E-Commerce Checkout

1. Reserve inventory.
2. Process payment.
3. Confirm order.
4. Schedule shipment.
5. Send confirmation email.

What happens if payment succeeds but order confirmation fails permanently?

The system may need to refund the payment and release reserved inventory.

### Solutions

#### A. Orchestration

A central coordinator controls the execution of each step.

It decides:

- Which step runs next.
- When to retry.
- How to handle failures.
- When to perform compensation.

**Advantage:** Easier to understand and monitor.

**Disadvantage:** The coordinator requires reliable state management.

#### B. Choreography

Services communicate through events without a central coordinator.

Example:

1. Order Service publishes `OrderCreated`.
2. Inventory Service publishes `InventoryReserved`.
3. Payment Service publishes `PaymentSuccessful`.
4. Shipping Service begins shipment processing.

**Advantage:** Loose coupling between services.

**Disadvantage:** Difficult to trace and debug complex workflows.

#### C. Saga Pattern

Break a distributed business transaction into smaller local transactions.

If a step fails, execute compensating actions when necessary.

| Completed Action | Compensating Action |
|---|---|
| Reserve inventory | Release inventory |
| Charge payment | Issue refund |
| Create order | Cancel order |
| Schedule shipment | Cancel shipment if possible |

A compensation is a new business operation that reverses an earlier effect.

#### D. Event Sourcing

Store application state changes as a sequence of events.

Example:

```text
StockAdded(100)
ItemSold(20)
ItemReturned(5)
```

Current stock = 100 - 20 + 5 = 85.

Replaying events allows the system to reconstruct previous or current state.

#### E. Workflow Engines

Tools that manage durable workflow execution, retries, timers and failure recovery.

Examples:

- Temporal
- AWS Step Functions

### Important Concepts

- **Idempotency:** Retrying an operation produces the same intended effect.
- **Durable Execution:** Workflow progress survives server crashes.
- **Compensation:** Reversing the effects of completed steps.
- **State Management:** Persisting the progress of a workflow.
- **Retry Policy:** Defining when and how failed operations are retried.

### Important Note

Workflow engines can retry failed activities. External operations such as payments still require idempotency to prevent duplicate charges.

> Long-running tasks focus on executing expensive work asynchronously. Multi-step processes focus on coordinating dependent operations reliably.

---

## 8. Proximity-Based Services

### Problem

Efficiently find entities located near a particular geographical location.

### Examples

- Uber finding nearby drivers.
- Zomato finding nearby restaurants.
- Google Maps finding nearby petrol pumps.
- HillSense AI finding nearby hazards.

### Naive Approach

1. Fetch all available entities.
2. Calculate the distance between each entity and the user.
3. Filter entities within the required radius.
4. Sort results by distance if required.

Time Complexity: O(N) for scanning and filtering.

This can work well for small datasets but becomes expensive at scale.

### Solution — Geospatial Indexing

Organize geographical data spatially so that irrelevant locations can be excluded quickly.

### Common Techniques

#### A. Geohashing

Convert latitude and longitude into a string representing a geographical region.

- Longer geohashes represent smaller areas.
- Nearby locations often share prefixes.
- Adjacent regions must also be checked near boundaries.

#### B. Quadtrees

Recursively divide a two-dimensional area into four smaller regions.

Dense regions can be subdivided further to improve search efficiency.

#### C. R-Trees

Group spatial objects using bounding rectangles to eliminate irrelevant regions during searches.

### Example — PostgreSQL with PostGIS

Find drivers within a 5 km radius.

```sql
SELECT *
FROM drivers
WHERE ST_DWithin(
    location,
    ST_SetSRID(
        ST_MakePoint(77.2090, 28.6139),
        4326
    )::geography,
    5000
);
```

Assumes `location` is a geography column with a suitable spatial index.

### Technologies

- PostgreSQL + PostGIS
- Redis GEO
- Elasticsearch Geo Queries

### Challenges

- Frequently changing locations.
- Uneven geographical distribution.
- Maintaining accurate location data.
- Handling geographical boundaries.
- Balancing update frequency and search performance.

> For small datasets, a simple scan may be sufficient. Introduce geospatial indexing when query performance requires it.

---

# Combining Multiple Patterns

A real-world system usually requires several patterns working together.

## Example 1 — YouTube

| Requirement | Pattern |
|---|---|
| Upload large videos | Handling Large Blobs |
| Video transcoding | Long-Running Tasks |
| Show processing progress | Real-Time Updates |
| Handle millions of views | Scaling Reads |
| Record likes and views | Scaling Writes |
| Coordinate publishing | Multi-Step Processes |

## Example 2 — PahariKnits

| Requirement | Pattern |
|---|---|
| Product image uploads | Handling Large Blobs |
| Product catalog | Scaling Reads |
| Prevent overselling | Dealing with Contention |
| Payment and order creation | Multi-Step Processes |
| Confirmation emails | Long-Running Tasks |
| Live order tracking | Real-Time Updates |

## Example 3 — Nexus Messaging App

| Requirement | Pattern |
|---|---|
| Instant messaging | Real-Time Updates |
| Store millions of messages | Scaling Writes |
| Retrieve chat history | Scaling Reads |
| Share media files | Handling Large Blobs |
| Generate image thumbnails | Long-Running Tasks |

---

# Quick Revision Cheat Sheet

| Problem Statement | Pattern | Common Solution |
|---|---|---|
| Users need instant updates | Real-Time Updates | WebSockets, SSE, Pub/Sub |
| Operation takes too long | Long-Running Tasks | Queue + Workers |
| Multiple users modify the same resource | Contention | Atomic Updates, Locks, Transactions |
| Too many read requests | Scaling Reads | Indexing, Redis, Read Replicas |
| Too many write requests | Scaling Writes | Sharding, Batching, Queues |
| Large file transfers | Handling Large Blobs | S3, Presigned URLs, CDN |
| Multiple dependent operations | Multi-Step Processes | Saga, Temporal, Event-Driven Architecture |
| Find nearby entities | Proximity-Based Services | Geohash, PostGIS, Redis GEO |

---

# Important Interview Takeaways

1. Identify the underlying problem before choosing a technology.
2. Start with the simplest architecture that satisfies the requirements.
3. Introduce complexity only when justified by a specific requirement.
4. Explain the trade-offs of every major design decision.
5. Consider failure scenarios and recovery mechanisms.
6. Understand the consistency requirements of different operations.
7. Identify potential bottlenecks before proposing scaling solutions.
8. Combine multiple patterns whenever necessary.

## How to Approach a System Design Problem

For every major requirement, ask:

- Does it require real-time communication?
- Can it be processed asynchronously?
- Can multiple users modify the same resource?
- Is the system read-heavy or write-heavy?
- Does it involve large files?
- Does it involve multiple dependent operations?
- Does it require geographical queries?
- What happens if a component fails?

Recognizing these patterns makes it easier to derive an architecture instead of memorizing individual system designs.