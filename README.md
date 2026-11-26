<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:2563eb&height=200&section=header&text=Amir%20Moeen%20Rahmani&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Lead%20Backend%20%26%20DevOps%20Engineer%20%7C%20Node.js%2C%20TypeScript%20%26%20Kubernetes&descSize=16&descAlignY=58&animation=fadeIn" width="100%" alt="Amir Moeen Rahmani Banner" />

<a href="https://www.linkedin.com/in/mrsinarj">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3200&pause=900&color=3B82F6&center=true&vCenter=true&width=720&lines=30M%2B+Users+%26+43k%2B+Peak+CCU+at+99.9%25+Uptime+(Mafioso);60%25+Cloud+Cost+Cut+%7C+Kubernetes+320+to+176+Threads;Zero-Downtime+Live+MongoDB+v4.4+to+v8.0+Cluster+Upgrade;Creator+of+Blink+(blinkapp.ir)+%7C+Relocating+to+Turkiye+(UTC%2B3)" alt="Typing SVG" />
</a>

<br/>

<a href="https://www.linkedin.com/in/mrsinarj"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://blinkapp.ir"><img src="https://img.shields.io/badge/Blink_Platform-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Blink App" /></a>
<a href="mailto:MrSinaRJ@gmail.com"><img src="https://img.shields.io/badge/Email_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<img src="https://img.shields.io/badge/Relocating_to_Turkiye-UTC%2B3-16A34A?style=for-the-badge" alt="Relocating to Turkiye" />
<img src="https://komarev.com/ghpvc/?username=MrSinaRJ&label=Profile%20Views&color=2563eb&style=for-the-badge" alt="Profile Views" />

</div>

---

### Production Impact at a Glance

| 30M+ Users / 43k+ Peak CCU | 60% Monthly Cloud Cost Cut | 0 Downtime Live Migration | 1,824 Contributions (Last 12 Mos) |
| :---: | :---: | :---: | :---: |
| Sustained **99.9% uptime** on a real-time multiplayer PvP backend (**Mafioso**) | Right-sized multi-node-pool K8s from **320 to 176 threads** (152 vCPU / 928 GB RAM) | Led live **MongoDB v4.4 to v8.0** multi-node cluster upgrade under active traffic | **6,389 contributions** since 2022 across 27 repos (**18 in TypeScript**) |

---

### Live GitHub Activity & Contribution Velocity

<div align="center">

<a href="https://github.com/MrSinaRJ">
  <img src="https://streak-stats.demolab.com?user=MrSinaRJ&theme=github-dark-blue&hide_border=true&ring=3b82f6&fire=f97316&currStreakLabel=60a5fa" alt="GitHub Streak" />
</a>

<br/>

<a href="https://github.com/MrSinaRJ">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=MrSinaRJ&bg_color=0d1117&color=e2e8f0&line=3b82f6&point=60a5fa&area=true&area_color=1d4ed8&hide_border=true" width="100%" alt="Contribution Activity Graph" />
</a>

</div>

> **Context for hiring teams:** 23 of my 27 repositories are private production codebases (including **Mafioso**, **Mafioso Infra**, **Blink**, and **Keycloak IAM** services), which is why my contribution graph reflects daily production shipping across TypeScript, Node.js, and Kubernetes.

---

### How I Architect Production Systems

```mermaid
flowchart LR
    C[Players & Web Clients] --> N[Ingress Nginx / TLS]
    N --> API[Node.js / TypeScript / NestJS & Go Services]
    API --> RS[Redis Sentinel Distributed Locks]
    API --> MQ[Kafka / RabbitMQ Event Bus]
    API --> DB[(MongoDB v8.0 & PostgreSQL)]
    MQ --> W[Async Workers & LiveOps]
    K8S[Multi-Node-Pool Kubernetes + Argo CD] -. orchestrates .-> API
    OBS[Prometheus + Grafana + Alertmanager + Fluentd/S3] -. monitors .-> K8S
```

---

### Engineering Deep Dives (Click to Expand)

<details>
<summary><b>1. Cutting Monthly Kubernetes Cloud Spend by 60% Without Latency Regression (Mafioso)</b></summary>
<br/>

