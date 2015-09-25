2015-09-25T15:40:XX-05:00 [America/Chicago]

- A caching framework, Pelikan ["I came up with the name about three days ago."]
- "I've been at Twitter since 2010, when it was still cool."
- Working on cache the whole time.

- This talk is mostly not about cache but about Twitter's use of cache.
- Scale: many clusters, in containers, automated deployment
- QPS: varies (a lot) from thousands to tens of millions
- Data models, query sizes, access patterns vary greatly

- Cache: a "solved" problem. Twitter uses all of these:
  * twemcache (Twitter's fork of memcached)
  * redis
  * slimcache
  * fastcache
- Why do they use all of these? Because none does everything they need.
- Common challenges for existing caches
  * many ways to fall under SLA
    - ex. had to turn down logging, because of it was writing to disk at exactly the wrong time
  * hotkeys [cache keys that suddenly become super-popular?] and DDoS
  * hard to debug
  * capacity planning surprises
- What do we want?
  * one cache [framework] that covers all cases
  * easy and fun to work with
  * production-ready
    - but what does "production-ready" really mean?
      * "In grad school no one told me I had to pay attention to log rotation."
    - there is no checklist for production-readiness
    - instead, people rely on what everyone else is using (even though they're not necessarily good solutions)
    - or else, we just say "fuck it" and prepare ourselves for failure
- What, specifically, do we want?
  * predictability: latency, performance, failure behavior, resource footprint
  * observability: able to monitor, debug, understand the dynamic behavior of an operation through the code, be available to analytics
  * flexibility
     - Speaker mentions that of the recent features she's added, none took more than a day. It's possible she underestimates the advantage of having written the code base herself.

- Speaker makes an excellent point about *judicious* code re-use. You really want to avoid building upon code you have *just because you have it*. Don't bias your design to what you already have.
- Don't try to future-proof, just try to make it future-compatible.

- Binaries: pelikan_twemcache, pelikan_slimcache, pelikan_redis
- Modules
  * logging, stats, and config are universal, so they really can't be bolted on; they're core
