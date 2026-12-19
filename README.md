![Awesome Edge Developer Platform](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Developer-Platform/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Edge Developer Platform

> **Curated Directory of Edge Serverless Runtimes, Self-Hosted PaaS, Git-Push Preview Deployments, Edge Storage & KV, Isolate Computing & Full-Stack Edge Frameworks**  
> *Last updated: December 2026*

This repository is a comprehensive, SEO-friendly guide to **SaaS/commercial Edge Developer Platforms** and **open-source self-hosted PaaS & edge runtime projects**. These ecosystems empower full-stack developers, platform engineers, and DevOps teams to deploy web applications, edge middleware, V8/WebAssembly isolates, distributed KV/SQL databases, and container workloads globally with zero cold starts, instant Git-branch preview environments, automatic TLS, and integrated CLI workflows.

## 📑 Table of Contents
- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 🌐 Sector Overview & Market Dynamics

The global **Edge Computing & Edge Developer Platform** market is estimated at **$25B–$35B+ in 2026** (projected to exceed $100B+ by 2030, growing at >25% CAGR), driven by AI-native app generation, low-latency inference, and global serverless workloads. The sector is **moderately concentrated at the top**—with hyperscalers and major edge clouds (AWS, Cloudflare, Vercel, Supabase) capturing significant enterprise share—while remaining **vibrantly fragmented in the mid-market and self-hosted PaaS tier** (Render, Railway, Fly.io, Coolify, Dokploy) rather than a strict winner-take-all market.

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending). Click any Stars_Badge to view its stargazers.