* **Challenge:** Over-provisioned multi-node-pool cluster running 320 threads for a 30M+ user, 43k+ peak CCU real-time multiplayer PvP game.
* **Action:** Profiled CPU/memory utilization across game rooms, persistence workers, and databases; consolidated workloads and right-sized the cluster from **320 to 176 threads (152 vCPU / 928 GB RAM)**; automated Linux page-cache and backup cleanup (`vmtouch`/`flock`).
* **Result:** **60% lower monthly cloud bill** while holding **99.9% uptime** and steady p95 latency under peak PvP load.

</details>

<details>
<summary><b>2. Zero-Downtime MongoDB v4.4 to v8.0 Upgrade & Race-Condition Fixes Under Live Traffic</b></summary>
<br/>

* **Challenge:** Legacy MongoDB v4.4 cluster running live multiplayer traffic alongside concurrent battle-settlement race conditions and state exploits.
* **Action:** Coordinated staged driver upgrades, replica-set sync verification, and rollback safeguards to migrate live from **v4.4 to v8.0**; introduced **Redis Sentinel distributed locks** and refactored core Node.js room and persistence services.
* **Result:** **0 seconds of planned downtime** during the full major-version migration and elimination of duplicate battle-settlement exploits.

</details>

<details>
<summary><b>3. Designing & Building Blink (blinkapp.ir) From Scratch</b></summary>
<br/>

* **Scope:** End-to-end enterprise workflow, process automation, and agile project management platform.
* **Architecture:** Real-time **Server-Sent Events (SSE)** memo threads with a delayed-send outbox buffer, a **compiled no-code visual flow engine**, agile Kanban/sprint tracking, and cron-scheduled BI analytics reports.
* **Security:** Encrypted Redis sessions, hierarchical **RBAC**, **FIDO2/WebAuthn Passkey** authentication, and multilingual PWA support.

</details>

---

### Core Technical Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=nodejs,ts,nestjs,express,go,graphql,postgres,mongodb,redis,kafka,rabbitmq&perline=11" alt="Backend & Data Stack" />

<br/>

<img src="https://skillicons.dev/icons?i=kubernetes,docker,linux,gitlab,githubactions,prometheus,grafana,nginx&perline=8" alt="DevOps & Observability Stack" />

<br/><br/>

**Self-Hosted Production Services Managed:** `GitLab CE` `Argo CD` `Keycloak IAM (OAuth2/OIDC/SSO)` `ELK Stack` `Fluentd/S3` `Jitsi` `NextCloud` `OwnCloud` `Kasm Workspaces` `iRedMail`

</div>

---

### Selected Track Record

| System / Role | Scale & Scope | Key Outcomes |
| :--- | :--- | :--- |
| **Mafioso** (Lead Backend & DevOps, LeanGo Studio) | 30M+ users, 43k+ peak CCU, 18+ mos | 99.9% uptime, 60% K8s cost cut, zero-downtime MongoDB v4.4 to v8.0 upgrade, Redis Sentinel locks |
| **[Blink](https://blinkapp.ir)** (Creator & Architect) | Enterprise workflow & agile PM platform | SSE real-time memos, compiled no-code flow engine, cron BI reports, encrypted Redis sessions, FIDO2 Passkeys |
| **Wejoiner** (Lead Backend, NTA) | Real-time B2B2C live-auction platform | High-throughput Node.js/TS bidding services; cut operational overhead by 15% during peak auctions |
| **Event-Driven ERP & IAM** (Architect) | Sales, Warehouse & Finance microservices | Decoupled event-driven services with centralized Keycloak Admin API identity management |
| **Koobaba** (Full-Stack & Backend, Shomaran) | Consumer platform for Canadian startup | Built the full Node.js backend API and shipped 4 React Native mobile apps end to end |

---

### Open to Opportunities

* **Roles:** Senior / Lead Backend Engineer (Node.js & TypeScript), Tech Lead, Multiplayer / Game Backend Engineer, or Hybrid Backend + Kubernetes Engineer.
* **Location:** Relocating to **Turkiye** (requires **Calisma Izni / Work Permit** support for local roles; available for **Remote B2B, EOR, or Contractor** roles in **UTC+3 / EMEA**).
* **Languages:** English (C1, Fluent) | Persian (Native) | Turkish (A2) | German (A2)
* **Contact:** [MrSinaRJ@gmail.com](mailto:MrSinaRJ@gmail.com) | [linkedin.com/in/mrsinarj](https://www.linkedin.com/in/mrsinarj) | [blinkapp.ir](https://blinkapp.ir)

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,50:1e3a8a,100:0f172a&height=100&section=footer" width="100%" alt="Footer Wave" />
</div>
