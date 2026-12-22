# free-cache-redis-checklist-dec22
Checklist for free Redis-compatible cache tiers: memory cap, eviction, persistence, limits, latency, TLS/auth, quota end.


## Before you rely on a free cache tier

- [ ] Memory cap, and whether overhead counts against it
- [ ] Eviction policy when full: least-recently-used, random, TTL-only, or writes rejected
- [ ] Persistence and backups: restart survival and restore path
- [ ] Connection and command limits under load
- [ ] Region and latency to your app
- [ ] TLS and authentication on every connection
- [ ] Quota-end behaviour: pause, bill, or data loss

Daily free-tier checklists: https://t.me/day_method
