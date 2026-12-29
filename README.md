<div align="center">

# Erik Tonon

**Head of Platform Engineering & Generative AI @ IBM Consulting · Ex-Associate Director at BTG Pactual · Creator of Preceptor OS, Salus IAM & Wally West · Founder @ EdgeSearch Labs**

*Mission-Critical Banking Architecture · Site Reliability Engineering (Build to Manage) · Post-Quantum Zero-Trust IAM · Sovereign Linux & Local AI Systems*

<p>
  <a href="#-sponsor--open-source-support">
    <img src="https://img.shields.io/badge/%F0%9F%92%96_Sponsor-Erik_Tonon-%23EA4AAA?style=flat-square&logo=githubsponsors&logoColor=white" alt="Sponsor Erik Tonon on GitHub" />
  </a>
  <a href="https://eriktonon.com">
    <img src="https://img.shields.io/badge/Executive_Portfolio-eriktonon.com-%230F62FE?style=flat-square&logo=googlechrome&logoColor=white" alt="Executive Portfolio at eriktonon.com" />
  </a>
  <a href="https://www.linkedin.com/in/erik-tonon/">
    <img src="https://img.shields.io/badge/LinkedIn-in%2Ferik--tonon-%230A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="Erik Tonon on LinkedIn" />
  </a>
  <a href="https://preceptor.eriktonon.com">
    <img src="https://img.shields.io/badge/Preceptor_OS_(Ordo)-preceptor.eriktonon.com-%23C81D2A?style=flat-square&logo=linux&logoColor=white" alt="Preceptor OS Official Portal" />
  </a>
  <a href="https://github.com/eriktonon/salus-iam-auth">
    <img src="https://img.shields.io/badge/Salus_IAM_Auth-PQC_v1.2-%23005D5D?style=flat-square&logo=rust&logoColor=white" alt="Salus IAM Auth v1.2.1 Post-Quantum Identity and Access Management in Rust" />
  </a>
  <a href="https://ollama.com/eriktonon">
    <img src="https://img.shields.io/badge/Ollama_Hub-52_Models_%C2%B7_129K%2B_Pulls-%23161616?style=flat-square&logo=ollama&logoColor=white" alt="Erik Tonon Ollama Hub Foundry" />
  </a>
  <a href="https://wallywest.eriktonon.com">
    <img src="https://img.shields.io/badge/Wally_West_CI%2FCD-wallywest.eriktonon.com-%234B275F?style=flat-square&logo=elixir&logoColor=white" alt="Wally West Self-Hosted Elixir/OTP CI/CD" />
  </a>
  <a href="https://score.eriktonon.com">
    <img src="https://img.shields.io/badge/DORA_%26_BTM_Assessment-score.eriktonon.com-%2324A148?style=flat-square" alt="Platform Readiness Score Diagnostic" />
  </a>
  <a href="https://tokenomics.eriktonon.com">
    <img src="https://img.shields.io/badge/AI_Tokenomics_%26_FinOps-tokenomics.eriktonon.com-%23262626?style=flat-square" alt="AI Tokenomics and FinOps Calculator" />
  </a>
  <a href="https://docs.edgesearch.io/">
    <img src="https://img.shields.io/badge/EdgeSearch_Docs-docs.edgesearch.io-%230043CE?style=flat-square" alt="EdgeSearch Architecture Documentation" />
  </a>
</p>
</div>

---

## Executive Summary

Engineering executive and principal systems architect with over a decade of production ownership in Tier-1 banking. My technical focus spans **Internal Developer Platforms (IDPs)**, **high-volume distributed observability**, **post-quantum Zero-Trust IAM**, and **sovereign AI infrastructure**.

I currently serve as **Manager of Platform Engineering & Generative AI at IBM Consulting (Banking Industry)**. I lead **Dojo@Biz** across dozens of Tier-1 banking squads (19 DORA practices across 4 maturity tiers). I also govern the **ACT Framework (Ask, Check, Tell)** for Central Bank (Bacen) AI compliance. Earlier, I served as **Principal SRE & Build to Manage (BTM) Advisor on Projeto HCOM** for PIX instant payments. Before IBM, I was **IT Specialist & Associate Director at BTG Pactual** and **Platform SRE at Tiendanube** (**Nubeportal** Backstage IDP).

