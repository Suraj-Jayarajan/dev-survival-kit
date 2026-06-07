# 1. Walk me through your experience in Python backend development and FastAPI

> Sample Answer

I have around 8 years of backend development experience, with the last few years primarily focused on Python-based microservices.

I've worked on:

- REST APIs using FastAPI
- Event-driven systems using Kafka
- PostgreSQL and Redis
- AWS deployments
- Containerized workloads using Docker and Kubernetes
- CI/CD pipelines using GitHub Actions and Jenkins

With FastAPI, I've built:

- Order management services
- Payment integrations
- Recommendation APIs
- AI-powered services using LLMs

A typical FastAPI service I build includes:

- Routers
- Service layer
- Repository layer
- Dependency Injection
- Async database access
- Structured logging
- Metrics and tracing
- Kafka producers/consumers

One reason we adopted FastAPI was its async support and excellent request validation using type hints.

---

# 2. API is slow during peak hours, CPU is low, memory is stable, DB is healthy. What would you investigate?

This usually indicates the bottleneck is waiting on I/O rather than CPU.

My investigation order:

### Check request latency breakdown

Using:

- Grafana
- Prometheus
- OpenTelemetry
- Jaeger

Look for:

- External API calls
- Redis calls
- Kafka publish latency
- DNS delays

---

### Check thread starvation

Example:

```python
@app.get("/orders")
async def get_orders():
    response = requests.get(...)
```

This blocks the event loop.

CPU stays low.

Requests pile up.

Latency increases.

---

### Check connection pool exhaustion

Example:

```python
SQLAlchemy Pool Size = 20
Traffic = 500 requests
```

Requests wait for available DB connections.

---

### Check Kubernetes limits

Possible:

- Pod CPU limit
- Worker count
- Nginx queue

---

### Check downstream services

Very common.

My API appears slow but:

```text
User
 ↓
Order API
 ↓
Inventory API
 ↓
Pricing API
```

Inventory becomes slow.

Everything slows.

---

# 3. Explain Async vs Sync blocking issues

### Sync

Each request waits.

```python
def get_data():
    response = requests.get(...)
```

Thread blocked until response returns.

---

### Async

While waiting, event loop serves other requests.

```python
async def get_data():
    response = await client.get(...)
```

Thread not blocked.

---

### Common mistake

```python
async def endpoint():
    requests.get(...)
```

Function is async.

Call inside is sync.

Still blocks.

This is called:

> Blocking the event loop

One of the most common FastAPI production issues.

---

# 4. Large bloated function with many conditions

Suppose:

```python
if user_type == "premium":
   ...
elif user_type == "basic":
   ...

if region == "US":
   ...
elif region == "EU":
   ...

if discount:
   ...
```

Huge 500-line method.

I would apply:

### Strategy Pattern

```python
PricingStrategy
 ├─ PremiumPricing
 ├─ BasicPricing
```

---

### Rule Engine Pattern

Each rule isolated.

```python
PremiumRule
RegionRule
DiscountRule
```

---

### Service Layer Separation

Bad:

```python
calculate_price()
```

Good:

```python
UserService
PricingService
DiscountService
TaxService
```

Goal:

- Testability
- Maintainability
- Open for extension

---

# 5. How would you design a service that remains reliable when downstream becomes slow?

I use multiple resilience mechanisms.

### Timeout

Never wait forever.

```python
await client.get(url, timeout=2)
```

---

### Retry

Transient failures.

```python
Retry 3 times
Exponential Backoff
```

---

### Circuit Breaker

Stop hammering failed dependency.

---

### Bulkhead

Isolate resources.

Inventory failure shouldn't affect payments.

---

### Queue-Based Processing

Instead of:

```text
Order API
 ↓
Call Inventory
```

Use:

```text
Order API
 ↓
Kafka
 ↓
Inventory Consumer
```

Decoupled.

---

# 6. What is Circuit Breaker Pattern?

Think of an electrical circuit breaker.

When failures exceed threshold:

```text
Closed
 ↓
Failures
 ↓
Open
```

Requests fail immediately.

No call sent.

Prevents cascading failures.

---

States:

### Closed

Normal operation.

### Open

Reject requests.

### Half Open

Allow small number of test requests.

If healthy:

```text
Half Open → Closed
```

Else:

```text
Half Open → Open
```

---

# 7. Have you used Circuit Breaker?

Yes.

In a payment platform.

Flow:

```text
Order Service
 ↓
Fraud Detection API
```

Fraud provider became slow.

Without breaker:

- Thread pool exhausted
- Queue buildup
- Cascading failure

We implemented:

- Timeout
- Retry
- Circuit Breaker using PyBreaker

Result:

System remained healthy even when fraud provider was down.

---

# 8. Other patterns you've used?

### Repository Pattern

```python
OrderRepository
```

Database abstraction.

---

### Factory Pattern

```python
PaymentProviderFactory
```

Select Stripe/PayPal.

---

### Strategy Pattern

Pricing logic.

---

### Observer Pattern

Kafka event subscribers.

---

### CQRS

Separate:

```text
Read Model
Write Model
```

---

### Saga Pattern

Distributed transaction management.

---

### Outbox Pattern

Reliable event publishing.

Very common in microservices.

---

# 9. What is FastAPI?

FastAPI is a modern Python web framework for building APIs using:

- Type hints
- Async programming
- Automatic validation
- OpenAPI generation

Built on:

- Starlette
- ASGI
- Pydantic

---

# 10. Why is FastAPI faster?

Not because Python is faster.

Because:

### ASGI

Supports asynchronous execution.

### Event Loop

Many I/O operations concurrently.

### Uvicorn

High-performance ASGI server.

