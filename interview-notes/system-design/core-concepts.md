# System Design · Core Concepts

**Imagine a store selling handmade scarves.** A thousand people can view the same scarf. Only one person should be able to buy the last one. That difference guides almost every design decision below.

[Hello Interview · Core Concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts) · Each section links to its detailed lesson.

## 1. [Networking essentials](https://www.hellointerview.com/learn/system-design/core-concepts/networking-essentials)

**How does a product page reach the browser?**

```mermaid
flowchart TD
    B["Browser"] -->|Product details| L["Load balancer"]
    B -->|Product photo| C["CDN"]
    L --> A["API server A"]
    L --> D["API server B"]
    A --> P[("PostgreSQL")]
    D --> P
```

A **load balancer** sends incoming traffic to available servers. A **content delivery network (CDN)** can serve a cached photo from a location close to the shopper. Less distance usually means less waiting.

| What needs to happen? | Good starting point | Why? |
|---|---|---|
| Fetch a product | HTTP request and response | The client asks once and gets an answer. |
| Show delivery updates | Server-Sent Events (SSE) | The server sends events over an open HTTP response. |
| Run a live support chat | WebSocket | Either side can send messages over the same connection. |
| Call an internal inventory service | gRPC | Services can share a typed contract and exchange compact binary messages. |

**Layer 4 vs Layer 7.** A Layer 4 balancer routes connections using details like IP addresses and ports. A Layer 7 balancer understands application data and can route `/orders` and `/products` to different services.

**Failure to plan for.** If a live connection drops, the client may miss an update. On reconnect, fetch the latest order status or resume from the last event received.

## 2. [API design](https://www.hellointerview.com/learn/system-design/core-concepts/api-design)

**What actions does the client need?** For a REST API, name the resource in the URL and use the HTTP method to describe the action.

| Request | Purpose |
|---|---|
| `GET /products/42` | Read the scarf’s details |
| `POST /orders` | Create an order |
| `GET /orders/901` | Check an order’s status |
| `GET /me/orders?limit=10&after=abc` | Fetch the next ten orders for the signed-in user |

### Pagination

Suppose the newest orders are `[105, 104, 103, 102]`. Page one returns `[105, 104]`. Then order 106 arrives.

- **Offset** skips a number of rows. Skipping two now returns `[104, 103]`, so 104 appears twice.
- **Cursor** remembers where the previous page ended. With IDs sorted newest first, asking for IDs below 104 returns `[103, 102]`.

Use a stable order. If two orders can share a timestamp, use the ID to break ties.

**Other checks.** Authentication identifies the caller. Authorization checks whether they can access order 901. Rate limiting caps how frequently a caller can make requests.

## 3. [Data modeling](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling)

**What must we remember about a purchase?** Start with the questions the application asks, such as “Which orders belong to this customer?” and “What did each item cost at checkout?”

| Table | Example row |
|---|---|
| Customers | Customer 7, Asha |
| Products | Product 42, scarf, current price ₹900 |
| Orders | Order 901, customer 7 |
| Order items | Order 901, product 42, quantity 1, price paid ₹800 |

- **Normalization** stores a fact in one place. Orders reference customer 7, so changing Asha’s name requires one update.
- **Denormalization** duplicates a fact to speed up reads. Copying the customer’s current name into an order summary saves a lookup, but a name change can leave stale copies.
- **Historical data** has a different purpose. The ₹800 paid must stay ₹800 even after the catalogue price rises to ₹900.

A relational database such as PostgreSQL fits linked tables and transactions. A key-value or document database can suit predictable lookups such as fetching a cart by customer ID. Check how the database handles your other queries, too.

## 4. [Database indexing](https://www.hellointerview.com/learn/system-design/core-concepts/db-indexing)

**The order history page is slow.** An index gives the database a way to locate matching rows without examining every order.

```sql
SELECT id, created_at
FROM orders
WHERE customer_id = 7
ORDER BY created_at DESC, id DESC
LIMIT 10;

CREATE INDEX orders_by_customer_time
ON orders (customer_id, created_at DESC, id DESC);
```

This **composite index** groups a customer’s orders together and puts the newest first. The database can stop after finding ten matching rows. Check the query plan to see whether it uses the index.

| Index type | Useful for |
|---|---|
| B-tree | Exact matches, ranges and sorted results |
| Hash | Exact matches |
| Full-text | Searching words in product descriptions |
| Spatial | Finding pickup locations nearby |

**Cost.** Indexes occupy storage and need maintenance as rows change. A separate search service can also lag behind the main database while changes are copied across.

## 5. [Caching](https://www.hellointerview.com/learn/system-design/core-concepts/caching)

**Thousands of people keep opening product 42.** An index speeds up the database query. A cache can avoid repeating it altogether.

### Cache-aside walkthrough

| Event | What the API does |
|---|---|
| First read, cache miss | Fetch product 42 from PostgreSQL, put it in Redis and return it. |
| Next read, cache hit | Return the saved copy from Redis. |
| Seller edits the description | Save the edit in PostgreSQL, then remove the old cache entry. |
| Next read after the edit | Load the updated product and cache it again. |

