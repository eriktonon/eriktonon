<div align="center">

# Erik Tonon

**Head of Platform Engineering & Generative AI @ IBM Consulting · Ex-Associate Director at BTG Pactual · Creator of Preceptor OS · Founder @ EdgeSearch Labs**

*Mission-Critical Banking Architecture · Site Reliability Engineering (Build to Manage) · Sovereign Linux & Local AI Systems · Internal Developer Platforms (IDP)*

<p>
  <a href="#-sponsor--open-source-support">
    <img src="https://img.shields.io/badge/%F0%9F%92%96_Sponsor-Erik_Tonon-%23EA4AAA?style=flat-square&logo=githubsponsors&logoColor=white" alt="Sponsor Erik Tonon on GitHub" />
  </a>
  <a href="https://eriktonon.com">
    <img src="https://img.shields.io/badge/Executive_Portfolio-eriktonon.com-%230F62FE?style=flat-square&logo=googlechrome&logoColor=white" alt="Executive Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/erik-tonon/">
    <img src="https://img.shields.io/badge/LinkedIn-in%2Ferik--tonon-%230A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://preceptor.eriktonon.com">
    <img src="https://img.shields.io/badge/Preceptor_OS_(Ordo)-preceptor.eriktonon.com-%23C81D2A?style=flat-square&logo=linux&logoColor=white" alt="Preceptor OS Official Portal" />
  </a>
  <a href="https://ollama.com/eriktonon">
    <img src="https://img.shields.io/badge/Ollama_Hub-52_Models_%C2%B7_129K%2B_Pulls-%23161616?style=flat-square&logo=ollama&logoColor=white" alt="Erik Tonon Ollama Hub Foundry" />
  </a>
  <a href="https://wallywest.eriktonon.com">
    <img src="https://img.shields.io/badge/Wally_West_CI%2FCD-wallywest.eriktonon.com-%234B275F?style=flat-square&logo=elixir&logoColor=white" alt="Wally West Self-Hosted Elixir/OTP CI/CD" />
  </a>
  <a href="https://score.eriktonon.com">
    <img src="https://img.shields.io/badge/DORA_%26_BTM_Assessment-score.eriktonon.com-%2324A148?style=flat-square" alt="Platform Readiness Score" />
  </a>
  <a href="https://tokenomics.eriktonon.com">
    <img src="https://img.shields.io/badge/AI_Tokenomics_%26_FinOps-tokenomics.eriktonon.com-%23262626?style=flat-square" alt="AI Tokenomics Calculator" />
  </a>
  <a href="https://docs.edgesearch.io/">
    <img src="https://img.shields.io/badge/EdgeSearch_Docs-docs.edgesearch.io-%230043CE?style=flat-square" alt="EdgeSearch Documentation" />
  </a>
</p>
</div>

---

## Executive Summary

Engineering executive and principal systems architect with over a decade of hands-on production ownership across **mission-critical banking platforms**, **Internal Developer Platforms (IDPs)**, **high-volume distributed observability**, and **sovereign AI infrastructure**.

