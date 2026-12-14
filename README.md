# Awesome-R-D-Innovation-Platform

# Top R&D & Innovation Platform Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Idea Management, Innovation Campaigns & Self-Hosted Collaboration Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **R&D & Innovation Platforms**. These tools help organizations capture ideas from employees, customers, and partners; run structured innovation campaigns; evaluate and prioritize proposals; and move the best concepts through experimentation toward implementation—replacing scattered suggestion boxes and email threads with auditable pipelines.

**Examples** include Brightidea, IdeaScale, Wazoku, Qmarkets, HYPE Innovation, Planbox, Spigit, Viima, ITONICS, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine but small open-source presence**. **Ignite** is the most complete self-hosted innovation management platform surfaced, explicitly positioned as an alternative to HYPE Enterprise with campaigns, idea evaluation, partner scouting, strategy building, and phase-gate project management . **InnoVerse** (KfW) provides a corporate innovation collaboration space for projects, news, and events, though it lacks formal idea evaluation workflows . **Lathe** and **metapet** are lightweight local-first tools for individual idea capture and scoring, not organizational platforms . The gap versus SaaS is enterprise campaign management, weighted scoring at scale, and portfolio governance—no open-source project matches Brightidea's enterprise program management or Qmarkets' foresight capabilities.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Brightidea](https://www.brightidea.com/)**  
  Enterprise idea and innovation management platform for running campaigns, challenges, and innovation programs at scale. Rated #1 in its category by some reviewers, though users note the platform can feel overly complex with too many settings and limited customization without developer involvement . Pricing from $99/month .

- **[IdeaScale](https://ideascale.com/)**  
  Cloud-based platform for capturing, evaluating, and scaling organizational ideas through campaigns and workflows. Web-based with no self-hosted option .

- **[Qmarkets](https://www.qmarkets.com/)**  
  Innovation management suite covering ideas, continuous improvement, foresight, and portfolios. Offers self-hosted deployment alongside cloud options .

- **[HYPE Innovation](https://www.hypeinnovation.com/)**  
  Enterprise innovation management with idea campaigns, evaluation workflows, and portfolio tracking. Ignite explicitly positions itself as an open-source alternative to HYPE Enterprise .

- **[Viima](https://www.viima.com/)**  
  Innovation management platform with idea boards, evaluation, and development workflows. Free plan available; paid from $79/month .

- **[Wazoku](https://www.wazoku.com/)**  
  Idea management and open innovation platform connecting organizations with internal and external problem solvers.

- **[Planbox](https://www.planbox.com/)**  
  Agile innovation management platform with idea capture, evaluation, and project execution workflows.

- **[Spigit (Planview)](https://www.planview.com/)**  
  Enterprise idea management and crowdsourcing platform; part of Planview's portfolio management suite.

- **[ITONICS](https://www.itonics-innovation.com/)**  
  Innovation management platform with trend radars, technology scouting, and portfolio management capabilities.

## Open-Source GitHub Projects

- **[Ignite](https://github.com/sarathfrancis90/ignite)**  
  Open-source innovation management platform (AGPLv3) explicitly positioned as a **comprehensive alternative to HYPE Enterprise** . Features include:
  - **Campaign Management**: wizard-driven setup with lifecycle management
  - **Idea Engine**: submission, discussion, voting, and community graduation
  - **Evaluation Engine**: scorecard and pairwise evaluation with weighted scoring and bubble charts
  - **Partner Engagement**: organization database, scouting boards, and use-case pipelines
  - **Strategy Building**: trends, technologies, insights, and innovation portfolios
  - **Project Management**: phase-gate processes with activities, tasks, and gatekeeper decisions
  - **AI-Powered** (optional): semantic similarity, idea enrichment, summarization via pgvector + ONNX Runtime
  - **Stack**: Next.js 14, TypeScript, tRPC, PostgreSQL 15 + Prisma, Redis + BullMQ, Auth.js v5, Socket.io
  - **Deploy**: Docker + Cloud Run 

  **Best for**: organizations wanting a self-hosted HYPE alternative with full campaign-to-project lifecycle.

- **[InnoVerse (openkfw)](https://github.com/openkfw/innoverse)**  
  Corporate innovation collaboration platform (GPL) from KfW focused on **discovery and community** rather than formal idea evaluation . Features include discovering innovative projects, following internal news and announcements, staying updated on events, and commenting with colleagues. **Explicitly not a full innovation management suite**—it provides a collaboration space around innovation initiatives, not campaigns, scorecards, or phase-gate processes. Docker-based quickstart available. GDPR note: does not store personal data by default, but hosting organizations must ensure compliance .

- **[Lathe](https://pypi.org/project/lathe-tools/)**  
  Model-free pipeline (MIT) that turns **cited pain signals** into scored, evidence-backed project ideas . Every idea card requires verbatim citations from real sources—hallucinated evidence is rejected at intake. Deterministic weighted rubric scores cards on standalone viability, audience pull, and other criteria. WIP limit of one card in BUILD prevents idea pile-up. **Scope**: individual or small-team ideation workflow, not organizational campaign management. No network calls in core tool; collectors are separate and read-only .

- **[metapet](https://pypi.org/project/metapet/)**  
  Command-line tool (MIT) for keeping side-project ideas as Markdown files with YAML frontmatter, staged through seed → sketch → spec → building → shipped/shelved . Each stage prompts questions like "What problem does it solve?" and "What is the smallest version you would actually use?" `pet next` ranks ideas by excitement plus impact divided by effort. Git sync supported. **Scope**: personal idea triage, not team collaboration or campaign management .

### Additional Strong Open-Source Options

- **Fider** — Open-source feedback board (AGPL-3.0) for collecting and prioritizing user ideas with voting and status tracking. Positioned as a self-hosted Canny alternative, not an R&D innovation platform—useful for product feedback rather than internal innovation campaigns .
- **Upvora** — Fork of Fider (AGPL-3.0) adding multi-product boards, custom prioritization scorecards, private ideas, and an optional AI ideation agent (Vora). More product-feedback-oriented than innovation management .
- **Decidim** — Participatory democracy platform (AGPL-3.0) for proposing, debating, and voting on ideas. Used for civic participation, not corporate R&D .

**Frameworks for building custom systems**: For **enterprise innovation management with campaigns and phase-gate projects**, **Ignite** is the only open-source option with comparable scope to HYPE or Brightidea—it covers the full lifecycle from campaign setup through evaluation to project execution . For **corporate innovation community and collaboration**, **InnoVerse** provides a lightweight discovery platform but lacks formal evaluation workflows . For **individual ideation with evidence discipline**, **Lathe** enforces citation-backed scoring . For **personal idea triage**, **metapet** offers staged prompts and effort-weighted ranking . None of these match Brightidea's enterprise program management, Qmarkets' foresight capabilities, or IdeaScale's crowdsourcing scale.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source innovation management is early-stage**: **Ignite** is the most complete option but newer with a smaller community . **InnoVerse** is a collaboration space, not a campaign management platform . **Lathe** and **metapet** are individual tools, not organizational platforms . Evaluate maturity and scope against your needs.
- **SaaS platforms serve different segments**: Brightidea and HYPE target enterprise innovation programs; IdeaScale and Viima serve mid-market; Qmarkets adds foresight. These are not interchangeable—evaluate against your program complexity and deployment requirements.
- **Deployment varies**: Qmarkets offers self-hosted ; most others are cloud-only. Ignite supports Docker/Cloud Run ; InnoVerse uses Docker .
- **Licensing varies**: Ignite is AGPLv3 ; InnoVerse is GPL ; Lathe and metapet are MIT . AGPL may have implications for hosted service distribution.

---

**Made for innovation managers, R&D leaders, and platform engineers evaluating idea management and innovation program infrastructure.**  
Let's be honest about the gap between enterprise innovation platforms and open-source building blocks.
