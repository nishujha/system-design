# system-design
FAANG
#12
Search Autocomplete
Medium-Hard
Design a search autocomplete system (typeahead) like Google Search suggestions. For every keystroke, return the top 5 suggestions within 100ms. The system processes 10M search queries per day.

Complete previous level to unlock
Architect Pro: Sandbox Mode bypasses all locks
Act 3: Data-Intensive Systems
Scale to billions

0/5

#13
YouTube / Video Platform
Hard
Design a video upload and streaming platform handling 1B daily views and 500 hours of video uploaded per minute. Support adaptive bitrate streaming (HLS/DASH) and global delivery.

Unlock with Pro

#14
Google Drive / File Storage
Hard
Design a cloud file storage system like Google Drive supporting 1B users. Files should sync across devices, support sharing with access controls, and handle files up to 5GB.

Unlock with Pro

#15
Web Search Engine
Hard
Design a full-scale web search engine like Google. Crawl the web, build an inverted index, and return ranked results for any query within 200ms.

Unlock with Pro

#16
Instagram (Photo Sharing)
Hard
Design a photo sharing and social network platform like Instagram for 1B users. Users post photos/videos, follow others, explore trending content, and interact via likes/comments.

Unlock with Pro

#17
Hotel Reservation System
Medium-Hard
Design a hotel booking system like Booking.com, handling 5000 reservations per second at peak, with strong consistency to prevent double-booking and supporting real-time inventory updates.

Unlock with Pro
Act 4: Expert Systems
Design like a principal engineer

0/5

#18
Ride-Sharing (Uber)
Expert
Design Uber's core ride-sharing infrastructure: real-time driver location tracking, rider-driver matching, ETA calculation, surge pricing, and trip management for 100M trips per day.

Unlock with Pro

#19
Monitoring System (Datadog)
Expert
Design a metrics and monitoring system like Datadog that ingests 100M data points per second from thousands of hosts, stores them efficiently, and serves real-time dashboards and alerts.

Unlock with Pro

#20
Ad Click Aggregation (Meta)
Expert
Design a real-time ad click event aggregation system like Meta's click tracking. Aggregate 1M click events per second, compute per-ad metrics within 1-minute windows, and support queries like 'top-N ads by clicks in last M minutes.'

Unlock with Pro

#21
Payment System (Stripe)
Expert
Design a payment processing system like Stripe handling 1000 transactions per second with ACID guarantees, idempotency, fault tolerance, PCI compliance, and integration with multiple payment networks.

Unlock with Pro

#22
Distributed Message Queue (Kafka)
Expert
Design your own distributed message queue like Apache Kafka from scratch. Support 1M messages/second write throughput, persistent storage with log replay, consumer groups, and at-least-once/exactly-once delivery guarantees.

Unlock with Pro
Act 5: Distributed Patterns
Caching, queues & coordination

0/8

#23
Twitter Trending Topics
Hard
Design a real-time trending topics system that analyzes millions of tweets per minute, identifies spikes in hashtag usage, and surfaces the top-10 trending topics per region within a 5-minute window.

Unlock with Pro

#24
Collaborative Document Editor (Google Docs)
Hard
Design a real-time collaborative document editor like Google Docs where multiple users edit the same document simultaneously. Changes must be conflict-free, appear within 100ms, and persist reliably.

Unlock with Pro

#25
E-Commerce Product Catalog
Medium
Design a product catalog service for an e-commerce platform with 100M products. Support fast search, filtering by attributes, and browse-by-category — all under 100ms. Handle Black Friday traffic (50x normal).

Unlock with Pro

#26
Distributed Cache (Memcached)
Medium
Design a distributed caching system like Memcached/Redis Cluster. Partition data across nodes using consistent hashing, handle node failures gracefully, and support 10M ops/sec with sub-millisecond latency.

Unlock with Pro

#27
Food Delivery (DoorDash)
Hard
Design a food delivery platform handling order placement, restaurant dispatch, real-time driver tracking, and ETA updates. Manage the three-sided marketplace: customers, restaurants, and drivers across 50K concurrent orders.

Unlock with Pro

#28
Stock Exchange Order Book
Expert
Design a stock exchange matching engine that processes buy/sell orders in strict price-time priority. The system must handle 1M orders/second with deterministic sub-millisecond matching latency and zero data loss.

Unlock with Pro

