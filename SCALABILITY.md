# Scalability Notes

Current setup (SQLite, single process, synchronous DB calls) is right for a small user base and a fast build. I've listed out come changes roughly in the order I'd implement them:

1. **Move to Postgres.** SQLite's single-writer limitation becomes the first real bottleneck once write concurrency goes up. Postgres also gives proper connection pooling and concurrent writes without WAL workarounds

2. **Add a caching layer (Redis).** `GET /tasks/` is read-heavy and mostly the same data per user across requests a short-TTL cache per user cuts DB load significantly for near-zero staleness cost

3. **Async DB driver.** Swap `sqlite3` for an async client (`asyncpg` with Postgres) so route handlers stop blocking the event loop on every query FastAPI is already async-first, the DB layer is the only part not taking advantage of it

4. **Horizontal scaling behind a load balancer.** Since auth is fully stateless (JWT, no server-side sessions), the API can run as N identical replicas behind a load balancer with zero sticky-session requirements

5. **Split into services as usage patterns diverge.** Auth and Tasks currently share a process; if one starts scaling very differently from the other (e.g. auth traffic spikes independently of task writes), splitting them into separate services behind the same gateway avoids over-provisioning the whole app to cover one hot path

6. **Rate limiting at the gateway.** Currently unprotected against abuse, a reverse proxy like nginx or an API gateway with per user rate limits would b a cheap first line of defense before any of the above becomes necessary
