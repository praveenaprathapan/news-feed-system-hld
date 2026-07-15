# Technical Design Document

## 1. Design Justification

This design favors fast feed reads and safe, durable writes. The feed is a read-heavy workload, so the system precomputes most timelines while keeping a fallback path for high-fanout authors.

## 2. Scalability Strategy

### Read-heavy traffic

- Serve feeds from Redis and feed storage
- Use denormalized feed entries to avoid expensive joins
- Keep hot metadata close to the application tier

### Write-heavy traffic

- Accept writes quickly in the primary service
- Publish post and engagement events asynchronously
- Let background workers update derived views

### Viral spikes

- Rate limit abusive callers and abusive fanout patterns
- Queue derived work instead of doing it inline
- Cache hot content aggressively
- Shift celebrity authors to read-time merging

## 3. Caching and CDN Strategy

- Cache feed pages with short TTLs
- Cache user profiles and post metadata with medium TTLs
- Use write-through or event-driven invalidation for post edits and deletes
- Put images and videos behind object storage and a CDN

### Invalidation rules

- Post edits invalidate post metadata and affected feed entries
- Deletes mark content tombstoned and remove it from future feed results
- Engagement updates refresh counters through short-lived cache keys or async reconciliation

## 4. Message Queue Usage

- Use a durable queue or log for post-created, post-updated, follow-changed, and engagement events
- Feed workers consume events independently
- Search indexing and analytics can reuse the same event stream

This keeps the write path responsive and makes derived views rebuildable.

## 5. Database Choices

### SQL

- Users
- Authentication state
- Follow relationships

### NoSQL

- Posts
- Feed materializations
- Engagement counters

### Object storage

- Media blobs
- Thumbnails and transcoded variants

## 6. Schema Details

### Users table

- Primary key: `user_id`
- Unique indexes on `email` and `username`

### Posts collection

- Partition key: `post_id`
- Secondary indexes on `author_id` and `created_at`

### Follow graph

- Partition by `follower_id`
- Index by `followee_id` for reverse lookups and recommendation jobs

### Feed entries

- Partition by `user_id`
- Sort by `created_at` descending
- Store a cursor-friendly unique tiebreaker

## 7. Ranking and Ordering

The default ordering is reverse chronological. A ranking layer can later adjust item scores using signals such as:

- relationship strength
- engagement rate
- content freshness
- user interests

Ranking should run as a separate step so the storage model does not depend on a specific algorithm.

## 8. Consistency Model

- Strong consistency for login, follow/unfollow, and post authoring
- Eventual consistency for feed materialization and search indexing
- Idempotent event handlers for retry safety

## 9. Reliability and Durability

- Multi-AZ deployments for all stateful services
- Replicated storage for primary data
- Durable event log for replay after failures
- Regular backups and tested restore procedures

### Failure handling

- If feed workers fail, queue lag increases but user writes still succeed
- If cache fails, the system falls back to feed storage
- If search lags, search results may be stale but core feed access remains available

## 10. Security Considerations

- Hash passwords with a modern adaptive algorithm
- Use signed tokens with short expiration
- Enforce authorization checks on edit, delete, and follow endpoints
- Validate uploaded media types and sizes
- Rate limit login and write endpoints

## 11. Observability

- Metrics: request latency, queue lag, cache hit rate, feed generation time
- Logs: request traces, event processing failures, moderation actions
- Tracing: end-to-end request correlation across gateway and services

## 12. Backups and Recovery

- Snapshot primary data stores regularly
- Archive the event log for replay
- Rebuild feeds and search indexes from events when needed
- Test restore drills so recovery is not theoretical

## 13. API Payload Examples

### Create post

```json
{
  "content_text": "Hello world",
  "media_urls": ["https://cdn.example.com/media/abc.jpg"],
  "visibility": "public"
}
```

### Feed response

```json
{
  "next_cursor": "eyJ0cyI6MTcwMDAwMDAwMH0=",
  "items": [
    {
      "post_id": "p_101",
      "author_id": "u_7",
      "created_at": "2026-07-16T10:30:00Z",
      "like_count": 12,
      "comment_count": 4,
      "share_count": 1
    }
  ]
}
```

## 14. Open Trade-Offs

- Precomputing feeds improves latency but increases storage and write amplification
- Read-time merging reduces fanout cost but adds per-request complexity
- Redis speeds up hot paths but requires careful invalidation

## 15. Recommended Production Defaults

- Feed TTL: 30 to 120 seconds
- Cursor pagination over offset pagination
- Async media processing
- Queue-backed fanout workers
- Multi-region read scaling after regional stability is proven