- **[Supabase (Self-Hosted Stack)](https://github.com/supabase/supabase)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/supabase?style=social&color=white)](https://github.com/supabase/supabase/stargazers)  
  Complete open-source Backend-as-a-Service combining PostgreSQL, PostgREST, GoTrue auth, Realtime engine, Storage API, and Edge Runtime deployable via Docker or Kubernetes.

- **[Deno (`denoland/deno`)](https://github.com/denoland/deno)** [![GitHub_Stars](https://img.shields.io/github/stars/denoland/deno?style=social&color=white)](https://github.com/denoland/deno/stargazers)  
  Modern, secure open-source JavaScript and TypeScript runtime featuring built-in tooling, Web Standard APIs, sandboxing, and self-hostable edge serverless execution.

- **[Coolify](https://github.com/coollabsio/coolify)** [![GitHub_Stars](https://img.shields.io/github/stars/coollabsio/coolify?style=social&color=white)](https://github.com/coollabsio/coolify/stargazers)  
  Flagship open-source, self-hostable Heroku, Netlify, and Vercel alternative enabling automatic Git deployments, PR previews, SSL certificates, databases, and Docker services on any VPS.

- **[PocketBase](https://github.com/pocketbase/pocketbase)** [![GitHub_Stars](https://img.shields.io/github/stars/pocketbase/pocketbase?style=social&color=white)](https://github.com/pocketbase/pocketbase/stargazers)  
  Ultra-lightweight, single-binary open-source backend written in Go bundling an embedded SQLite database, real-time subscriptions, user auth, file storage, and an admin UI.

- **[Appwrite](https://github.com/appwrite/appwrite)** [![GitHub_Stars](https://img.shields.io/github/stars/appwrite/appwrite?style=social&color=white)](https://github.com/appwrite/appwrite/stargazers)  
  End-to-end open-source Backend-as-a-Service platform offering databases, OAuth/SSO authentication, file storage, serverless functions, and real-time events.

- **[Dokploy](https://github.com/Dokploy/dokploy)** [![GitHub_Stars](https://img.shields.io/github/stars/Dokploy/dokploy?style=social&color=white)](https://github.com/Dokploy/dokploy/stargazers)  
  Modern open-source Platform-as-a-Service (PaaS) built on Docker and Traefik offering one-click app templates, multi-server cluster scaling, database backups, and Git-push CI/CD.

- **[Dokku](https://github.com/dokku/dokku)** [![GitHub_Stars](https://img.shields.io/github/stars/dokku/dokku?style=social&color=white)](https://github.com/dokku/dokku/stargazers)  
  Lightweight, Docker-powered mini-Heroku PaaS supporting familiar `git push` workflows, Cloud Native Buildpacks, zero-downtime deploys, and official database/cache plugins.

- **[SST (Serverless Stack)](https://github.com/sst/sst)** [![GitHub_Stars](https://img.shields.io/github/stars/sst/sst?style=social&color=white)](https://github.com/sst/sst/stargazers)  
  Open-source framework for building full-stack serverless and edge applications on AWS and Cloudflare with live local debugging and infrastructure-as-code in TypeScript.

- **[OpenFaaS](https://github.com/openfaas/faas)** [![GitHub_Stars](https://img.shields.io/github/stars/openfaas/faas?style=social&color=white)](https://github.com/openfaas/faas/stargazers)  
  Open-source serverless functions platform making it simple to deploy event-driven functions and microservices onto Kubernetes and edge clusters with auto-scaling.

- **[CapRover](https://github.com/caprover/caprover)** [![GitHub_Stars](https://img.shields.io/github/stars/caprover/caprover?style=social&color=white)](https://github.com/caprover/caprover/stargazers)  
  Easy-to-use open-source PaaS and automated web server manager turning bare-metal or cloud VMs into a scalable Heroku-like deployment platform with Let's Encrypt SSL.

- **[Kamal](https://github.com/basecamp/kamal)** [![GitHub_Stars](https://img.shields.io/github/stars/basecamp/kamal?style=social&color=white)](https://github.com/basecamp/kamal/stargazers)  
  Zero-downtime container deployment tool from 37signals that turns any bare-metal server or cloud VM into a production web host using Docker and Kamal Proxy.

- **[workerd (Cloudflare Workers Runtime)](https://github.com/cloudflare/workerd)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudflare/workerd?style=social&color=white)](https://github.com/cloudflare/workerd/stargazers)  
  Open-source JavaScript and WebAssembly serverless runtime powering Cloudflare Workers, enabling developers to run and self-host isolate-based edge compute anywhere.

- **[Spin (Fermyon / CNCF)](https://github.com/fermyon/spin)** [![GitHub_Stars](https://img.shields.io/github/stars/fermyon/spin?style=social&color=white)](https://github.com/fermyon/spin/stargazers)  
  Open-source framework for building and running ultra-fast, sub-millisecond cold-start WebAssembly microservices and web apps across edge and cloud nodes.

- **[Piku](https://github.com/piku/piku)** [![GitHub_Stars](https://img.shields.io/github/stars/piku/piku?style=social&color=white)](https://github.com/piku/piku/stargazers)  
  Tiny, zero-dependency Python script enabling `git push` deployments to your own Raspberry Pi, VPS, or edge server—ideal for lightweight self-hosted apps.

- **[wasmCloud](https://github.com/wasmCloud/wasmCloud)** [![GitHub_Stars](https://img.shields.io/github/stars/wasmCloud/wasmCloud?style=social&color=white)](https://github.com/wasmCloud/wasmCloud/stargazers)  
  CNCF open-source distributed application runtime built on WebAssembly and NATS enabling portable actor workloads to run seamlessly across edge devices and multi-cloud regions.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update Edge Developer Platforms, self-hosted PaaS tools, or WebAssembly runtimes. Please keep descriptions factual, include official links, and follow the existing table/list format.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-Developer-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-Developer-Platform&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Edge Developer Platform**! 🙌  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new edge tools
- 📢 **Sharing** it with your team and developer community

[![Buy Me A Coffee / Sponsor](https://img.shields.io/badge/Sponsor-ishandutta2007-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white)](https://github.com/sponsors/ishandutta2007)