### Reduced Serialization Overhead

Uses efficient validation and parsing.

---

# 11. Main FastAPI Features

Besides Pydantic:

### Dependency Injection

```python
Depends()
```

---

### OpenAPI Documentation

```text
/swagger
/redoc
```

Auto-generated.

---

### Async Support

```python
async def
```

---

### Background Tasks

```python
BackgroundTasks
```

---

### Security

JWT/OAuth2 support.

---

### Middleware

Logging, tracing, auth.

---

# 12. Order Processing Microservice Structure

```text
order-service/

app/
│
├── api/
│   └── order_routes.py
│
├── service/
│   └── order_service.py
│
├── repository/
│   └── order_repository.py
│
├── models/
│   └── order.py
│
├── schemas/
│   └── order_request.py
│
├── clients/
│   ├── inventory_client.py
│   └── payment_client.py
│
├── events/
│   └── kafka_publisher.py
│
├── middleware/
│
├── config/
│
└── main.py
```

Flow:

```text
API
 ↓
Validation
 ↓
Service Layer
 ↓
Repository
 ↓
Database
 ↓
Publish Event
```

---

# 13. What are downstream services?

Any service your service depends on.

Example:

```text
Order Service
 ├─ Payment Service
 ├─ Inventory Service
 ├─ User Service
```

Those are downstream services.

If they become slow, your service is affected.

---

# 14. FastAPI Example

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class OrderRequest(BaseModel):
    item_id: int
    quantity: int

@app.post("/orders")
async def create_order(req: OrderRequest):
    return {
        "status": "created",
        "item": req.item_id
    }
```

---

# 15. Sync vs Async in FastAPI

### Sync

```python
def get_orders():
```

Executed in thread pool.

Good for:

- CPU-bound work
- Legacy libraries

---

### Async

```python
async def get_orders():
```

Executed by event loop.

Best for:

- HTTP calls
- DB calls
- Redis
- Kafka

---

# 16. Difference between def and async def

### def

```python
def get_data():
```

Runs synchronously.

---

### async def

```python
async def get_data():
```

Creates a coroutine.

Can use:

```python
await
```

inside.

---

# 17. When do you use async def?

Use async when:

- HTTP calls
- Database calls
- Redis
- S3
- Kafka

Avoid async for:

- Heavy image processing
- Large CPU-intensive calculations

For CPU-heavy tasks:

- Celery
- Background workers
- Separate service

---

# 18. What does await do?

```python
result = await client.get(...)
```

Meaning:

> Pause this coroutine and let the event loop execute other work until the result arrives.

Without await:

```python
result = client.get(...)
```

returns coroutine object.

Not executed.

---

# 19. Difference between async and await

### async

Declares coroutine.

```python
async def foo():
```

---

### await

Waits for coroutine result.

```python
await foo()
```

Think:

```text
async = define
await = execute/wait
```

---

# 20. Can we use await without async?

No.

Invalid:

```python
def foo():
    await call()
```

Raises SyntaxError.

Must be:

```python
async def foo():
    await call()
```

---

# 21. What is a Multi-Agent System?

A system where multiple AI agents collaborate.

Example:

```text
User Query
     ↓
Planner Agent
     ↓
 ┌───────────────┐
 │ Research Agent│
 │ SQL Agent     │
 │ Coding Agent  │
 └───────────────┘
     ↓
Aggregator Agent
     ↓
Response
```

Each agent has:

- Different tools
- Different prompts
- Different responsibilities

Used in:

- Customer support
- Research assistants
- Enterprise AI systems

---

# 22. How does Vector Search work?

Traditional search:

```text
Keyword matching
```

Vector search:

```text
Semantic matching
```

Text converted into embeddings.

Example:

```text
"car"
"vehicle"
```

Different words.

Similar vectors.

Stored as:

```text
[0.21, 0.54, 0.88 ...]
```

Search:

```text
Query
 ↓
Embedding
 ↓
Nearest vectors
 ↓
Results
```

Common databases:

- PostgreSQL + pgvector
- Pinecone
- Weaviate
- Milvus
- OpenSearch

---

# 23. How is similarity calculated?

Most common:

### Cosine Similarity

\cos(\theta)=\frac{A\cdot B}{|A||B|}

Measures angle between vectors.

Closer to 1 = more similar.

---

Other methods:

### Dot Product

A\cdot B=\sum_i A_iB_i

---

### Euclidean Distance

d(A,B)=\sqrt{\sum_i (A_i-B_i)^2}

Lower distance = more similar.

In production, most modern embedding systems use cosine similarity or inner product.

---

# 24. Have you used MCP (Model Context Protocol) servers?

A strong senior answer:

> Yes. I've experimented with MCP servers to standardize how LLM applications interact with external tools and data sources. Instead of writing custom integrations for every database, API, or knowledge source, MCP provides a common protocol that allows models to discover available tools, resources, and prompts dynamically.

Examples I've used:

- Filesystem MCP Server
- GitHub MCP Server
- PostgreSQL MCP Server
- Slack MCP Server
- Custom internal MCP Server exposing business APIs

Benefits:

- Tool interoperability
- Standardized context sharing
- Easier agent development
- Reduced custom integration code

In enterprise environments, I see MCP becoming similar to what REST became for service communication—a standard interface layer between LLMs and enterprise systems.

---

### What distinguishes a senior engineer answer from a mid-level one?

A senior engineer consistently talks about:

- Production failures
- Trade-offs
- Scalability
- Observability
- Resilience patterns
- Distributed systems concerns
- Real incidents they handled

Instead of just defining concepts, they explain **why they matter in production and how they've used them to solve business problems**. That's what interviewers at large companies are listening for.
