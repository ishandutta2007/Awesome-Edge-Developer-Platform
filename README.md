# Awesome-Edge-Developer-Platform

## Top Edge Developer Platform Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Edge Serverless Runtimes, Self-Hosted PaaS, Git-Push Preview Deployments, Edge Storage & KV, Isolate Computing & Full-Stack Edge Frameworks*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge Developer Platforms**. These ecosystems empower developers to deploy full-stack web applications, edge middleware, V8/WebAssembly isolates, distributed KV/SQL databases, and container workloads globally with zero cold starts, instant Git-branch preview environments, automatic TLS, and integrated CLI workflows.



**Examples** include Cloudflare Developer Platform, Vercel, Netlify, AWS Amplify, Supabase, Fly.io, Render, Railway, Heroku, and Deno Deploy (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-featured open-source Vercel/Heroku/Railway alternatives (Coolify, Dokploy, CapRover, Dokku), V8 and WebAssembly edge runtimes (workerd, Deno, Spin, wasmCloud), open Backend-as-a-Service stacks (Supabase, Appwrite, PocketBase), and full-stack edge frameworks — ideal for full-stack developers, platform engineers, DevOps teams, and indie hackers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Paid Pricing | Free Tier Limit | Company Size (Valuation / Market Cap) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Amplify](https://amazon.com)** | Full-stack cloud application platform enabling frontend and mobile developers to build, host, and scale SSR web apps, authentication, data backends, and storage on AWS. | Pay-as-you-go: $0.01/build min, $0.15/GB served, $0.023/GB stored | 1,000 build mins/mo, 15 GB data transfer/mo, 5 GB storage (12-mo Free Tier); AWS Lambda 1M free reqs/mo (Always Free) | ~$2.3T+ Market Cap (Amazon / AWS ~$100B+ ARR) |
| **[Heroku](https://heroku.com)** | Pioneering Platform-as-a-Service (PaaS) renowned for its `git push heroku main` developer experience, buildpacks, managed Postgres/Redis add-ons, and dyno scaling. | Eco Dyno: $5/mo (1,000 shared compute hrs); Basic Dyno: $7/mo (always-on, 0.5 GB RAM); Postgres from $5/mo | No always-free tier; Eco Dynos ($5/mo) sleep after 30 mins inactivity; occasional student/GitHub Education credits | ~$250B+ Market Cap (Salesforce subsidiary) |
| **[Cloudflare Developer Platform](https://cloudflare.com)** | Global Anycast developer platform running JavaScript, Python, and WebAssembly isolates across 300+ cities alongside serverless SQL (D1), zero-egress object storage (R2), Durable Objects, and Queues. | Workers Paid: $5/mo (includes 10M requests & 30M CPU ms/mo) | 100,000 Workers requests/day, 10 ms CPU/invocation, 128 MB RAM; unlimited static Pages requests | ~$110B Market Cap (~$2.7B+ TTM Revenue) |
| **[Supabase](https://supabase.com)** | Cloud Postgres developer platform providing instant REST/GraphQL APIs, authentication, real-time subscriptions, S3-compatible storage, pgvector, and globally distributed Deno Edge Functions. | Pro: $25/mo per project (includes $10 compute credit, 8 GB DB, 100K MAUs) | 2 active projects, 500 MB DB, 50,000 MAUs, 1 GB storage, 5 GB egress, 500K Edge Function invocations/mo (pauses after 7 days idle) | ~$10.5B Valuation (Series F) |
| **[Vercel](https://vercel.com)** | Frontend cloud and edge developer platform featuring automatic Git preview deployments, Edge Functions, Edge Middleware, Fluid Compute, and deep Next.js/AI SDK integration. | Pro: $20/user/mo (includes 1 TB Fast Data Transfer & commercial use) | Hobby (non-commercial only): 100 GB Fast Data Transfer/mo, 1M Edge Requests/mo | ~$9.3B Valuation (Series F) |
| **[Netlify](https://netlify.com)** | Composable web development platform uniting Git-driven CI/CD, Deno-powered Edge Functions, Netlify Blobs, Image CDN, and instant atomic rollbacks. | Pro: $19/member/mo (higher credit pool & team features) | 300 credits/mo hard limit (~15 GB bandwidth or ~20 production deploys/mo; commercial use allowed) | ~$2.0B Valuation (Series D) |
| **[Render](https://render.com)** | Unified cloud platform for hosting web services, static sites, cron jobs, private microservices, managed PostgreSQL, and Redis with zero-downtime Git deploys. | Pro Workspace: $25/mo + compute (Web Services from $7/mo, Postgres from $6/mo) | 25 services, 5 GB bandwidth/mo, 500 build mins/mo (sleeps after 15 mins idle); 1 GB Postgres (expires after 30 days) | ~$1.5B Valuation |
| **[Railway](https://railway.app)** | Instant infrastructure and deployment platform offering canvas-based service orchestration, PR preview environments, usage-based scaling, and one-click databases. | Hobby: $5/mo minimum usage credit | $1–$5 usage credit, 1 project, up to 3 services, 0.5 GB RAM & 0.5 GB volume per service (sleeps when idle) | ~$500M+ Est. Valuation ($100M Series B, ~$100M ARR) |
| **[Fly.io](https://fly.io)** | Developer-focused distributed application platform running Firecracker microVMs close to users across 30+ global regions with private WireGuard mesh networking and Anycast routing. | Pay-as-you-go: ~$1.94/mo per shared-cpu-1x (256 MB RAM); Managed Postgres from $4/mo | $5/mo usage credit (requires credit card; covers up to 3 shared-cpu-1x 256 MB VMs) or 7-day $1 trial without card | ~$300M+ Est. Valuation (~$11M ARR) |
| **[Deno Deploy](https://deno.com)** | Globally distributed serverless JavaScript and TypeScript isolate runtime built on Deno offering sub-millisecond cold starts, Deno KV, and native Web Standard APIs. | Pro: $20/mo (includes 5M requests & 100 GiB egress/mo) | 1M HTTP requests/mo, 20 GiB egress/mo, 10 hrs active CPU/mo, 150 GiB-hrs memory, 5 custom domains | ~$100M+ Est. Valuation ($26M+ Funding) |



## Open-Source GitHub Projects



- **[Coolify](https://github.com)**  

  Flagship open-source, self-hostable Heroku, Netlify, and Vercel alternative enabling automatic Git deployments, PR previews, SSL certificates, databases, and Docker services on any VPS.



- **[Dokploy](https://github.com)**  

  Modern open-source Platform-as-a-Service (PaaS) built on Docker and Traefik offering one-click app templates, multi-server cluster scaling, database backups, and Git-push CI/CD.



- **[CapRover](https://github.com)**  

  Easy-to-use open-source PaaS and automated web server manager turning bare-metal or cloud VMs into a scalable Heroku-like deployment platform with Let's Encrypt SSL.



- **[Dokku](https://github.com)**  

  Lightweight, Docker-powered mini-Heroku PaaS supporting familiar `git push` workflows, Cloud Native Buildpacks, zero-downtime deploys, and official database/cache plugins.



- **[workerd (Cloudflare Workers Runtime)](https://github.com)**  

  Open-source JavaScript and WebAssembly serverless runtime powering Cloudflare Workers, enabling developers to run and self-host isolate-based edge compute anywhere.



- **[Deno (`denoland/deno`)](https://github.com)**  

  Modern, secure open-source JavaScript and TypeScript runtime featuring built-in tooling, Web Standard APIs, sandboxing, and self-hostable edge serverless execution.



- **[Spin (Fermyon / CNCF)](https://github.com)**  

  Open-source framework for building and running ultra-fast, sub-millisecond cold-start WebAssembly microservices and web apps across edge and cloud nodes.



- **[wasmCloud](https://github.com)**  

  CNCF open-source distributed application runtime built on WebAssembly and NATS enabling portable actor workloads to run seamlessly across edge devices and multi-cloud regions.



- **[Supabase (Self-Hosted Stack)](https://github.com)**  

  Complete open-source Backend-as-a-Service combining PostgreSQL, PostgREST, GoTrue auth, Realtime engine, Storage API, and Edge Runtime deployable via Docker or Kubernetes.



- **[Appwrite](https://github.com)**  

  End-to-end open-source Backend-as-a-Service platform offering databases, OAuth/SSO authentication, file storage, serverless functions, and real-time events.



- **[PocketBase](https://github.com)**  

  Ultra-lightweight, single-binary open-source backend written in Go bundling an embedded SQLite database, real-time subscriptions, user auth, file storage, and an admin UI.



- **[SST (Serverless Stack)](https://github.com)**  

  Open-source framework for building full-stack serverless and edge applications on AWS and Cloudflare with live local debugging and infrastructure-as-code in TypeScript.



- **[OpenNext](https://github.com)**  

  Open-source adapter transforming Next.js builds into self-hostable serverless and edge packages deployable across AWS Lambda, Cloudflare Workers, and Node/Docker environments.



- **[Hono](https://github.com)**  

  Ultrafast, lightweight, Web Standards-based open-source web framework built specifically for edge runtimes (Cloudflare Workers, Deno, Bun, Fastly Compute, and Node.js).



- **[Nitro (UnJS)](https://github.com)**  

  Universal open-source server engine powering Nuxt and TanStack Start that compiles full-stack APIs and SSR apps to run on any edge worker, serverless function, or Node server.



- **[OpenFaaS](https://github.com)**  

  Open-source serverless functions platform making it simple to deploy event-driven functions and microservices onto Kubernetes and edge clusters with auto-scaling.



- **[Knative](https://github.com)**  

  CNCF open-source Kubernetes-based platform providing serverless scale-to-zero request routing, revision tracking, and event-driven execution on your own infrastructure.



- **[MinIO](https://github.com)**  

  High-performance, Kubernetes-native open-source S3-compatible object storage serving as a self-hosted alternative to Cloudflare R2 and AWS S3.



- **[Turso / libSQL (`tursodatabase/libsql`)](https://github.com)**  

  Open-source, open-contribution fork of SQLite engineered for low-latency edge compute, embedded replicas, and HTTP-based serverless database querying.



- **[Miniflare (Cloudflare Workers Local Simulator)](https://github.com)**  

  Open-source, high-fidelity local simulator for Cloudflare Workers, D1, R2, KV, and Durable Objects enabling instant offline edge development and testing.



### Additional Strong Open-Source Options



- **[Ptah.sh](https://github.com)** — Self-hosted, open-source Docker Swarm PaaS featuring one-click app templates, automated SSL, S3 backups, and Git deployments.

- **[Kubero](https://github.com)** — Open-source Heroku-like PaaS built on top of Kubernetes offering GitOps pipelines, review apps, and add-on operators.

- **[Bun (`oven-sh/bun`)](https://github.com)** — All-in-one fast JavaScript/TypeScript runtime, bundler, test runner, and package manager widely used in modern edge and serverless containers.

- **[Firecracker (AWS)](https://github.com)** — Open-source virtualization engine written in Rust for launching lightweight, secure multi-tenant microVMs in milliseconds (powering Fly.io).

- **[Traefik Proxy](https://github.com)** — Cloud-native open-source edge router and reverse proxy providing automatic service discovery, Let's Encrypt TLS, and middleware for self-hosted PaaS setups.