#29
Spotify Music Streaming
Hard
Design a music streaming service serving 500M users. Support on-demand playback with adaptive bitrate, personalized playlists, offline downloads, and a social activity feed showing what friends are listening to.

Unlock with Pro

#30
Distributed Locking Service
Medium-Hard
Design a distributed lock manager that provides mutual exclusion across microservices. Support lock acquisition with timeout, TTL-based auto-release, fencing tokens to prevent stale-lock issues, and leader election.

Unlock with Pro
Act 6: Industry Scale
Real-world production systems

0/10

#31
Slack / Team Messaging
Hard
Design Slack's messaging infrastructure: channels, threads, DMs, file sharing, and real-time presence indicators. Support 10M concurrent users with message search across all history.

Unlock with Pro

#32
Netflix Recommendation Engine
Hard
Design the recommendation engine that powers Netflix's 'Because You Watched' rows. Process viewing history of 200M users, compute personalized recommendations using collaborative filtering and content-based signals, and update within hours of new activity.

Unlock with Pro

#33
Object Storage (S3 Clone)
Expert
Design an object storage system like Amazon S3 from scratch. Support PUT/GET of objects up to 5TB with 11 nines of durability, versioning, cross-region replication, and multi-part uploads.

Unlock with Pro

#34
Ticketmaster / Event Ticketing
Hard
Design a ticket booking system for concerts and events. Handle 100K users competing for 50K seats when Taylor Swift tickets go on sale. Prevent overselling, ensure fairness with a virtual queue, and process payments reliably.

Unlock with Pro

#35
GitHub / Code Repository
Hard
Design a code hosting and collaboration platform like GitHub. Support git push/pull over HTTPS and SSH, pull request workflows, code review, CI/CD webhook triggers, and serving repositories to millions of developers.

Unlock with Pro

#36
IoT Sensor Data Platform
Medium-Hard
Design a platform ingesting telemetry from 10M IoT devices (temperature, humidity, GPS). Each device sends a reading every 30 seconds. Store the data, detect anomalies in real-time, and serve time-range dashboards.

Unlock with Pro

#37
Social Graph (Facebook Friends)
Medium-Hard
Design the social graph service powering Facebook's friend connections. Store 2B users with average 338 friends each. Support friend-of-friend queries, mutual friend computation, and People You May Know suggestions.

Unlock with Pro

#38
Configuration Service (Feature Flags)
Easy-Medium
Design a feature flag and configuration management service. Support instant flag evaluation for 1B daily requests, gradual rollouts (1%→10%→50%→100%), A/B experiment bucketing, and kill switches for instant feature disablement.

Unlock with Pro

#39
Google Maps / Navigation
Expert
Design a navigation system like Google Maps. Serve map tiles for rendering, compute shortest routes using graph algorithms, provide real-time traffic overlays, and handle turn-by-turn navigation with ETA updates.

Unlock with Pro

#40
Email Service (Gmail)
Hard
Design an email service handling 500M users. Support SMTP send/receive, full-text email search, spam filtering, attachment storage, and push notifications for new mail.

Unlock with Pro
Act 7: Legendary Challenges
Architect the impossible

0/10

#41
Proximity Service (Yelp Nearby)
Medium
Design a proximity / nearby service like Yelp or Google Places that returns businesses within a given radius. Support 'restaurants near me' queries with filtering by category, rating, and distance for 200M places.

Unlock with Architect

#42
CDN Design (CloudFront)
Expert
Design a content delivery network from scratch. Place edge PoPs (Points of Presence) worldwide, route users to the nearest PoP via anycast DNS, cache content with tiered architecture (L1 edge → L2 regional → origin), and support cache purging.

Unlock with Architect

#43
Leaderboard Service (Gaming)
Easy-Medium
Design a real-time leaderboard for an online game with 50M players. Show global top-100, per-friend rankings, and a player's percentile. Update scores in real-time as games complete.

Unlock with Architect

#44
Distributed Task Queue (Celery)
Medium
Design a distributed task queue system like Celery that processes millions of background jobs. Support task priorities, retries with exponential backoff, task routing by type, rate limiting, and result storage.

Unlock with Architect

#45
Zoom / Video Conferencing
Expert
Design a video conferencing system like Zoom supporting 1000-person calls. Handle real-time video/audio with adaptive bitrate, screen sharing, recording, and the transition from peer-to-peer (small calls) to SFU architecture (large calls).

Unlock with Architect

