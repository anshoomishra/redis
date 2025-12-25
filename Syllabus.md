# Redis Syllabus

Course title: Practical Redis — Fundamentals to Production  
Duration: 8 weeks (can be adapted to 4 or 12 weeks)  
Format: Lectures + hands-on labs + mini-projects

## Course description
Hands-on course covering Redis data structures, commands, persistence, replication, clustering, performance tuning, security, and real-world patterns. Students will deploy, operate, and integrate Redis in applications.

## Prerequisites
- Basic knowledge of Linux/Windows command line
- Basic programming skills (Python, Node.js, or similar)
- Familiarity with concepts of key-value stores and caching is helpful but not required

## Learning outcomes
By the end of the course, students will be able to:
- Install and configure Redis locally and in simple production setups
- Use core Redis data types and commands effectively
- Design caching, pub/sub, and stream-based solutions
- Configure persistence, backup, replication, and basic clustering
- Monitor and tune Redis for performance and reliability
- Secure Redis instances and apply best operational practices

## Weekly breakdown

Week 1 — Introduction & Setup
- What is Redis; use-cases and architecture overview
- Installation on Windows/WSL/macOS/Linux, using Docker
- redis-cli basics, telnet, and interacting with the server
- Lab: Install Redis and run basic GET/SET commands

Week 2 — Core Data Types
- Strings, Lists, Sets, Hashes, Sorted Sets
- Common commands and patterns for each type
- Lab: Implement a simple leaderboard, session store, and task queue

Week 3 — Advanced Data Types & Modules
- HyperLogLog, Bitmaps, Geospatial indexes, Streams
- Overview of modules (RedisJSON, RediSearch, RedisGraph, RedisBloom)
- Lab: Use Streams to build a message queue and consumer group

Week 4 — Persistence & Durability
- RDB snapshots, AOF, appendfsync policy, rewriting AOF
- Backup/restore strategies
- Lab: Configure persistence, simulate restart and recover data

Week 5 — Replication & High Availability
- Master/slave replication, partial resync, persistence with replicas
- Sentinel for automated failover
- Lab: Configure replication and simulate failover with Sentinel

Week 6 — Clustering & Sharding
- Redis Cluster concepts, hash slots, resharding, multi-key operations
- Limitations and design considerations
- Lab: Deploy a small Redis Cluster and test key distribution

Week 7 — Security & Operational Best Practices
- Authentication, ACLs, network hardening, TLS, protected-mode
- Resource limits, eviction policies, memory optimization
- Monitoring and alerting (INFO, slowlog, Redis metrics)
- Lab: Harden a Redis instance, set ACLs and TLS (if available)

Week 8 — Performance, Scaling & Real-World Patterns
- Latency vs throughput, pipelining, batching, Lua scripting
- Caching patterns, write-through/write-back, cache invalidation
- Design patterns: session store, leaderboards, rate limiting, stream processing
- Final project presentations and course wrap-up

## Assignments & Evaluation
- Weekly labs (50%) — short hands-on exercises submitted as notes/scripts
- Midterm mini-project (20%) — small integration using Redis features
- Final project (30%) — design and implement a production-like Redis-backed component

## Tools & Resources
- Official docs: https://redis.io/documentation
- Redis CLI, redis-server, redis-benchmark
- Docker images: redis:latest
- Suggested reading:
  - Redis documentation and command reference
  - "Redis Essentials" / "Redis in Action" (optional)

## Example labs / project ideas
- Cache a REST API layer with eviction strategies
- Real-time analytics with Streams and consumer groups
- Rate limiter using sliding window with sorted sets
- Pub/Sub notification system for microservices
- Full-featured leaderboard with persistence and sharding

## Tips for instructors
- Mix short demos with interactive labs
- Use Docker to standardize student environments
- Encourage tests of failure modes (restart, network partition, OOM)

## Additional notes
- Adapt depth of modules and labs to class duration and student backgrounds.
- For production topics (TLS, Sentinel, Cluster), provide pre-built scripts to reduce environment setup overhead.

<!-- End of syllabus -->