Currently serving as **Manager of Platform Engineering & Generative AI at IBM Consulting (Banking Industry)**, leading the **Dojo@Biz** engineering enablement program across dozens of Tier-1 banking squads (19 DORA practices across 4 maturity tiers) and the **ACT Framework (Ask, Check, Tell)** for Central Bank (Bacen) compliant AI governance. Previously served as **Principal SRE & Build to Manage (BTM) Advisor on Projeto HCOM** (Tier-1 Banking & PIX instant payments), **IT Specialist & Associate Director at BTG Pactual** (architecting the centralized enterprise log and telemetry platform), and **Platform SRE at Tiendanube** (creator of the **Nubeportal** Backstage IDP). Creator and daily operator of **[Preceptor OS](https://preceptor.eriktonon.com)**, author of **[Wally West](https://wallywest.eriktonon.com)**, maintainer of 52 open-weights GGUF model builds at **[`ollama.com/eriktonon`](https://ollama.com/eriktonon)** (`129K+` pulls), and founder of **[EdgeSearch Labs](https://github.com/edgesearchlabs)**.

| Engineering Principle | Production Standard |
| :--- | :--- |
| **Shift-Left Operability (`Build to Manage`)** | Systems must be born operable. Deterministic L1–L5 synthetic health probes, W3C `traceparent` propagation, First Failure Data Capture (FFDC), and blast-radius containment are day-zero architecture contracts rather than post-incident patches. |
| **Platform as an Internal Product** | Internal Developer Platforms reduce squad cognitive load by turning security policies, Golden Paths, and Cloud FinOps budgets into self-service defaults. |
| **Governance as a Velocity Multiplier** | Regulatory compliance (Bacen, Basel III, LGPD) accelerates delivery when policy-as-code, SBOM attestation, and SLO error budgets run deterministically inside the CI/CD pipeline. |
| **Sovereign Local-First Systems** | Critical developer toolchains, OS updates, CI/CD runners, and local LLM workloads should execute on auditable bare-metal runtimes without mandatory cloud telemetry or opaque daemon privileges. |

---

## Daily-Driver Engineering Workstation — Built & Operated on Preceptor OS

I built **[Preceptor OS (`v1.6 "Ordo"`)](https://preceptor.eriktonon.com)** to solve concrete resource bottlenecks on my own AI and systems engineering workstation (`NVIDIA RTX 5080` Blackwell 16 GB + `128 GB` DDR5 RAM), and I run it every day as my primary Linux daily-driver operating system (`Preceptor OS 1.6.0 "Ordo"`, `Linux 7.3.9-1-cachyos`, current offline ISO `v1.6.1 "Ordo"` at `5.93 GiB`).

Generalist desktop hosts routinely reserve `25%–40%` of GPU memory for display compositors (`~6,040 MiB` held by WDDM on a 16 GB card) while penalizing container and model-weight I/O across virtualized `ext4.vhdx` / Plan9 layers. Preceptor OS strips out that overhead on bare metal through an **Arch / CachyOS `x86-64-v3`** SIMD-optimized userland, dual kernels (**`Linux 7.3`** performance kernel paired with an **LTS `6.18`** recovery fallback), and a native **KDE Plasma 6 Wayland** session with **Explicit Sync** (`PreceptorBreezeDark` / `PreceptorBreezeMantle`). Reclaiming that headroom lets a single 16 GB workstation hold `24B` `Q4_K_M` coding agents in full VRAM (`88–330 tok/s`), compile Rust workspaces, and run QLoRA / Surgical Abliteration jobs concurrently without swap pressure.

Storage and privilege boundaries follow strict operational invariants. The `100%` offline **Calamares (`unpackfs`)** installer provisions a **`Btrfs`** root (`compress=zstd:3,noatime`) with `@`, `@home`, and `@snapshots` subvolumes wired into **`Snapper`** pre/post-upgrade snapshots, while automatically applying `nodatacow` (`+C`) on `/var/lib/ollama` and `/var/lib/docker` to eliminate Copy-on-Write fragmentation on multi-gigabyte GGUF/Safetensors weights and OCI layers. System management utilities compile as hardened Rust ELF64 binaries (`Full RELRO`, `BIND_NOW`, `NX stack`) that separate unprivileged read-only diagnostics from fixed, zero-argument **Polkit (`pkexec`)** helpers, enforcing zero permanent root daemons and blocking partial `pacman` upgrades.

| Preceptor OS Open-Source Component ([`github.com/preceptor-os`](https://github.com/preceptor-os)) | Architecture & Security Invariants |
| :--- | :--- |
| **[`preceptor-os/preceptor-cve-center`](https://github.com/preceptor-os/preceptor-cve-center)** | Unprivileged Rust read-only CVE and boot-health engine correlating **CISA KEV**, **Arch Security Tracker** (`vercmp` epoch/pkgrel filtering), Electron/Chromium EOL runtimes, DKMS, and RAM drift; ships with a PyQt6 Security Center, transactional `pacman -Syu` Polkit helpers, and the optional **Preceptor Knight 3D** (`org.preceptor.knight`) KDE Plasma 6 widget (`MIT`). |
| **[`preceptor-os/preceptor-drivers`](https://github.com/preceptor-os/preceptor-drivers)** | **Preceptor Auto Discovery Drivers**: standalone Rust hardware discovery and driver provisioning CLI backed by an embedded `SHA-256`-pinned catalog (`--offline` air-gap ready, fail-closed digest verification, and offline Polkit package installation, `MIT`). |
| **[`preceptor-os/deepevil`](https://github.com/preceptor-os/deepevil)** | **DeepEvil v2.0**: installable desktop AI research engine built with **Tauri v2 + Rust**, embedded `llama-server`, 7-pole search federation, Lightpanda SPA reader, and zero-ABI `node:sqlite` FTS5 local storage. |
| **[`preceptor-os/turcopoles`](https://github.com/preceptor-os/turcopoles)** | Local-first AI meeting notes and multi-meeting Ask agent with on-device speech-to-text (`Parakeet TDT 0.6B v3` / `whisper.cpp`), `TitaNet Large` speaker diarization, and the fine-tuned `turcopoles-notes-e4b` (`Gemma 4 E4B` `THINK_LEN=0`, `~135 tok/s` on RTX 5080) with zero meeting bots or cloud uploads (`MIT`). |

---

## Career Trajectory & Leadership Roles

| Period | Role | Organization | Architectural & Executive Scope |
| :--- | :--- | :--- | :--- |
| **2026 – Present** | **Manager of Platform Engineering & Generative AI** | **IBM Consulting** *(Banking Industry)* | Executive leadership of Platform Engineering and GenAI for Tier-1 financial institutions. Leads **Dojo@Biz** (19 DORA practices), Docs-as-Code (**BEX TechDocs**), Kubernetes Golden Paths, and the **ACT Framework** for regulated AI. |
| **2025 – 2026** | **Principal SRE & Advisor Build to Manage** | **Tier-1 National Bank & IBM Consulting** *(Projeto HCOM)* | Architected critical-system topology, blast-radius isolation, L1–L5 synthetic health-check APIs, **FFDC (First Failure Data Capture)**, Golden Signals, SLO Error Budgets, and **Dojo@Scale for PIX** (instant payments under high transactional concurrency). |
| **2024 – 2025** | **Site Reliability Engineer · Platform Engineering** | **Tiendanube** *(Latin America)* | Conceived and implemented **Nubeportal** (Internal Developer Platform built on **Backstage**) and self-service Infrastructure as Code using **Crossplane**, **Terraform**, and **Kubernetes** across dozens of product squads. |
| **2022 – 2024** | **IT Specialist · Associate Director** | **BTG Pactual** *(São Paulo)* | Architected the centralized enterprise **Log Aggregation & Mission-Critical Telemetry Platform** (Elasticsearch/OpenSearch, Kubernetes, long-term compliant retention, and FinOps) for Latin America's largest investment bank. |
| **2021 – Present** | **Founder & Principal Architect** | **[EdgeSearch Labs](https://github.com/edgesearchlabs)** | Engineering consultancy and software studio focused on large-scale search (**Elasticsearch / OpenSearch**), distributed observability (**OpenTelemetry**), **EdgePortal IDP**, and Cloud FinOps (up to 40% infrastructure cost reduction for clients including TIVIT, SEBRAE, SASI, and GDM Seeds). |
| **2020 – 2021** | **Observability & SRE Engineer** | **Tier-1 Financial Conglomerate** | Continuous monitoring on **Red Hat OpenShift**, Prometheus/Grafana RED & Golden Signals dashboards, and proactive SLA anomaly detection prior to customer impact. |
| **2018 – 2020** | **Software & DevOps Engineer** | **Holding Gazin** | Architected **API Pagador** (multi-acquirer payment gateway with deterministic transactional split) and **NullRisk** (B2B wholesale credit scoring & CDC platform), plus enterprise Jenkins/GitLab CI/CD pipelines. |
| **2021 – 2024** | **Creator, MBA Professor & Technical Mentor** | **[Acelera DevOps & MBA Academy](https://github.com/Acelera-DevOps)** | Community mentorship & postgraduate MBA faculty training engineers in Cloud-Native IaC (`Terraform`), AWS ECS Fargate, Multi-AZ VPC, Zero-Trust IAM (`OIDC`/`PoLP`), `Istio` Service Mesh, and SRE Observability. |

---

## Architectural Frameworks & Live Engineering Tools

| Initiative / Platform | Domain | Technical Overview | Access |
| :--- | :--- | :--- | :--- |
| **Preceptor OS (`v1.6 "Ordo"`)** | Sovereign Linux Distribution | Bare-metal AI & systems engineering distribution derived from **Arch / CachyOS `x86-64-v3`** (`Linux 7.3` + LTS `6.18`), **KDE Plasma 6 Wayland** Explicit Sync, `Btrfs` + `Snapper` + `nodatacow`, hardened Rust `Full RELRO` security/driver tooling, and `5.93 GiB` 100% offline Calamares ISO (`v1.6.1`). | [`preceptor.eriktonon.com`](https://preceptor.eriktonon.com) · [`github.com/preceptor-os`](https://github.com/preceptor-os) |
| **Sovereign Local Agent & Abliterated LLM Foundry** | Local LLM Benchmarks & GPU Observatory | **`52` custom-abliterated, `THINK_LEN=0` GGUF-patched, and LoRA-compiled open-weights builds** across `40` Ollama Hub repositories (**`129K+` pulls**, `2B` ternary `Q2_0` to `196B-A11B` MoE + `6` DiT image pipelines), deterministically graded across a 14-point systems rubric, 6-check anti-hallucination audit, and `39x10` `RouterBench` execution graders. | [`ollama.com/eriktonon`](https://ollama.com/eriktonon) · [Live GPU Observatory](https://eriktonon.github.io/ollama-uncensored-llm-benchmarks/) |
| **Wally West (`v0.9`)** | Self-Hosted Elixir/OTP CI/CD | **Apache-2.0** DAG automation engine built on **Elixir 1.18 & Erlang/OTP 27**: `< 70 ms` local BEAM step dispatch, Zero-SQL `ETS` + fail-closed `0600` `DETS` persistence, C11 POSIX privilege-drop helper + rootless Podman/Docker OCI sandboxes, 2-layer Ed25519 STS Plugin SDK, governed 14-tool MCP server, and distributed HTTP Pull-Lease runner fleets. | [`wallywest.eriktonon.com`](https://wallywest.eriktonon.com) |
| **Build to Manage (BTM) v2.0** | SRE & Shift-Left Operability | Reference implementation of the **11 IBM Build to Manage practices**: L1–L5 Synthetic HealthCheck APIs (`/health/deep?synthetic=true`), W3C `traceparent` propagation, **FFDC snapshots**, CloudEvents catalog, Runbooks as Code, and interactive **IBM Carbon v11** SRE Control Plane. | [`eriktonon/build-to-manage`](https://github.com/eriktonon/build-to-manage) |
| **Platform Readiness Score** | DORA & BTM Maturity Diagnostic | Interactive executive diagnostic evaluating engineering organizations across **19 Platform Engineering practices** and 4 DORA maturity tiers (*Beginner, Foundational, High-Performing, Elite & Adaptive*). | [`score.eriktonon.com`](https://score.eriktonon.com) |
| **AI Tokenomics & FinOps Calculator** | GenAI Architecture & FinOps | Financial and architectural modeling tool for enterprise LLM deployments: context-window cost projection, multi-provider routing economics, caching ROI, and infrastructure sizing. | [`tokenomics.eriktonon.com`](https://tokenomics.eriktonon.com) |
| **EdgeSearch & EdgePortal Docs** | Distributed Data & IDP | Reference architecture documentation for **Elasticsearch/OpenSearch** node segregation (Master, Ingest, Data, Coordinator), Index Lifecycle Management (ILM), OpenTelemetry collectors, and **EdgePortal IDP**. | [`docs.edgesearch.io`](https://docs.edgesearch.io/) |
| **Executive Portfolio & Essays** | Systems Architecture | Engineering essays on **Martin Kleppmann's distributed consensus in instant payments (PIX)**, **ACT Governance for Banking AI**, **Platform as an Internal Product**, and **Active SRE Resilience**. | [`eriktonon.com`](https://eriktonon.com) |

---

## Featured Open Source & Reference Repositories

- **[`eriktonon/ollama-uncensored-llm-benchmarks`](https://github.com/eriktonon/ollama-uncensored-llm-benchmarks)** · **Sovereign Local Agent, SecOps & Abliterated LLM Benchmarks (GGUF v2.0)**: Pure-Rust `ollama-bench` evaluation CLI, `< 15 ms` GGUF v3 `THINK_LEN=0` binary header patch recipes, failure-mode audits, and drop-in LiteLLM / Continue / RooCode / OpenWebUI configs across 52 published Ollama builds (`Apache-2.0`).
- **[`eriktonon/build-to-manage`](https://github.com/eriktonon/build-to-manage)** · **Build to Manage (BTM) Framework v2.0**: IBM Cloud Architecture & SRE reference implementing L1–L5 synthetic health checks, W3C TraceContext distributed tracing, FFDC snapshot capture, and automated contract testing.
- **[`preceptor-os/preceptor-cve-center`](https://github.com/preceptor-os/preceptor-cve-center)** & **[`preceptor-os/preceptor-drivers`](https://github.com/preceptor-os/preceptor-drivers)** · **Preceptor OS Hardened Rust Security & Driver Engines**: Read-only CISA KEV + Arch Security Tracker CVE auditor with PyQt6 UI and `org.preceptor.knight` 3D KDE Plasma 6 widget, paired with an offline `SHA-256`-pinned hardware driver installer and zero-injection Polkit helpers (`MIT`).
- **[`preceptor-os/deepevil`](https://github.com/preceptor-os/deepevil)** & **[`preceptor-os/turcopoles`](https://github.com/preceptor-os/turcopoles)** · **Sovereign Desktop AI Research & Meeting Intelligence**: **DeepEvil v2.0** (`Tauri v2 + Rust`, embedded `llama-server`, 7-pole search federation, Lightpanda SPA reader, `node:sqlite` FTS5) and **Turcopoles** (local `Parakeet TDT` / `Whisper` + `TitaNet` speaker diarization + `turcopoles-notes-e4b` Ask agent).
- **[`eriktonon/aidlc-harness`](https://github.com/eriktonon/aidlc-harness)** · **AI-DLC Deterministic Quality & Security Harness**: Verification gates and security scanning guardrails for AI-assisted software delivery across `Claude Code`, `Kiro`, and `GitHub Copilot` (`MIT`).
- **[`eriktonon/ibm-bob-tuning`](https://github.com/eriktonon/ibm-bob-tuning)** · **IBM Bob IDE v2.1.0+ Engineering Tuning Kit**: Safe Turbo Mode policies, curated `PE-AGENTS-IBM` specialist modes and subagents, 47 engineering skills, zero-dependency native Rust/Node MCP server, and single-command cross-platform installers (`MIT`).
- **[`eriktonon/opentelemetry-demo`](https://github.com/eriktonon/opentelemetry-demo)** · **Distributed Observability Reference Architecture**: Polyglot microservice topology instrumented with OpenTelemetry, Data Prepper, Prometheus & OpenSearch for end-to-end trace and RED metric correlation.
- **[`eriktonon/openclaude`](https://github.com/eriktonon/openclaude)** · **Autonomous Coding-Agent CLI**: Terminal-first multi-provider agent harness supporting OpenAI, Gemini, DeepSeek & Ollama alongside GitHub Models with Model Context Protocol (MCP) tool execution.
- **[`edgesearchlabs/airllm`](https://github.com/edgesearchlabs/airllm)** · **Layer-Wise LLM Inference Optimization**: Execution of 70B+ parameter large language models on constrained GPU memory via shard-by-shard layer streaming and VRAM optimization.
- **[`Acelera-DevOps/terraform-aws-ecs`](https://github.com/Acelera-DevOps/terraform-aws-ecs)**, **[`terraform-aws-vpc`](https://github.com/Acelera-DevOps/terraform-aws-vpc)** & **[`terraform-aws-iam`](https://github.com/Acelera-DevOps/terraform-aws-iam)** · **Zero-Trust Cloud-Native IaC Modules**: Modular 3-layer Terraform architecture for AWS ECS Fargate, Multi-AZ VPC isolation with Flow Logs, Keyless GitHub OIDC Federation, and IAM Principle of Least Privilege (PoLP).
- **[`Acelera-DevOps/observability-stack`](https://github.com/Acelera-DevOps/observability-stack)** & **[`Acelera-DevOps/istio-lab`](https://github.com/Acelera-DevOps/istio-lab)** · **SRE Golden Signals & Service Mesh Labs**: OpenTelemetry Collector + Prometheus/Grafana/Loki/Tempo Multi-Burn-Rate SLO stack and Istio Canary Rollouts with `STRICT` mTLS on Kubernetes.

---

## Technology Radar & Engineering Stack

| Domain | Technologies & Standards |
| :--- | :--- |
| **Daily-Driver OS & Systems Hardening** | `Preceptor OS (v1.6 "Ordo" · Arch / CachyOS x86-64-v3)` · `Linux Kernel 7.3 & LTS 6.18` · `KDE Plasma 6 Wayland (Explicit Sync)` · `Btrfs + Snapper + nodatacow` · `ELF64 Hardening (Full RELRO / BIND_NOW / NX)` · `Polkit Zero-Injection` · `Calamares Offline ISO` · `RHEL` |
| **Platform Engineering & Cloud-Native** | `Kubernetes` · `Red Hat OpenShift` · `Wally West CI/CD` · `Backstage (IDP)` · `Crossplane` · `Terraform (HCL)` · `Ansible` · `Argo Rollouts` · `ArgoCD` · `OPA / Kyverno (Policy as Code)` · `Cosign / SBOM` · `Docker / Podman Rootless` |
| **SRE, Observability & Data Scale** | `Build to Manage (BTM)` · `OpenTelemetry (W3C TraceContext)` · `Elasticsearch` · `OpenSearch` · `Prometheus` · `Grafana` · `Qdrant Vector DB` · `PostgreSQL` · `SQLite FTS5` · `ETS / DETS` · `Redis` · `Apache Kafka` · `IBM MQ` |
| **Languages, Desktop & Backend Systems** | `Rust` · `Elixir / OTP` · `Python` · `TypeScript / Node.js` · `Go` · `Java (Quarkus 3 / Spring Boot 3)` · `C11 (POSIX Helpers)` · `Tauri v2` · `Qt6 / QML (PyQt6)` · `PHP (Mezzio)` |
| **Local & Enterprise AI, Foundry & Cloud** | `Ollama / GGUF (THINK_LEN=0)` · `Surgical Abliteration & QLoRA` · `llama.cpp / Unsloth` · `IBM watsonx` · `Model Context Protocol (MCP)` · `Hybrid Vector RAG` · `ACT AI Governance` · `AWS` · `Microsoft Azure` · `Google Cloud (GCP)` · `IBM Cloud` · `Cloud FinOps` |

---

## Academic Background & Verified Credentials

| Credential Category | Qualifications & Verifiable Records |
| :--- | :--- |
| **Postgraduate & Undergraduate Degrees** | **MBA in Finance, Investments & Banking** · **Postgraduate Specialization in Cloud Computing Projects** *(PUC)* · **Bachelor of Science in Information Systems** |
| **Verified Executive & AI Certifications** | [**IBM: License to Lead (First-Line Manager)**](https://www.credly.com/badges/1476e693-b0da-4ca9-8232-1bc58510fea2) *(Credly Verified)* · [**Google: AI Professional Certificate**](https://www.credly.com/badges/05808bd0-1dcd-4b43-a27f-288193e82f39) *(Credly Verified)* |
| **Cloud, Infrastructure & Security** | `AWS` · `Microsoft Azure` · `IBM Cloud` · `Cisco CCNA R&S` · `Linux LPI` · `CompTIA Security+` · `Docker` · `SRE & DevOps` |

---

## 💖 Sponsor & Open-Source Support

If my open-source distributions, local AI foundry builds, and reference architectures (**Preceptor OS**, **52-Model Ollama GGUF Foundry & Benchmarks**, **Wally West CI/CD**, **Build to Manage v2.0**, **DORA & BTM Readiness Assessment**, or **EdgeSearch Observability**) save compute and engineering hours across your stack, consider sponsoring ongoing independent research and public benchmarks:

<p align="center">
  <a href="https://github.com/sponsors/eriktonon">
    <img src="https://img.shields.io/badge/%F0%9F%92%96_Sponsor_Erik_Tonon-GitHub_Sponsors-%23EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor Erik Tonon on GitHub Sponsors" />
  </a>
  <a href="https://score.eriktonon.com">
    <img src="https://img.shields.io/badge/Run_Free_BTM_Diagnostic-score.eriktonon.com-%230F62FE?style=for-the-badge" alt="Platform Readiness Score" />
  </a>
</p>

| Network | Direct Open-Source Contribution Address |
| :--- | :--- |
| **Bitcoin (`BTC`)** | `bc1q0hr95ay33rtazfepg64yddf52q3yqh7ud83cza` |
| **Ethereum (`ETH`)** | `0xE69FCE4Fa35CF3bd98F496337b1eA223270b2c92` |
| **Solana (`SOL`)** | `3E8L1Hdqe7Xk6GCrzHbtY5sReAfLFc9CdwgZxP7qaoHq` |

---

<p align="center">
  <sub><b>Erik Tonon</b> · São Paulo / Paraná, Brazil · <a href="https://eriktonon.com">eriktonon.com</a> · <a href="https://preceptor.eriktonon.com">preceptor.eriktonon.com</a> · <a href="https://www.linkedin.com/in/erik-tonon/">LinkedIn</a> · <a href="mailto:eriktonon@gmail.com">eriktonon@gmail.com</a></sub>
</p>