#46
API Rate Limiter at Scale
Medium
Design a distributed rate limiter for a public API platform serving 10K tenants. Support per-tenant, per-endpoint, and global rate limits. Handle 1M requests/second with consistent enforcement across multiple data centers.

Unlock with Architect

#47
Auction System (eBay)
Hard
Design a real-time auction platform supporting 100K concurrent auctions. Handle bid placement with strict ordering, last-second bid extensions (anti-sniping), automatic outbid notifications, and winner determination.

Unlock with Architect

#48
Log Aggregation (ELK Stack)
Medium-Hard
Design a centralized log aggregation system for a microservices platform with 1000 services. Collect, transform, index, and make searchable 1TB of logs per day with retention policies and real-time alerting on error patterns.

Unlock with Architect

#49
Blockchain Explorer (Etherscan)
Expert
Design a blockchain explorer like Etherscan that indexes every block, transaction, and smart contract on Ethereum. Support address balance lookups, transaction history, token transfers, and real-time pending transaction pool visibility.

Unlock with Architect

#50
Context-Aware RAG Chatbot
Hard
Design a basic Retrieval-Augmented Generation (RAG) pipeline for an enterprise chatbot. The bot must inject context from internal documents into LLM prompts without exposing the LLM directly to users.

Unlock with Architect
Act 8: Advanced GenAI Pipelines
Harness the power of AI models

0/10

#51
High-Scale Vector Search
Hard
Design an indexing and retrieval system for 100 million product embeddings. Needs to handle high throughput queries while indexing new products in the background.

Unlock with Architect

#52
Safe Enterprise LLM Router
Hard
Design an AI gateway that routes simple queries to cheap models and complex queries to expensive models, while wrapping everything in strict safety guardrails.

Unlock with Architect

#53
Dual-Engine Personalization
Hard
Design an advanced recommendation system. It must combine real-time user features with semantic product vectors, and apply a final precision reranking stage.

Unlock with Architect

#54
The Autonomous AI Agent
Hard
Design an autonomous agent loop that can execute actions, store memories, and query external APIs. This requires orchestrating multiple AI and traditional systems securely.

Unlock with Architect

#55
Multi-Agent Swarm Coordinator
Expert
Design a dynamic multi-agent routing mesh capable of distributing complex reasoning tasks across autonomous sub-agent execution nodes.

Unlock with Architect

#56
Federated LLM Fine-Tuning Mesh
Expert
Coordinate decentralized fine-tuning procedures securely across edge infrastructure without centralizing sensitive end-user telemetry.

Unlock with Architect

#57
Media AI Generation Service
Expert
Establish high-performance text-to-video mapping models supporting concurrent frame optimizations gracefully.

Unlock with Architect

#58
Semantic Data Graph Parser
Expert
Formulate relational cross-domain queries over advanced vector network maps effectively.

Unlock with Architect

#59
Real-Time Dynamic Prompt Optimizer
Expert
Automate payload compression limits dynamically to safeguard model throughput parameters.

Unlock with Architect

#60
Multi-Modal Content Delivery
Master
Design a deployment scheme for rich binary data payloads across global node layouts.

Unlock with Architect
Act 9: Global Scale Operations
Planet-scale deployments

0/10

#61
Self-Healing Logic Sandbox
Master
Provide a robust integration structure enforcing rigorous logic evaluation rules.

Unlock with Architect

#62
Global Vector Index Sharding
Master
Scale cluster topologies efficiently over complex multi-region mappings.

Unlock with Architect

#63
Geospatial Ride-Sharing Dispatch
Master
Maintain dynamic availability streams supporting real-time vehicle routing.

Unlock with Architect

#64
Adaptive Video Stream Engine
Master
Structure segmented file optimization protocols to improve continuous viewing benchmarks.

Unlock with Architect

#65
Distributed CRDT Canvas Sync
Grandmaster
Merge state modifications securely without central processing bottlenecks.

Unlock with Architect

#66
Sub-Millisecond Order Book
Grandmaster
Deliver ultra-low latency settlement triggers optimized for enterprise volumes.

Unlock with Architect

#67
Cross-Border Ledger Settlement
Grandmaster
Coordinate verified multi-party consensus models effectively.

Unlock with Architect

#68
High-Throughput Fanout Gateway
Grandmaster
Support large-scale dissemination streams avoiding central queue limits.

Unlock with Architect

#69
Redundant Object Storage Grid
Grandmaster
Build resilient underlying file structures preserving target durability bounds.

Unlock with Architect
