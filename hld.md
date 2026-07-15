# News Feed System - High-Level Design

## 1. Problem Statement

Build a news feed system where users can create content, follow other users, and view a personalized feed with low latency at very large scale.

## 2. Goals

- Support millions of users and billions of posts
- Keep feed reads fast, ideally under 500 ms
- Allow durable post creation and engagement actions
- Support future expansion for new content types and ranking logic

## 3. Functional Requirements

- Register and authenticate users
- Follow and unfollow users
- Create, edit, and delete posts
- Upload images and videos
- View a personalized feed in reverse chronological order
- Like, comment, and share posts
- Search users and posts
- Surface trending and recommended content

## 4. Non-Functional Requirements

- High availability with no single point of failure
- Eventual consistency for feeds
- Strong consistency for critical writes
- Durable storage with no data loss
- Easy extensibility for future features

## 5. High-Level Architecture

```mermaid
flowchart LR
  U[Mobile/Web Client] --> APIGW[API Gateway]
  APIGW --> AUTH[Auth Service]
  APIGW --> USER[User Service]
  APIGW --> POST[Post Service]
  APIGW --> FEED[Feed Service]
  APIGW --> ENG[Engagement Service]
  APIGW --> SEARCH[Search Service]

  POST --> MQ[Event Bus / Queue]
  ENG --> MQ
  USER --> MQ

  MQ --> FANOUT[Fanout Workers]
  FANOUT --> FEEDSTORE[(Feed Store)]
  FANOUT --> CACHE[(Redis Cache)]

  POST --> POSTDB[(Post DB)]
  USER --> USERDB[(User DB)]
  ENG --> ENGDB[(Engagement DB)]
  SEARCH --> INDEX[(Search Index)]

  POST --> MEDIA[(Object Storage + CDN)]
```

## 6. Component Responsibilities

### API Gateway

- Routes traffic to internal services
- Handles authentication, rate limiting, and request validation

### Auth Service

- Issues and validates tokens
- Manages session lifecycle and credential security

### User Service

- Stores profile data
- Manages follow and unfollow relationships
- Exposes activity history

### Post Service

- Creates, edits, and deletes posts
- Stores post metadata and references to media
- Publishes post events for downstream processing

### Feed Service

- Serves personalized timelines
- Merges precomputed feed items with recent follow updates
- Applies ranking or filtering rules when needed

### Engagement Service

- Handles likes, comments, and shares
- Maintains counters and engagement records

### Search Service

- Indexes users, posts, and hashtags or topics
- Supports keyword and discovery queries

### Fanout Workers

- Consume events and update feed materializations
- Apply special handling for high-fanout authors

## 7. Core Data Flow

### Posting a new item

1. Client sends a post request to the API Gateway.
2. Post Service validates and stores the post.
3. Post Service emits an event to the queue.
4. Fanout Workers update follower feeds or fanout pointers.
5. Feed Service serves the result from cache or feed storage.

### Loading a feed

1. Client requests the feed.
2. Feed Service reads precomputed feed entries from cache or feed storage.
3. For users with many high-volume followees, Feed Service merges in recent items on read.
4. The final ordered list is returned to the client.

## 8. Feed Generation Strategy

Use a hybrid model:

- Fanout-on-write for normal users so reads stay fast
- Fanout-on-read for celebrity or high-fanout accounts to avoid write explosion

### Why hybrid

- Pure fanout-on-write creates too much write amplification for users with millions of followers
- Pure fanout-on-read makes every feed request expensive
- Hybrid keeps common cases fast while protecting the system from celebrity spikes

### Celebrity handling

- Mark authors above a follower threshold as high-fanout
- Store their posts in a separate recent-posts view
- Merge those items into the feed during read time

## 9. Caching Strategy

- Cache hot feeds, user profiles, and post metadata in Redis
- Cache with TTL plus event-driven invalidation for changed objects
- Use LRU eviction for hot keys under memory pressure

## 10. Data Storage

- Use SQL for user accounts and follow relationships where transactional integrity matters
- Use NoSQL for posts, feeds, and engagement counters where horizontal scale matters
- Store media in object storage behind a CDN

## 11. Database Schema

### Users

- `user_id`
- `username`
- `email`
- `password_hash`
- `display_name`
- `bio`
- `created_at`

### Posts

- `post_id`
- `author_id`
- `content_text`
- `media_urls`
- `created_at`
- `updated_at`
- `status`

### Follows

- `follower_id`
- `followee_id`
- `created_at`

### Feed Items

- `user_id`
- `post_id`
- `author_id`
- `created_at`
- `ranking_score`

### Engagements

- `post_id`
- `like_count`
- `comment_count`
- `share_count`

## 12. API Surface

### Auth and users

- `POST /v1/users/register`
- `POST /v1/auth/login`
- `GET /v1/users/{user_id}`
- `POST /v1/users/{user_id}/follow`
- `DELETE /v1/users/{user_id}/follow`

### Posts

- `POST /v1/posts`
- `GET /v1/posts/{post_id}`
- `PATCH /v1/posts/{post_id}`
- `DELETE /v1/posts/{post_id}`

### Feed

- `GET /v1/feed?cursor=...&limit=...`

### Engagement

- `POST /v1/posts/{post_id}/like`
- `DELETE /v1/posts/{post_id}/like`
- `POST /v1/posts/{post_id}/comments`
- `POST /v1/posts/{post_id}/share`

### Search

- `GET /v1/search/users?q=...`
- `GET /v1/search/posts?q=...`
- `GET /v1/trending`

## 13. Sharding and Replication

- Shard users and posts by stable hashed IDs
- Keep follow graphs partitioned by user ID for local access patterns
- Replicate across availability zones for resilience
- Use leader-follower replication for write durability and read scaling

## 14. Scalability Notes

- Decouple writes with asynchronous queues
- Precompute and cache common feed views
- Use CDN for media delivery
- Apply backpressure and rate limits during spikes

## 15. Reliability Notes

- Use multi-AZ deployment
- Persist writes before acknowledging success
- Rebuild derived data from event logs if downstream stores lag or fail

## 16. Trade-Off Summary

- Fanout-on-write gives faster reads but higher write cost
- Fanout-on-read gives simpler writes but slower reads
- Hybrid gives the best balance for a social feed at large scale

## 17. Assumptions

- The primary timeline is reverse chronological, with ranking added later if needed
- Comments can be loaded lazily after the post list
- Media processing happens asynchronously
