---
title: "Six years to GDHF Bangkok: digital health is on FHIR and ready to build"
date: 2026-12-10
author: "Fred Hersch"
category: "Events"
badge: "GDHF 2026"
summary: >-
  Five days in Bangkok: highlights from Convergence Bangkok and GDHF 2026, FHIR Foundations and OHS Player demo videos, AI Evals Working Group outputs, and priorities toward WHA 2027.
cover: cover.jpg
coverAlt: "OHS Software Foundation team and panelists gathered in front of the stage at GDHF 2026 in Bangkok"
shortTitle: "GDHF 2026 Bangkok notes"
readMore: "Read the recap"
draft: false
---
**I have been going to the Global Digital Health Forum for six years, and GDHF 2026 in Bangkok felt different from earlier conferences.** Over the years the talk about open standards like [HL7 FHIR](https://fhir.org/) has slowly been building. In Bangkok, it felt like the ecosystem was totally FHIR'd up! Interoperability was front and center and often framed as a key enabler of AI opportunities (we agree). The conversation was more about how we help countries and implementing partners get to scale.

That practical turn is why we have established the [Open Health Stack Software Foundation (OHS-SF)](/foundation.html) at the Linux Foundation: to give the ecosystem a neutral, community-run home for open building blocks that are ready for scale, so every country and implementer does not have to build the same plumbing from scratch.

## Five days in Bangkok: key highlights {kicker="30 Nov - 4 Dec 2026"}

- **Nov 30 - Dec 1 · Convergence Bangkok (Pre-GDHF, hosted by Thailand MoPH & WHO):** Country delegations ran parallel policy and engineering tracks on one scenario: **trusted immunization records that follow a child across clinics and borders.** Technical teams built the full journey using HL7 FHIR R4, WHO SMART Guidelines, structured data capture, offline sync and on-device resources, FHIR Info Gateway access control, FHIR analytics, and verified vaccine certificates (SMART Trust / WHO GDHCN). On Day 2, teams connected their apps for a **live joint demonstration with the policy room**, feeding into the High-Level Government Leaders Dialogue and the draft Bangkok Statement on Trusted Digital Health and AI Cooperation.
- **Dec 2 · GDHF Day 1 (Opening & booth):** Sessions and booth discussions with ministries and implementers focused on production FHIR deployments, local engineering capacity, and sustaining shared open-source infrastructure.
- **Dec 3 · GDHF Day 2 (Main stage & AI Commons):** Dr. Shubs Upadhyay presented "AI evals across the lifecycle" in the morning plenary; OHS-SF co-hosted the afternoon AI Commons for Global Health AI Evals workshop; and I joined the main-stage panel covering OHS Labs results (*The "FHIR Tax" Is Shrinking*), AI Commons, and Convergence Bangkok.
- **Dec 4 · GDHF Day 3 (OHS-SF breakout):** Full room at 8:30 AM for "Introducing the Open Health Stack Software Foundation," covering progress since the July 2026 Linux Foundation intent-to-launch announcement, technical pillar updates, and an open community Q&A panel.

![Policy and technical teams working together at Convergence Bangkok ahead of GDHF 2026](convergence-bangkok.jpg "Two days of parallel policy and hands-on engineering sessions at Convergence Bangkok.")

![Attendees filling the Friday morning OHS Software Foundation breakout at GDHF 2026](ohs-sf-session.jpg "Friday morning at 8:30 AM: full house for the OHS Software Foundation session in Bangkok.")

## Pillar demos and AI Evals outputs {kicker="What we showed"}

![Fred Hersch presenting OHS Labs, AI Commons Evals, and Convergence Bangkok on the GDHF 2026 main stage](gdhf-main-stage.jpg "Presenting OHS Labs, the AI Evals Working Group, and Convergence Bangkok on the GDHF 2026 main stage.")

### 1. FHIR Foundations

[FHIR Foundations](https://docs.ohs.foundation/fhir-foundations/) provides Kotlin Multiplatform (KMP) libraries, SDKs, an access gateway, and analytics pipes for offline-first apps across Android, iOS, desktop, and web. The demo below walks through structured FHIR forms, live FHIRPath validation, on-device care plans, offline sync, and FHIR Info Gateway access control (see also our OHS Labs benchmark, [*The "FHIR Tax" Is Shrinking*](/blog/fhir-standards-tax.html)).

{{< youtube AYLg-5KNPvs >}}

### 2. OHS Player

[OHS Player](https://docs.ohs.foundation/ohs-player/) packages those KMP libraries into a reference runtime configured through standard FHIR Implementation Guides (`Questionnaire`, `FHIRPath`, `PlanDefinition`, `ViewDefinition`) instead of custom per-program app code. Swap the Implementation Guide to run a new clinical workflow behind FHIR Info Gateway, with FHIR Data Pipes exporting data for reporting.

{{< youtube QSXzyn1CkFc >}}

### 3. AI Commons: AI Evals across the lifecycle

At the December 3 [AI Commons for Global Health](https://aicommonsforglobalhealth.org/) workshop, clinicians, builders, researchers, and funders mapped four evaluation stages: defining "good", model selection, pre-deployment testing, and post-deployment monitoring.

![AI Commons for Global Health AI Evals Workstream graphic recording from GDHF 2026](ai-evals-graphic-recording.png "Graphic recording from the AI Evals table at GDHF 2026: 'Safety is an ecosystem job.'")

Key takeaways:

- **Context before metrics:** Map regulators, data readiness, population biases, and clinician needs before setting accuracy targets.
- **Stage gates with feedback loops:** Pair go/no-go checkpoints with silent shadow-mode trials before clinical use, and feed field findings back upstream.
- **Post-deployment monitoring is unowned:** Ongoing safety checks rarely have an owner or budget once a pilot launches.
- **Shared tools over principles:** Priority asks were a clinical triage benchmark library, vendor disclosure templates, and worked evaluation examples.

![Dr. Shubs Upadhyay facilitating the AI Evals Working Group table at GDHF 2026](ai-evals-workshop-table.jpg "Dr. Shubs Upadhyay facilitating the AI Evals Working Group table at the December 3 AI Commons co-design workshop, with worksheets and the lifecycle confidence heat map.")

Workshop worksheets, lifecycle companion, and early v2 draft: [ohs-foundation/ai-evals-wg](https://github.com/ohs-foundation/ai-evals-wg/tree/main/research/gdhf-2026).

## Priorities toward WHA 2027 {kicker="What comes next"}

Over the next five months leading up to our next major moment at the **World Health Assembly in May 2027**, we are focusing on three practical fronts:

- **Community cadence:** Monthly community calls, fortnightly AI Evals Working Group sessions, and open Discord collaboration.
- **Reusable capacity building:** Turn Convergence Bangkok codelabs and sandboxes into self-serve guides for ministry and engineering teams.
- **Founding Member Cohort:** Open through WHA 2027, with always-free participation for individuals, Associate members (ministries, NGOs, academia), and pre-revenue Implementers.

{{< closer >}}
Thanks to everyone who built, demoed, and contributed in Bangkok.

**Explore the [projects](/projects.html), [join the community](/community.html), follow OHS-SF on [LinkedIn](@linkedin), or read about the [Founding Member Cohort](/members.html#founding-cohort).**
{{< /closer >}}
