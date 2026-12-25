# System Design · Key Technologies

[Hello Interview · System Design in a Hurry](https://www.hellointerview.com/learn/system-design/in-a-hurry/key-technologies)

**Interview habit** — Start with a requirement. Pick a component, explain how it handles the request, then name one trade-off. Learn one reliable option in each category first.

The examples below use a hypothetical version of a store like PahariKnits. Add each component only when the store needs it.

## Quick revision

| What does the store need? | Component | One option |
| --- | --- | --- |
| Save an order and update inventory together | Core database | PostgreSQL |
| Store full-resolution product photos | Blob storage | Amazon S3 |
| Find products despite typos | Search index | Elasticsearch |
| Route requests and apply API policies | API gateway | Kong |
| Spread traffic across healthy servers | Load balancer | NGINX |
| Resize uploaded images in the background | Job queue | Amazon SQS |
| Let multiple teams replay order events | Event stream | Apache Kafka |
| Coordinate workers competing for one resource | Distributed lock | Redis |
| Reuse popular product data across servers | Distributed cache | Redis |
| Serve photos closer to shoppers | Content delivery network | CloudFront |

## 1. Core database

**Relational databases** such as PostgreSQL and MySQL store rows in tables. Three features matter in a checkout design.

- **Join** orders with order items to show a purchase history.
- **Index** on `(user_id, created_at)` to find a shopper’s recent orders. Each extra index costs space and adds work to writes.
- **Transaction** to create the order and deduct stock together. If either operation fails, roll back both.

**ACID** means atomicity (all or nothing), consistency (constraints hold), isolation (rules for concurrent work) and durability (committed changes survive a crash).

**NoSQL** covers multiple models, including key-value, document, wide-column and graph. For example, in DynamoDB, a partition key of `userId` and a sort key of `timestamp#orderId` support listing one user's orders by time. Looking up all orders by delivery status may require another index.

- **Sharding** splits records across machines. A poor partition key can send most traffic to one shard.
- **Replication** keeps copies for resilience. With eventual consistency, a read may briefly return an old value. A strongly consistent read reflects completed writes.

**How to choose** — Name the queries and the rules that must hold during simultaneous updates. Both SQL and NoSQL systems can scale.

## 2. Blob storage

Keep the image bytes in object storage. Store a stable object key, product ID and upload status in PostgreSQL.

1. The API checks permission, creates a pending record and returns a short-lived **presigned URL**.
2. The browser uploads directly to storage, saving bandwidth on the API server.
3. A completion event triggers verification and a status update. The store can now display the photo.

For a large video, **multipart upload** lets the client send parts in parallel and retry just the failed parts. The database should keep the object key because the temporary upload URL expires.

## 3. Search-optimized database

An **inverted index** maps each term to the documents containing it. Suppose product 1 is *Blue wool cap* and product 2 is *Blue cotton scarf*.

| Term | Product IDs |
| --- | --- |
| blue | 1, 2 |
| wool | 1 |
| scarf | 2 |

For a search requiring both `blue` and `wool`, intersect the first two lists. Only product 1 matches.

**Tokenization** splits text into terms. **Stemming** can map “knit” and “knitting” to a common stem. **Fuzzy matching** can find “scarf” when someone types “scraf”.

Start with PostgreSQL full-text search and a [GIN index](https://www.postgresql.org/docs/current/textsearch-indexes.html) for basic word search. Elasticsearch adds specialized ranking and fuzzy queries, but a separate index needs syncing. Recheck current price and stock at checkout.

## 4–5. API gateway and load balancer

| | API gateway | Load balancer |
| --- | --- | --- |
| Main question | Which service should handle this request, and is it allowed? | Which healthy instance should handle it? |
| Example | Check the token, enforce rate limits, route `POST /orders` to the order service | Choose one of three running order servers |
| Other details | Request logging and shared policies | Health checks, round robin, least connections |

One product can perform both roles. **Layer 4** routes connections using transport details such as IP and port. **Layer 7** understands HTTP details such as host, path and headers. For a chat app like Nexus, either can work. With L7, verify [WebSocket support](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html) and idle timeouts.

## 6. Queue

A **producer** submits a job. A **worker** picks it up, performs the work and acknowledges completion. For a thumbnail job, pass the image key and desired size so the worker can fetch the file.

- **Bursts** — If 600 jobs arrive at once and workers finish 100 per second, the batch takes about 6 seconds. If 150 keep arriving every second, the backlog grows by 50 per second.
- **Backpressure** — Slow incoming work or add worker capacity when the backlog keeps growing. Watch the age of the oldest waiting job.
- **Retries** — Retry temporary failures with increasing delays. Move repeatedly failing jobs to a dead-letter queue for inspection.
- **Idempotency** — A worker might save the thumbnail and crash before acknowledging. Retrying with the same output key should leave one thumbnail. Delivery and ordering guarantees vary by queue.

Use a queue when the user can continue before the work finishes. Waiting for a queued job inside checkout adds unpredictable delay.

## 7. Streams and event sourcing

A **stream** retains an ordered history within each partition. Consumers track their position with an **offset** and can replay retained events.

| Work queue | Event stream |
| --- | --- |
| “Resize this photo.” | “Order 42 was placed.” |
| Workers compete to complete a job. | Analytics and fulfillment can each read the same event in separate consumer groups. |
| Successful acknowledgment normally removes the job. | Reading an event leaves it available until the retention policy removes it. |

Partition by `orderId` to keep one order’s events together. Kafka preserves order within a partition. Replication protects against node failures. A stream processor such as Flink can use a **time window** to count orders every five minutes.

**Event sourcing** makes the durable event history the source of truth. Replaying `StockAdded(10)`, `ItemSold(3)` and `ItemReturned(1)` gives 8 items. Publishing events for analytics alone doesn't make a system event-sourced.

## 8. Distributed lock

A lock coordinates processes that need exclusive access to a shared resource. For example, three servers might all try to start the same nightly report.

- Acquire a key for that report and date atomically, with a unique owner token and an expiry.
- Release it only if the token still matches. Expiry helps after crashes, but a paused worker can resume after another worker takes over.
- Lock only the necessary resource. If several locks are needed, always acquire them in the same order to reduce deadlocks.

**Checkout example** — For the last sweater, PostgreSQL can enforce the stock rule directly. Run this inside the order transaction.

```sql
UPDATE products
SET stock = stock - 1
WHERE id = $1 AND stock > 0
RETURNING stock;
```

If zero rows return, stop checkout and roll back. A successful update that returns `stock = 0` means this buyer got the last unit. Commit the order and stock change together. Keep payment network calls outside the transaction and plan how to release reserved stock if payment fails.

## 9. Distributed cache

With **cache-aside**, the API looks up `product:42` in Redis. A hit returns the cached product. On a miss, fetch it from PostgreSQL, cache it with a time to live (TTL), then return it.

- **Invalidation** removes an outdated entry after a change. **Expiration** limits its lifetime. **Eviction** frees space under memory pressure.
- **LRU** removes the least recently used item. **LFU** removes the least frequently used. **FIFO** removes the oldest insertion.
- Choose a data structure. A Redis hash can hold product fields. A sorted set can rank products by sales.

| Write strategy | What happens | Trade-off |
| --- | --- | --- |
| Write-through | Update the store and cache before confirming | More work per write |
| Write-around | Write to the store and invalidate stale copies | Next read may miss |
| Write-back | Update the cache and persist later | Pending writes can be lost |

## 10. Content delivery network (CDN)

A CDN caches responses at geographically distributed **edge servers**. A shopper requesting a photo may get it from a nearby edge. On a miss, the edge fetches it from the **origin**, such as S3, and can cache it for future requests.

**Redis vs CDN** — The API reads product data from Redis to avoid repeated database queries. A browser can get a public photo from the CDN without contacting the API. Use versioned filenames such as `cap-v2.webp` when replacing a photo. Keep private order details out of shared public caches.

## Interview practice

**“A product goes viral. How would you handle the spike?”**

> I’d serve the product photos through a CDN and cache the popular product details in Redis. I’d keep the inventory check in PostgreSQL so two buyers can’t both get the last item. Once the order commits, a worker can send the confirmation email. I’d monitor cache hits, checkout latency and the age of queued jobs to see where the system is falling behind.

**Check yourself** — Why can a photo stay cached for hours while inventory needs a fresh check? When would an email queue be enough, and what new requirement would justify a replayable stream?

---

Further reading · [PostgreSQL concurrency](https://www.postgresql.org/docs/current/transaction-iso.html) · [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) · [SQS delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html) · [Event sourcing](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing) · [Redis locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) · [Cache-aside](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
