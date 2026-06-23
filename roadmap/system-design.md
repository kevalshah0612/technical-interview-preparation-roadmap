# System Design

This file covers both design-style coding problems and lightweight system design fundamentals for software engineering interviews.

## Design-Style Coding Problems

| Design Goal | Data Structure | Examples |
|---|---|---|
| O(1) access and update | Hash map | Design HashMap, RandomizedSet |
| Recent item eviction | Hash map plus doubly linked list | LRU Cache |
| Prefix search | Trie | Implement Trie, Add and Search Word |
| Time-based lookup | Hash map plus sorted list and binary search | Time Based Key-Value Store |
| Stream statistics | Heaps | Find Median from Data Stream |
| Rate limiting | Queue, buckets, or token bucket | Logger Rate Limiter, Hit Counter |

## Must-Know Implementations

- Min Stack
- LRU Cache
- Implement Trie
- Add and Search Word
- Design Hit Counter
- Insert Delete GetRandom O(1)
- Time Based Key-Value Store
- Design Browser History
- Find Median from Data Stream

## Lightweight System Design Checklist

Before proposing a design, clarify:

- Functional requirements
- Non-functional requirements
- Expected users and request volume
- Read/write ratio
- API shape
- Data model
- Storage choice
- Caching strategy
- Consistency requirements
- Reliability and availability
- Bottlenecks
- Trade-offs

## Common Mini Designs

### URL Shortener

Discuss:

- Short code generation: counter, random ID, or hash
- Collision handling
- Redirect lookup
- Expiration and analytics
- Read-heavy caching

### Rate Limiter

Discuss:

- Fixed window
- Sliding window log
- Sliding window counter
- Token bucket
- Distributed coordination

### Autocomplete

Discuss:

- Trie for prefix lookup
- Frequency ranking
- Top K caching at each node
- Updates and freshness
- Memory trade-offs

### In-Memory Cache

Discuss:

- Eviction policy: LRU, LFU, TTL
- O(1) operations
- Lazy vs eager expiration
- Capacity management

## Interview Notes

- Start with requirements, not implementation.
- Say which operations must be fast.
- For design coding problems, name the data structures first.
- For system design, state trade-offs instead of searching for one perfect answer.

## Mastery Checklist

- [ ] Can implement LRU Cache.
- [ ] Can implement Trie.
- [ ] Can design a time-based key-value store.
- [ ] Can discuss cache eviction policies.
- [ ] Can explain fixed window vs sliding window vs token bucket rate limiting.

