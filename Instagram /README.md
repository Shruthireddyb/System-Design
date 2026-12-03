# Instagram / Photo Sharing System 

> Design a scalable photo-sharing system like Instagram that allows users to upload photos/videos, follow users, like, comment, and view a personalized feed.

---

## 1. Requirements

### Functional Requirements

**User & Auth**
- User registration / login (Email, Phone, OAuth)
- User profile - bio, profile pic, followers / following count
- Follow / Unfollow users
- Block / Report user

**Post / Media**
- Upload Photo / Video / Reel / Story (up to 60s)
- Add caption, hashtags, location, tag people
- Apply filters / crop / edit before upload
- Delete / Archive post

**Feed & Discovery**
- Home Feed - posts from followed users, sorted by recency + relevance
- Explore Page - trending / recommended posts
- Search - users, hashtags, locations
- Stories - 24hr expiry, viewers list

**Engagement**
- Like / Unlike post, comment, reply to comment
- Save post to Collection
- Share post via DM / link
- Notifications - like, comment, follow, tag, mention

**Messaging (Basic)**
- 1-1 DM, send post / photo in chat

**Admin / Moderation**
- Report content, remove violating content
- Ban user

### Non-Functional Requirements

| Requirement | Target |
| :--- | :--- |
| **Scalability** | 500M DAU, 1B+ photos, 100M uploads/day |
| **Availability** | 99.99% - Feed should never go down |
| **Latency** | Feed load < 200ms, Upload < 2s |
| **Consistency** | Eventual consistency for feed / likes. Strong consistency for follow / auth |
| **Durability** | Media should never be lost - 3x replication |
| **Storage** | PBs of data - Object Storage (S3) + CDN |
| **Security** | Private accounts, JWT auth, rate limiting, content moderation |
