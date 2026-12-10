---
title: "Six years to GDHF Bangkok: digital health is on FHIR and ready to build"
date: 2026-12-10
author: "Fred Hersch"
category: "Events"
badge: "GDHF 2026"
summary: >-
  Three highlights from GDHF 2026 in Bangkok: the Pre-GDHF Convergence workshop, showcasing open FHIR engineering across the conference, and AI Evals Working Group sessions with AI Commons for Global Health.
cover: cover.jpg
coverAlt: "OHS Software Foundation team and panelists gathered in front of the stage at GDHF 2026 in Bangkok"
shortTitle: "GDHF 2026 Bangkok notes"
readMore: "Read the recap"
draft: false
---
**I have been going to the Global Digital Health Forum for six years, and GDHF 2026 in Bangkok felt different from earlier conferences.** Over the years the talk about open standards like [HL7 FHIR](https://fhir.org/) has slowly been building. In Bangkok, it felt like the ecosystem was totally FHIR'd up! Interoperability was front and center and often framed as a key enabler of AI opportunities (we agree). The conversation was more about how we help countries and implementing partners get to scale.

That practical turn is why we have established the [Open Health Stack Software Foundation (OHS-SF)](/foundation.html) at the Linux Foundation: to give the ecosystem a neutral, community-run home for open building blocks that are ready for scale, so every country and implementer does not have to build the same plumbing from scratch.

## 1. Pre-GDHF workshop: Convergence Bangkok {kicker="Highlight 01 · Pre-GDHF"}

Ahead of GDHF, Thailand's Ministry of Public Health and the World Health Organization (WHO) hosted **Convergence Bangkok**, a two-day workshop on Digital Public Infrastructure for Health (DPI-H). Country delegations worked in parallel policy and engineering tracks around one shared scenario: **trusted immunization records that follow a child across clinics and borders.**

- **Policy track:** Country leads worked through national architecture, governance, financing, and decision rights.
- **Hands-on engineering track:** Developers built the clinical journey end to end using HL7 FHIR R4, WHO SMART Guidelines, structured data capture, offline sync and on-device resources, role-based access control through FHIR Info Gateway, FHIR analytics, and verified vaccine certificates (SMART Trust / WHO GDHCN).
- **Live joint demonstration:** Teams connected their apps into a multi-step journey and demonstrated it live with the policy track, feeding directly into the High-Level Government Leaders Dialogue and the draft Bangkok Statement on Trusted Digital Health and AI Cooperation.

![Policy and technical teams working together at Convergence Bangkok ahead of GDHF 2026](convergence-bangkok.jpg "Two days of parallel policy and hands-on engineering sessions at Convergence Bangkok.")

## 2. Showcasing the FHIR work across GDHF {kicker="Highlight 02 · FHIR in action"}

Across main-stage panels, booth conversations, and a packed 8:30 AM Friday breakout session ("Introducing the Open Health Stack Software Foundation"), the focus stayed practical: showing working open-source FHIR tooling that countries and implementers can deploy today.

![Attendees filling the Friday morning OHS Software Foundation breakout at GDHF 2026](ohs-sf-session.jpg "Full room for the Introducing the Open Health Stack Software Foundation breakout at GDHF 2026.")

### FHIR Foundations

[FHIR Foundations](https://docs.ohs.foundation/fhir-foundations/) provides Kotlin Multiplatform (KMP) libraries, SDKs, an access gateway, and analytics pipes for offline-first health apps across Android, iOS, desktop, and web. The demo below walks through structured FHIR forms, live FHIRPath validation, on-device care plans, offline sync, and FHIR Info Gateway access control:

{{< youtube AYLg-5KNPvs >}}

In both hallway and main-stage discussions, our recent OHS Labs benchmark, [*The "FHIR Tax" Is Shrinking*](/blog/fhir-standards-tax.html), also drew strong interest: combining OHS libraries and open Agent Skills with AI coding agents significantly cuts the cost and boilerplate of building working offline FHIR apps.

![Fred Hersch presenting OHS Labs, AI Commons Evals, and Convergence Bangkok on the GDHF 2026 main stage](gdhf-main-stage.jpg "Presenting OHS Labs, the AI Evals Working Group, and Convergence Bangkok on the GDHF 2026 main stage.")

### OHS Player

[OHS Player](https://docs.ohs.foundation/ohs-player/) packages those KMP libraries into a reference runtime configured through standard FHIR Implementation Guides (`Questionnaire`, `FHIRPath`, `PlanDefinition`, `ViewDefinition`) instead of custom per-program app code. Swap the Implementation Guide to run a new clinical workflow behind FHIR Info Gateway, with FHIR Data Pipes exporting records for reporting:

{{< youtube QSXzyn1CkFc >}}

## 3. AI Evals Working Group sessions with AI Commons for Global Health {kicker="Highlight 03 · AI Commons"}

With open FHIR data foundations maturing, the practical question for health AI is how ministries and clinics verify safety before and after deployment. Alongside Dr. Shubs Upadhyay's main-stage talk ("AI evals across the lifecycle"), OHS-SF co-hosted the **AI Evals Working Group** table with [AI Commons for Global Health](https://aicommonsforglobalhealth.org/), bringing clinicians, builders, researchers, and funders together around four lifecycle stages: defining "good", model selection, pre-deployment testing, and post-deployment monitoring.

![AI Commons for Global Health AI Evals Workstream graphic recording from GDHF 2026](ai-evals-graphic-recording.png "Graphic recording from the AI Evals table at GDHF 2026: 'Safety is an ecosystem job.'")

Key takeaways from the working group:

- **Context before metrics:** Map regulators, data readiness, population biases, and clinician needs before setting accuracy targets.
- **Stage gates with feedback loops:** Pair go/no-go checkpoints with silent shadow-mode trials before clinical use, and feed field findings back upstream.
- **Post-deployment monitoring is the biggest blind spot:** Ongoing safety checks rarely have a clear owner or budget once a pilot launches.
- **Shared tools over principles:** Priority asks were a clinical triage benchmark library, vendor disclosure templates, and worked evaluation examples.

![Dr. Shubs Upadhyay facilitating the AI Evals Working Group table at GDHF 2026](ai-evals-workshop-table.jpg "Dr. Shubs Upadhyay facilitating the AI Evals Working Group table at the December 3 AI Commons co-design workshop, with worksheets and the lifecycle confidence heat map.")

Explore and contribute to the workshop worksheets, lifecycle companion, and early v2 framework at [ohs-foundation/ai-evals-wg](https://github.com/ohs-foundation/ai-evals-wg/tree/main/research/gdhf-2026).

## Get involved ahead of WHA 2027 {kicker="Call to action"}

Over the next five months leading up to our next major moment at the **World Health Assembly in May 2027**, here is how to get involved:

- **Join the community calls and working groups:** Plug into monthly community calls, fortnightly AI Evals Working Group sessions, and open discussions on [Discord](@discord) via our [Community page](/community.html).
- **Build with the stack and reuse the codelabs:** Try [FHIR Foundations](https://docs.ohs.foundation/fhir-foundations/), [OHS Player](https://docs.ohs.foundation/ohs-player/), and our repositories on [GitHub](@github) as we package the Convergence Bangkok codelabs and sandboxes for self-serve adoption.
- **Join the Founding Member Cohort:** Our [Founding Member window](/members.html#founding-cohort) is open through WHA 2027 for organizations shaping the charter and roadmap, with always-free participation for individuals, Associate members (ministries, NGOs, academia), and pre-revenue Implementers.

{{< closer >}}
Thanks to everyone who built, demoed, and contributed in Bangkok.

**Explore the [projects](/projects.html), [join the community](/community.html), follow OHS-SF on [LinkedIn](@linkedin), or read about the [Founding Member Cohort](/members.html#founding-cohort).**
{{< /closer >}}