**TTL** means time to live. A 60-second TTL makes the entry expire after a minute. **Invalidation** removes an outdated copy sooner.

- **Cache stampede.** If 500 requests miss the same key together, let one request reload it while others wait.
- **Cache outage.** If the cache fails entirely, limit how much traffic falls through to the database.

A short delay in a description update may be acceptable. Checkout should confirm stock with the system responsible for inventory.

## 6. [Sharding](https://www.hellointerview.com/learn/system-design/core-concepts/sharding)

**What if one database can no longer handle the workload?**

| Technique | What changes? | Helps with |
|---|---|---|
| Vertical scaling | Give the machine more resources | A server running out of CPU or memory |
| Replication | Keep extra copies of the same data | Read traffic and recovery |
| Sharding | Divide different rows among servers | Storage and write load |

Imagine splitting orders across three servers using `customer_id % 3`. Customers 7 and 10 both go to shard 1. One customer’s history stays together, but a report across all customers may need every shard.

**The shard key decides which queries stay local.** A very active customer can overload one shard even when the others are idle. This is a **hot shard**.

Other options include assigning ranges of IDs to servers or keeping a lookup table of assignments. First check whether tuning queries, indexing or adding read replicas addresses the actual bottleneck.

## 7. [Consistent hashing](https://www.hellointerview.com/learn/system-design/core-concepts/consistent-hashing)

**What happens when a fourth server joins?** With simple modulo routing, key 7 moves from server 1 to server 3 because `7 % 3 = 1` and `7 % 4 = 3`. Many other keys can move too.

Consistent hashing places servers and keys around a ring. Each key belongs to the next server clockwise. Imagine servers at positions 20, 60 and 90. Add one at 50.

| Key position | Before | After |
|---|---|---|
| 15 | 20 | 20 |
| 35 | 60 | **50** |
| 55 | 60 | 60 |
| 95 | 20 | 20 |

Position 95 wraps around to 20. Only keys in the interval after 20 through 50 change owners in this example.

**Remember the distinction.** Sharding divides the data. Consistent hashing is one way to keep that division stable as servers join or leave.

## 8. [CAP theorem](https://www.hellointerview.com/learn/system-design/core-concepts/cap-theorem)

**Two regions lose contact. Can both safely promise the last scarf to a buyer?**

- **Consistency (C)** means operations behave as though there is one up-to-date copy. A read after a completed write sees that write or a later one.
- **Availability (A)** means every request to a working node eventually gets a valid response.
- **Partition tolerance (P)** means the design accounts for communication breaking between groups of nodes.

During a network partition, a distributed system cannot guarantee both C and A for every operation.

| Operation | Possible decision during the split | Consequence |
|---|---|---|
| Reserve the last scarf | Only confirm where exclusive ownership of the stock can be established. | Some buyers may have to wait or retry. |
| Show product reviews | Serve each region’s local copy. | A newly posted review may temporarily be missing. |

**Eventual consistency** means copies converge once communication recovers and updates stop. **PACELC** adds a second question for healthy networks. How much extra latency will we accept to coordinate copies?

## 9. [Numbers to know](https://www.hellointerview.com/learn/system-design/core-concepts/numbers-to-know)

**Latency** measures how long one request takes. **Throughput** measures how many requests finish per second. A server can handle many requests concurrently, so these measure different things.

Useful units to remember

- 1 day = 86,400 seconds
- 1 second = 1,000 milliseconds
- 1 millisecond = 1,000 microseconds

### Worked estimate

Assume the store gets 8.64 million product requests per day. Peak traffic is five times the average. These are practice assumptions.

| Question | Calculation | Estimate |
|---|---|---|
| Average requests per second (RPS)? | 8,640,000 ÷ 86,400 | 100 RPS |
| Peak traffic? | 100 × 5 | 500 RPS |
| Database reads at a 90% cache hit rate? | 500 × 0.10 | 50 reads/s |
| Database reads if the cache fails? | 500 × 1 | 500 reads/s |
| Raw storage for 10,000 orders/day at 2 KB each? | 10,000 × 2 KB × 365 | 7.3 GB/year |

This assumes one database read per miss. The storage estimate uses decimal units and excludes indexes, replicas and backups.

**Design decision.** The database could suddenly face ten times its usual peak reads. Test that failure case before relying on the cache. For server sizing, divide peak RPS by measured sustainable RPS per server, round up and allow spare capacity.

---

## Quick revision

Try answering the left column before reading the right.

| Interview question | Short answer |
|---|---|
| Why use SSE for order tracking? | The server sends updates. The browser can use ordinary HTTP for separate actions. |
| Why did an order appear twice on the next page? | A new row shifted the offset. Resume from a stable cursor. |
| Why keep both the catalogue price and the price paid? | They describe different facts at different times. |
| Index or cache? | An index helps locate rows. A cache reuses a previous result. |
| What makes a good shard key? | It spreads load while keeping common queries on one shard. |
| What does consistent hashing improve? | Fewer keys change owners when servers change. |
| Why can reviews and checkout use different consistency guarantees? | Missing a recent review is tolerable. Selling one item twice breaks the inventory rule. |

**Interview habit.** State the problem, explain the change you would make, and name the cost it introduces.