In open source, I created **[Preceptor OS](https://preceptor.eriktonon.com)**, **[Salus IAM Auth](https://github.com/eriktonon/salus-iam-auth)** & **[Wally West](https://github.com/eriktonon/wally-west)** ([`wallywest.eriktonon.com`](https://wallywest.eriktonon.com)). I maintain 52 open-weights GGUF builds at **[`ollama.com/eriktonon`](https://ollama.com/eriktonon)** (`129K+` pulls) and lead **[EdgeSearch Labs](https://github.com/edgesearchlabs)**.

| Engineering Principle | Production Standard |
| :--- | :--- |
| **Shift-Left Operability (`Build to Manage`)** | Systems must be born operable. Day-zero contracts enforce L1–L5 synthetic health probes, W3C `traceparent` propagation, FFDC snapshots, and blast-radius containment. |
| **Platform as an Internal Product** | Internal Developer Platforms cut squad cognitive load. Security policies, Golden Paths, and Cloud FinOps budgets ship as self-service defaults. |
| **Governance as a Velocity Multiplier** | Regulatory compliance (Bacen / Basel III / LGPD) accelerates delivery. Policy-as-code, SBOM attestation, and SLO error budgets run deterministically inside CI/CD. |
| **Sovereign Local-First Systems** | Critical toolchains, OS updates, IAM planes, CI/CD runners, and local LLMs execute on auditable bare-metal runtimes. Zero mandatory cloud telemetry or opaque root daemons. |

---

## Daily-Driver Engineering Workstation — Built & Operated on Preceptor OS

I built **[Preceptor OS (`v1.6 "Ordo"`)](https://preceptor.eriktonon.com)** to eliminate GPU and I/O bottlenecks on my workstation (`NVIDIA RTX 5080` Blackwell 16 GB + `128 GB` DDR5 RAM). It runs every day as my primary Linux operating system (`Preceptor OS 1.6.0 "Ordo"`, `Linux 7.3.9-1-cachyos`, offline ISO `v1.6.1 "Ordo"` at `5.93 GiB`).

Generalist desktop hosts reserve `25%–40%` of GPU memory for compositors (`~6,040 MiB` under WDDM on 16 GB cards). Virtualized `ext4.vhdx` and Plan9 layers further penalize container and model-weight I/O. Preceptor OS removes that overhead on bare metal through an **Arch / CachyOS `x86-64-v3`** SIMD userland and dual kernels (**`Linux 7.3`** + **LTS `6.18`**). Its **KDE Plasma 6 Wayland** session uses **Explicit Sync** (`PreceptorBreezeDark` / `PreceptorBreezeMantle`). Reclaiming that VRAM lets a single 16 GB GPU hold `24B` `Q4_K_M` coding agents (`88–330 tok/s`). Rust workspaces compile concurrently alongside QLoRA or Surgical Abliteration jobs without swap pressure.

Storage and privilege boundaries follow strict operational invariants. The `100%` offline **Calamares (`unpackfs`)** installer provisions a **`Btrfs`** root (`compress=zstd:3,noatime`) with `@`, `@home` & `@snapshots` wired into **`Snapper`**. It applies `nodatacow` (`+C`) on `/var/lib/ollama` and `/var/lib/docker` to stop Copy-on-Write fragmentation on multi-gigabyte GGUF weights. System utilities compile as hardened Rust ELF64 binaries (`Full RELRO`, `BIND_NOW`, `NX stack`) paired with zero-argument **Polkit (`pkexec`)** helpers. Zero permanent root daemons run in the background, and partial `pacman` upgrades are blocked by design.

| Boot & Kernel Integrity (`Plymouth L1`) | Daily-Driver Session (`KDE Plasma 6 Wayland`) | Air-Gapped Provisioning (`Offline Calamares DevKit`) |
| :---: | :---: | :---: |
| <a href="https://preceptor.eriktonon.com"><img src="https://raw.githubusercontent.com/preceptor-os/.github/main/assets/02-boot-plymouth-l1.png" alt="Preceptor OS v1.6 Ordo Plymouth L1 boot splash and Linux 7.3 CachyOS kernel handoff." width="100%" /></a> | <a href="https://preceptor.eriktonon.com"><img src="https://raw.githubusercontent.com/preceptor-os/.github/main/assets/03-live-desktop-breeze.png" alt="Preceptor OS KDE Plasma 6 Wayland Explicit Sync desktop session running PreceptorBreezeDark." width="100%" /></a> | <a href="https://preceptor.eriktonon.com"><img src="https://raw.githubusercontent.com/preceptor-os/.github/main/assets/05-setup-developer-kit.png" alt="Preceptor OS 100% offline Calamares installer provisioning Btrfs Snapper subvolumes and Developer Kit." width="100%" /></a> |

| Preceptor OS Open-Source Component ([`github.com/preceptor-os`](https://github.com/preceptor-os)) | Architecture & Security Invariants |
| :--- | :--- |
| **[`preceptor-os/preceptor-cve-center`](https://github.com/preceptor-os/preceptor-cve-center)** | Unprivileged Rust read-only CVE and boot-health engine correlating **CISA KEV** with **Arch Security Tracker** (`vercmp` filtering), Electron EOL runtimes, DKMS & RAM drift. Ships a PyQt6 Security Center, transactional `pacman -Syu` Polkit helpers, plus the **Preceptor Knight 3D** (`org.preceptor.knight`) KDE Plasma 6 widget (`MIT`). |
| **[`preceptor-os/preceptor-drivers`](https://github.com/preceptor-os/preceptor-drivers)** | **Preceptor Auto Discovery Drivers** standalone Rust hardware discovery and driver provisioning CLI (`MIT`). Uses an embedded `SHA-256`-pinned catalog with `--offline` air-gap support, fail-closed digest verification & Polkit package installation. |
| **[`preceptor-os/deepevil`](https://github.com/preceptor-os/deepevil)** | **DeepEvil v2.0** installable desktop AI research engine built with **Tauri v2 + Rust** and an embedded `llama-server`. Combines 7-pole search federation with a Lightpanda SPA reader and zero-ABI `node:sqlite` FTS5 local storage. |
| **[`preceptor-os/turcopoles`](https://github.com/preceptor-os/turcopoles)** | Local-first AI meeting notes and multi-meeting Ask agent using on-device speech-to-text (`Parakeet TDT 0.6B v3` / `whisper.cpp`) and `TitaNet Large` diarization. Runs `turcopoles-notes-e4b` (`Gemma 4 E4B` `THINK_LEN=0`, `~135 tok/s` on RTX 5080) with zero meeting bots or cloud uploads (`MIT`). |

---

## Career Trajectory & Leadership Roles

| Period | Role | Organization | Architectural & Executive Scope |
| :--- | :--- | :--- | :--- |
| **2026 – Present** | **Manager of Platform Engineering & Generative AI** | **IBM Consulting** *(Banking Industry)* | Executive leadership of Platform Engineering and GenAI for Tier-1 financial institutions. Leads **Dojo@Biz** (19 DORA practices), Docs-as-Code (**BEX TechDocs**), Kubernetes Golden Paths, plus the **ACT Framework** for regulated AI. |
| **2025 – 2026** | **Principal SRE & Advisor Build to Manage** | **Tier-1 National Bank & IBM Consulting** *(Projeto HCOM)* | Architected critical-system topology, blast-radius isolation, L1–L5 synthetic health-check APIs & **FFDC (First Failure Data Capture)**. Directed Golden Signals, SLO Error Budgets, plus **Dojo@Scale for PIX** under high concurrency. |
| **2024 – 2025** | **Site Reliability Engineer · Platform Engineering** | **Tiendanube** *(Latin America)* | Conceived and built **Nubeportal**, an Internal Developer Platform on **Backstage**. Delivered self-service Infrastructure as Code via **Crossplane**, **Terraform** & **Kubernetes** across dozens of product squads. |
| **2022 – 2024** | **IT Specialist · Associate Director** | **BTG Pactual** *(São Paulo)* | Architected the centralized enterprise **Log Aggregation & Mission-Critical Telemetry Platform** for Latin America's largest investment bank. Owned Elasticsearch/OpenSearch clusters, Kubernetes ingestion, compliant retention & FinOps. |
| **2021 – Present** | **Founder & Principal Architect** | **[EdgeSearch Labs](https://github.com/edgesearchlabs)** | Engineering consultancy and studio specializing in large-scale search (**Elasticsearch / OpenSearch**), **OpenTelemetry**, **EdgePortal IDP** & FinOps. Delivered up to 40% cloud cost reductions for TIVIT, SEBRAE, SASI & GDM Seeds. |
| **2021 – 2024** | **Creator, MBA Professor & Technical Mentor** | **[Acelera DevOps & MBA Academy](https://github.com/Acelera-DevOps)** | Postgraduate MBA faculty training engineers in Cloud-Native IaC (`Terraform`), AWS ECS Fargate & Multi-AZ VPC. Taught Zero-Trust IAM (`OIDC`/`PoLP`), `Istio` Service Mesh & SRE Observability. |
| **2020 – 2021** | **Observability & SRE Engineer** | **Tier-1 Financial Conglomerate** | Operated continuous monitoring on **Red Hat OpenShift** with Prometheus/Grafana RED & Golden Signals dashboards. Built proactive SLA anomaly detection prior to customer impact. |
| **2018 – 2020** | **Software & DevOps Engineer** | **Holding Gazin** | Architected **API Pagador** (multi-acquirer payment gateway with deterministic split) and **NullRisk** (B2B wholesale credit scoring & CDC). Automated enterprise Jenkins/GitLab CI/CD pipelines. |

---

## Architectural Frameworks & Live Engineering Tools

| Initiative / Platform | Domain | Technical Overview | Access |
| :--- | :--- | :--- | :--- |
| **Salus IAM Auth (`v1.2.1`)** | Post-Quantum Zero-Trust IAM | **Apache-2.0** Auth 2027 reference IdP and PDP in **Rust 2024** (`#![deny(unsafe_code)]`, 16 crates) and **PostgreSQL 16** (7 isolated schemas). Implements **NIST FIPS 203/204/205** (`ML-KEM`, `ML-DSA-65`, `SLH-DSA` WORM audit), **CFRG `X-Wing`**, **NIST SP 800-227 `MAL-BIND` v2** & **RFC 10073 / RFC 9964 `AKP`**. Delivers `< 8 KB` **RFC 9449 DPoP**, `135 B` Phantom Session Cookies, Zero-CDN WCAG 2.1 AA Hosted Login with **COSE `-49` Passkeys**, **SCIM 2.0** & `< 2 ms` **Google Zanzibar** (`RBAC + ReBAC + ABAC + Zookie`). | [`eriktonon/salus-iam-auth`](https://github.com/eriktonon/salus-iam-auth) · [Release `v1.2.1`](https://github.com/eriktonon/salus-iam-auth/releases/tag/v1.2.1) |
| **Preceptor OS (`v1.6 "Ordo"`)** | Sovereign Linux Distribution | Bare-metal AI and systems distribution built on **Arch / CachyOS `x86-64-v3`** (`Linux 7.3` + LTS `6.18`) with **KDE Plasma 6 Wayland** Explicit Sync. Ships `Btrfs` + `Snapper` + `nodatacow`, hardened Rust `Full RELRO` security/driver tooling & a `5.93 GiB` 100% offline Calamares ISO (`v1.6.1`). | [`preceptor.eriktonon.com`](https://preceptor.eriktonon.com) · [`github.com/preceptor-os`](https://github.com/preceptor-os) |
| **Sovereign Local Agent & Abliterated LLM Foundry** | Local LLM Benchmarks & GPU Observatory | **`52` custom-abliterated, `THINK_LEN=0` GGUF-patched & LoRA-compiled open-weights builds** across `40` Ollama Hub repositories (**`129K+` pulls**, `2B` ternary `Q2_0` to `196B-A11B` MoE + `6` DiT pipelines). Graded via a 14-point systems rubric, 6-check anti-hallucination audit & `39x10` `RouterBench` execution graders. | [`ollama.com/eriktonon`](https://ollama.com/eriktonon) · [Live GPU Observatory](https://eriktonon.github.io/ollama-uncensored-llm-benchmarks/) |
| **Wally West (`v0.9.0`)** | Self-Hosted Elixir/OTP CI/CD | **Apache-2.0** DAG pipeline engine built on **Elixir 1.18 & Erlang/OTP 27** (`Bandit` + `Plug`) with Zero-SQL `ETS` + `0600` `DETS` + `.log.gz` tiered storage (`55–110 MiB` idle RAM). Dispatches local steps in `< 70 ms` via a C11 privilege-drop helper (`wally-step-helper`) or rootless Podman/Docker OCI sandboxes (`24.87 s` vs `48.17 s` Next.js 14 DAG benchmark). Ships optional **Salus IAM Auth PQC** coupling, a 2-layer Ed25519 STS Plugin SDK, a 14-tool MCP server & stateless HTTP-pull `WALLY_ROLE=runner` fleets. | [`eriktonon/wally-west`](https://github.com/eriktonon/wally-west) · [`wallywest.eriktonon.com`](https://wallywest.eriktonon.com) |
| **Build to Manage (BTM) v2.0** | SRE & Shift-Left Operability | Reference implementation of the **11 IBM Build to Manage practices** with L1–L5 Synthetic HealthCheck APIs (`/health/deep?synthetic=true`) and W3C `traceparent` propagation. Includes **FFDC snapshots**, CloudEvents catalogs, Runbooks as Code & an **IBM Carbon v11** SRE Control Plane. | [`eriktonon/build-to-manage`](https://github.com/eriktonon/build-to-manage) |
| **Platform Readiness Score** | DORA & BTM Maturity Diagnostic | Interactive executive diagnostic scoring engineering organizations across **19 Platform Engineering practices**. Benchmarks squads across 4 DORA maturity tiers (*Beginner, Foundational, High-Performing, Elite & Adaptive*). | [`score.eriktonon.com`](https://score.eriktonon.com) |
| **AI Tokenomics & FinOps Calculator** | GenAI Architecture & FinOps | Financial and architectural modeling calculator for enterprise LLM deployments. Projects context-window costs, multi-provider routing economics, caching ROI & GPU sizing. | [`tokenomics.eriktonon.com`](https://tokenomics.eriktonon.com) |
| **EdgeSearch & EdgePortal Docs** | Distributed Data & IDP | Reference architecture guides for **Elasticsearch/OpenSearch** node segregation (Master, Ingest, Data, Coordinator) and Index Lifecycle Management (ILM). Covers OpenTelemetry collector topologies plus **EdgePortal IDP**. | [`docs.edgesearch.io`](https://docs.edgesearch.io/) |
| **Executive Portfolio & Essays** | Systems Architecture | Engineering essays on **Martin Kleppmann's distributed consensus in instant payments (PIX)** and **ACT Governance for Banking AI**. Also examines **Platform as an Internal Product** and **Active SRE Resilience**. | [`eriktonon.com`](https://eriktonon.com) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/eriktonon/ollama-uncensored-llm-benchmarks/main/assets/svg_01_vram_tier_champions.dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/eriktonon/ollama-uncensored-llm-benchmarks/main/assets/svg_01_vram_tier_champions.light.svg">
  <img alt="Ollama GGUF v2.0 VRAM Tier Champions vector chart comparing 14-point systems precision and full-VRAM decode throughput across 4GB to 80GB+ GPU hardware tiers." src="https://raw.githubusercontent.com/eriktonon/ollama-uncensored-llm-benchmarks/main/assets/svg_01_vram_tier_champions.light.svg" width="100%">
</picture>

---

## Featured Open Source & Reference Repositories

- **[`eriktonon/salus-iam-auth`](https://github.com/eriktonon/salus-iam-auth)** · **Salus IAM Auth (`v1.2.1` · Auth 2027 Post-Quantum Reference)**: Multi-tenant OAuth 2.1 / OIDC / FIDO2 `COSE -49` Passkeys IdP, SCIM 2.0 broker & `< 2 ms` Google Zanzibar engine (`RBAC + ReBAC + ABAC + Zookie`) in Rust 2024 (`#![deny(unsafe_code)]`) and PostgreSQL 16 (7 isolated schemas). Implements NIST FIPS 203/204/205, CFRG `X-Wing`, NIST SP 800-227 `MAL-BIND` v2 & RFC 10073 / RFC 9964 `AKP`. Ships `< 8 KB` RFC 9449 DPoP, `135 B` Phantom Session Cookies, `SLH-DSA-SHAKE-128f` WORM audit chains & a `< 60 s` standalone `salus-cli` quickstart (`Apache-2.0`).
- **[`eriktonon/wally-west`](https://github.com/eriktonon/wally-west)** · **Wally West (`v0.9.0` · Self-Hosted Elixir/OTP CI/CD & DAG Engine)**: Zero-SQL pipeline orchestrator on Elixir 1.18 & Erlang/OTP 27 (`Bandit` + `Plug`) backed by in-memory `ETS`, `0600` `DETS` & `.log.gz` tiered storage (`55–110 MiB` idle RAM). Starts local steps in `< 70 ms` via C11 `wally-step-helper` or rootless Podman/Docker OCI sandboxes (`24.87 s` vs `48.17 s` measured Next.js 14 DAG build). Ships optional Salus IAM Auth PQC coupling (OIDC / RFC 10073 / DPoP), a 2-layer Ed25519 STS Plugin SDK, a 14-tool MCP server & stateless HTTP-pull `WALLY_ROLE=runner` fleets (`Apache-2.0`, [Release `v0.9.0`](https://github.com/eriktonon/wally-west/releases/tag/v0.9.0)).
- **[`eriktonon/ollama-uncensored-llm-benchmarks`](https://github.com/eriktonon/ollama-uncensored-llm-benchmarks)** · **Sovereign Local Agent, SecOps & Abliterated LLM Benchmarks (GGUF v2.0)**: Pure-Rust `ollama-bench` evaluation CLI and `< 15 ms` GGUF v3 `THINK_LEN=0` binary header patch recipes (`Apache-2.0`). Includes failure-mode audits plus drop-in LiteLLM / Continue / RooCode / OpenWebUI configs across 52 published Ollama builds.
- **[`eriktonon/build-to-manage`](https://github.com/eriktonon/build-to-manage)** · **Build to Manage (BTM) Framework v2.0**: IBM Cloud Architecture & SRE reference implementing L1–L5 synthetic health checks and W3C TraceContext distributed tracing. Ships FFDC snapshot capture and automated contract testing.
- **[`preceptor-os/preceptor-cve-center`](https://github.com/preceptor-os/preceptor-cve-center)** & **[`preceptor-os/preceptor-drivers`](https://github.com/preceptor-os/preceptor-drivers)** · **Preceptor OS Hardened Rust Security & Driver Engines**: Read-only CISA KEV + Arch Security Tracker CVE auditor with PyQt6 UI and `org.preceptor.knight` 3D KDE Plasma 6 widget (`MIT`). Paired with an offline `SHA-256`-pinned hardware driver installer and zero-injection Polkit helpers.
- **[`preceptor-os/deepevil`](https://github.com/preceptor-os/deepevil)** & **[`preceptor-os/turcopoles`](https://github.com/preceptor-os/turcopoles)** · **Sovereign Desktop AI Research & Meeting Intelligence**: **DeepEvil v2.0** (`Tauri v2 + Rust`, embedded `llama-server`, 7-pole search federation, Lightpanda SPA reader, `node:sqlite` FTS5). Paired with **Turcopoles** for local `Parakeet TDT` / `Whisper` transcription, `TitaNet` diarization & `turcopoles-notes-e4b` multi-meeting Q&A (`MIT`).
- **[`eriktonon/aidlc-harness`](https://github.com/eriktonon/aidlc-harness)** & **[`eriktonon/ibm-bob-tuning`](https://github.com/eriktonon/ibm-bob-tuning)** · **AI-DLC Quality Harness & IBM Bob IDE v2.1.0+ Engineering Tuning Kit**: Deterministic verification gates across `Claude Code`, `Kiro` & `GitHub Copilot` (`MIT`). Ships Safe Turbo Mode policies, 47 `PE-AGENTS-IBM` engineering skills, a zero-dependency Rust/Node MCP server & single-command installers.

<details>
<summary><strong>Additional Engineering Labs, Agent Tooling & Cloud-Native IaC Modules (8 Repositories)</strong></summary>

- **[`eriktonon/opentelemetry-demo`](https://github.com/eriktonon/opentelemetry-demo)** · **Distributed Observability Reference Architecture**: Polyglot microservice topology instrumented with OpenTelemetry, Data Prepper, Prometheus & OpenSearch. Demonstrates end-to-end trace and RED metric correlation.
- **[`eriktonon/openclaude`](https://github.com/eriktonon/openclaude)** · **Autonomous Coding-Agent CLI**: Terminal-first multi-provider agent harness supporting OpenAI, Gemini, DeepSeek & Ollama alongside GitHub Models. Executes governed Model Context Protocol (MCP) tools.
- **[`edgesearchlabs/airllm`](https://github.com/edgesearchlabs/airllm)** · **Layer-Wise LLM Inference Optimization**: Runs 70B+ parameter language models on constrained GPU memory. Uses shard-by-shard layer streaming and deterministic VRAM budgeting.
- **[`Acelera-DevOps/terraform-aws-ecs`](https://github.com/Acelera-DevOps/terraform-aws-ecs)**, **[`terraform-aws-vpc`](https://github.com/Acelera-DevOps/terraform-aws-vpc)** & **[`Acelera-DevOps/terraform-aws-iam`](https://github.com/Acelera-DevOps/terraform-aws-iam)** · **Zero-Trust Cloud-Native IaC Modules**: Modular 3-layer Terraform architecture for AWS ECS Fargate and Multi-AZ VPC isolation with Flow Logs. Enforces Keyless GitHub OIDC Federation and IAM Least Privilege (PoLP).
- **[`Acelera-DevOps/observability-stack`](https://github.com/Acelera-DevOps/observability-stack)** & **[`Acelera-DevOps/istio-lab`](https://github.com/Acelera-DevOps/istio-lab)** · **SRE Golden Signals & Service Mesh Labs**: OpenTelemetry Collector + Prometheus/Grafana/Loki/Tempo Multi-Burn-Rate SLO stack. Paired with Istio Canary Rollouts and `STRICT` mTLS on Kubernetes.

</details>

---

## Technology Radar & Engineering Stack

| Domain | Technologies & Standards |
| :--- | :--- |
| **Post-Quantum Cryptography & Zero-Trust Identity** | `Salus IAM Auth (v1.2.1)` · `NIST FIPS 203 / 204 / 205 (ML-KEM / ML-DSA-65 / SLH-DSA)` · `CFRG X-Wing` · `NIST SP 800-227 MAL-BIND v2` · `RFC 10073 & RFC 9964 AKP` · `OAuth 2.1 / OIDC / RFC 9449 DPoP` · `FIDO2 COSE -49 Passkeys` · `SCIM 2.0` · `Google Zanzibar ReBAC`. |
| **Daily-Driver OS & Systems Hardening** | `Preceptor OS (v1.6 "Ordo" · Arch / CachyOS x86-64-v3)` · `Linux Kernel 7.3 & LTS 6.18` · `KDE Plasma 6 Wayland (Explicit Sync)` · `Btrfs + Snapper + nodatacow` · `ELF64 Hardening (Full RELRO / BIND_NOW / NX)` · `Polkit Zero-Injection` · `Calamares Offline ISO` · `RHEL`. |
| **Platform Engineering & Cloud-Native** | `Kubernetes` · `Red Hat OpenShift` · `Wally West CI/CD (v0.9.0)` · `Backstage (IDP)` · `Crossplane` · `Terraform (HCL)` · `Ansible` · `Argo Rollouts` · `ArgoCD` · `OPA / Kyverno (Policy as Code)` · `Cosign / SBOM` · `Docker / Podman Rootless`. |
| **SRE, Observability & Data Scale** | `Build to Manage (BTM)` · `OpenTelemetry (W3C TraceContext)` · `Elasticsearch` · `OpenSearch` · `Prometheus` · `Grafana` · `Qdrant Vector DB` · `PostgreSQL 16` · `SQLite FTS5` · `ETS / DETS` · `Redis` · `Apache Kafka` · `IBM MQ`. |
| **Languages, Desktop & Backend Systems** | `Rust (2024 Edition)` · `Elixir / OTP` · `Python` · `TypeScript / Node.js` · `Go` · `Java (Quarkus 3 / Spring Boot 3)` · `C11 (POSIX Helpers)` · `Tauri v2` · `Qt6 / QML (PyQt6)` · `PHP (Mezzio)`. |
| **Local & Enterprise AI, Foundry & Cloud** | `Ollama / GGUF (THINK_LEN=0)` · `Surgical Abliteration & QLoRA` · `llama.cpp / Unsloth` · `IBM watsonx` · `Model Context Protocol (MCP)` · `Hybrid Vector RAG` · `ACT AI Governance` · `AWS` · `Microsoft Azure` · `Google Cloud (GCP)` · `IBM Cloud` · `Cloud FinOps`. |

---

## Academic Background & Verified Credentials

| Credential Category | Qualifications & Verifiable Records |
| :--- | :--- |
| **Postgraduate & Undergraduate Degrees** | **MBA in Finance, Investments & Banking** · **Postgraduate Specialization in Cloud Computing Projects** *(PUC)* · **Bachelor of Science in Information Systems**. |
| **Verified Executive & AI Certifications** | [**IBM: License to Lead (First-Line Manager)**](https://www.credly.com/badges/1476e693-b0da-4ca9-8232-1bc58510fea2) *(Credly Verified)* · [**Google: AI Professional Certificate**](https://www.credly.com/badges/05808bd0-1dcd-4b43-a27f-288193e82f39) *(Credly Verified)*. |
| **Cloud, Infrastructure & Security** | `AWS` · `Microsoft Azure` · `IBM Cloud` · `Cisco CCNA R&S` · `Linux LPI` · `CompTIA Security+` · `Docker` · `SRE & DevOps`. |

---

## 💖 Sponsor & Open-Source Support

My open-source operating systems, post-quantum IAM engines, local AI foundry builds & SRE frameworks (**Preceptor OS**, **Salus IAM Auth**, **52-Model Ollama GGUF Foundry & Benchmarks**, **Wally West CI/CD**, **Build to Manage v2.0**, **DORA & BTM Readiness Assessment** & **EdgeSearch Observability**) are published freely for engineering teams. If they save compute and architecture hours across your stack, consider sponsoring ongoing independent research and public benchmarks.

<p align="center">
  <a href="https://github.com/sponsors/eriktonon">
    <img src="https://img.shields.io/badge/%F0%9F%92%96_Sponsor_Erik_Tonon-GitHub_Sponsors-%23EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor Erik Tonon on GitHub Sponsors" />
  </a>
  <a href="https://score.eriktonon.com">
    <img src="https://img.shields.io/badge/Run_Free_BTM_Diagnostic-score.eriktonon.com-%230F62FE?style=for-the-badge" alt="Run Free Platform Readiness Score Diagnostic" />
  </a>
</p>

| Network | Direct Open-Source Contribution Address |
| :--- | :--- |
| **Bitcoin (`BTC`)** | `bc1q0hr95ay33rtazfepg64yddf52q3yqh7ud83cza` |
| **Ethereum (`ETH`)** | `0xE69FCE4Fa35CF3bd98F496337b1eA223270b2c92` |
| **Solana (`SOL`)** | `3E8L1Hdqe7Xk6GCrzHbtY5sReAfLFc9CdwgZxP7qaoHq` |

---

<p align="center">
  <sub><b>Erik Tonon</b> · São Paulo / Paraná, Brazil · <a href="https://eriktonon.com">eriktonon.com</a> · <a href="https://preceptor.eriktonon.com">preceptor.eriktonon.com</a> · <a href="https://github.com/eriktonon/salus-iam-auth">Salus IAM Auth</a> · <a href="https://github.com/eriktonon/wally-west">Wally West</a> · <a href="https://www.linkedin.com/in/erik-tonon/">LinkedIn</a> · <a href="mailto:eriktonon@gmail.com">eriktonon@gmail.com</a></sub>
</p>
