# BookMyZone platform architecture

Status: proposed implementation contract, December 2026.

## Goals
Support 300 daily users initially; prioritize rapid development, reliable bookings and payments, and marketplace-ready venue isolation. Target 100 concurrent users in load tests; targets are not benchmarks.

## Stack
pnpm/Turborepo TypeScript monorepo; Next.js customer web and management dashboard; Expo React Native Android; fresh NestJS backend (latest stable compatible release pinned at implementation); Drizzle/PostgreSQL on RDS; managed ElastiCache Redis; Razorpay; Zod and OpenAPI; TanStack Query; Docker; GitHub Actions. Mumbai AWS region proposed. No microservices.

## Repository layout
```
apps/{api,web,dashboard,mobile}/
packages/{database,contracts,api-client,design-tokens,ui-web,ui-native,utils,config}/
infra/{docker,terraform}/
docs/
tests/{integration,e2e,load}/
.github/workflows/
Dockerfile
docker-compose.dev.yml
pnpm-workspace.yaml
turbo.json
```
NestJS feature modules: auth, organizations, venues, staff, customers, stations, equipment, games, availability, bookings, checkout, payments, refunds, sessions, pricing, loyalty, policies, maintenance, expenses, reports, notifications, audit. Keep controllers thin; use cases own transactions; infrastructure adapters handle external systems. Avoid unnecessary abstraction. Shared API contracts and generated client; clients never access database or compute authoritative prices. Version REST API under /api/v1. Tenant-scoped authorization on every operation.

## Deployment
One EC2 instance, one production application container containing reverse proxy, supervisor, two Next.js processes and NestJS including job processors. Expose only proxy; TLS, private RDS/Redis networking, IAM least privilege, secrets outside images, health checks and graceful shutdown. Build immutable images in CI, store in ECR; S3/CloudFront for assets. Android release built separately using EAS. Single EC2 is a single point of failure; managed data services do not eliminate application downtime. Proposed initial t4g.medium subject to ARM compatibility and load tests. Local Docker Compose for DB/Redis; hot reload for apps.

## Performance
Cache public catalogue and venue settings with tenant-scoped keys, TTLs and post-commit invalidation. Availability display may use 5–15 second cache; never authorize bookings from cache. Invalidate old and new intervals on shifts. No public CDN caching of private responses. Use bounded connection pools, projections, pagination, composite and range indexes, avoid N+1 and bulk bootstrap payloads. Redis failure must not permit double booking. Targets: cached p95 <100ms, ordinary API p95 <300ms; measure under realistic load. Use CloudWatch, structured logs, correlation IDs, backups and restore tests.
