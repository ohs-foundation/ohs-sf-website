---
title: "Six years to GDHF Bangkok: digital health is on FHIR and ready to build"
date: 2026-12-10
author: "Fred Hersch"
category: "Events"
badge: "GDHF 2026"
summary: >-
  Notes from Convergence Bangkok, three days at GDHF 2026, demo videos from FHIR Foundations and OHS Player, and what the AI Commons workshop told us about evaluating health AI.
cover: cover.jpg
coverAlt: "OHS Software Foundation team and panelists gathered in front of the stage at GDHF 2026 in Bangkok"
shortTitle: "GDHF 2026 Bangkok notes"
readMore: "Read the recap"
draft: false
---
**I have been going to the Global Digital Health Forum for six years, and GDHF 2026 in Bangkok felt different from earlier conferences.** Over the years the talk about open standards like [HL7 FHIR](https://fhir.org/) has slowly been building. In Bangkok, it felt like the ecosystem was totally FHIR'd up! Interoperability was front and center and often framed as a key enabler of AI opportunities (we agree). The conversation was more about how we help countries and implementing partners get to scale.

That practical turn is why we have established the [Open Health Stack Software Foundation (OHS-SF)](/foundation.html) at the Linux Foundation: to give the ecosystem a neutral, community-run home for open building blocks that are ready for scale, so every country and implementer does not have to build the same plumbing from scratch.

## Two days at Convergence Bangkok {kicker="Pre-GDHF · 30 Nov - 1 Dec"}

The week started before the main conference at Convergence Bangkok, a two-day workshop hosted by Thailand's Ministry of Public Health and the World Health Organization (WHO) on Digital Public Infrastructure for Health (DPI-H).

Country delegations split into two parallel rooms working on one shared scenario: **trusted immunization records that follow a child across clinics and borders.** Policy leads worked through governance, financing, and decision rights in one room. In the other, software engineers spent two days building the clinical journey end to end with HL7 FHIR R4, WHO SMART Guidelines, SMART Trust / GDHCN verification, and Open Health Stack libraries.

On the first day, technical teams wired up structured data capture, offline sync and on-device resources, role-based access control through FHIR Info Gateway, and FHIR analytics. They also learnt about verified vaccine certificates and the WHO GDHCN. On the second day, groups connected their apps into a multi-step journey and joined the policy room for a live demonstration, feeding input into the High-Level Government Leaders Dialogue and the draft Bangkok Statement on Trusted Digital Health and AI Cooperation.

![Policy and technical teams working together at Convergence Bangkok ahead of GDHF 2026](convergence-bangkok.jpg "Two days of parallel policy and hands-on engineering sessions at Convergence Bangkok.")

## Three days at GDHF Bangkok {kicker="GDHF 2026 · 2 - 4 Dec"}

Once the main conference opened on December 2, the pace picked up fast. Between sessions and hallway conversations at our booth, ministries and implementing teams compared notes on real production FHIR deployments, capacity building, and how to sustain shared open-source tools long term.

Day 2 brought a full slate across the main stage and co-design rooms: Dr. Shubs Upadhyay presented "AI evals across the lifecycle" during the morning plenary, we co-hosted the afternoon AI Commons for Global Health workshop, and I joined the main-stage panel sharing OHS Labs results alongside our Bangkok capacity-building work. We wrapped up on Day 3 with our 8:30 AM Friday breakout, "Introducing the Open Health Stack Software Foundation." Even in the earliest slot on the final morning, the room filled up for technical updates across the stack and a candid community Q&A panel.

![Attendees filling the Friday morning OHS Software Foundation breakout at GDHF 2026](ohs-sf-session.jpg "Friday morning at 8:30 AM: full house for the OHS Software Foundation session in Bangkok.")

## What we showed across the three pillars {kicker="Demos and projects"}

OHS-SF organizes its work into [three open-source pillars](/projects.html): core FHIR libraries, a reference app stack, and shared tooling for health AI.

![Fred Hersch presenting OHS Labs, AI Commons Evals, and Convergence Bangkok on the GDHF 2026 main stage](gdhf-main-stage.jpg "Presenting OHS Labs, the AI Evals Working Group, and Convergence Bangkok on the GDHF 2026 main stage.")

### 1. FHIR Foundations

[FHIR Foundations](https://docs.ohs.foundation/fhir-foundations/) provides Kotlin Multiplatform (KMP) libraries, SDKs, an access gateway, and analytics pipes for building offline-first health apps across Android, iOS, desktop, and web from one codebase. In our Bangkok demo below, those pieces run together in a single patient encounter: structured FHIR forms, live FHIRPath validation, on-device care plans, offline sync, and role-based access through FHIR Info Gateway.

{{< youtube AYLg-5KNPvs >}}

Our OHS Labs write-up, [*The "FHIR Tax" Is Shrinking*](/blog/fhir-standards-tax.html), also came up all week: pairing OHS libraries and open Agent Skills with AI coding agents cuts much of the boilerplate cost of building working offline FHIR apps.

### 2. OHS Player

[OHS Player](https://docs.ohs.foundation/ohs-player/) combines those KMP libraries into a starter runtime and reference stack configured through standard FHIR Implementation Guides (`Questionnaire`, `FHIRPath`, `PlanDefinition`, `ViewDefinition`) instead of custom per-program app code. Swap the Implementation Guide and the same cross-platform app runs a new clinical workflow behind FHIR Info Gateway, with FHIR Data Pipes exporting data for reporting.

{{< youtube QSXzyn1CkFc >}}

### 3. AI Commons and evaluating AI across its lifecycle

Teams in Bangkok were focused on a practical question for health AI: how does a ministry or clinic check whether a tool is safe in its own setting, and keep checking after launch? Under our **AI Commons** pillar, OHS-SF co-hosted the **AI Evals Working Group** table at the December 3 [AI Commons for Global Health](https://aicommonsforglobalhealth.org/) workshop, where clinicians, builders, researchers, and funders mapped four lifecycle stages: defining "good", selecting models, pre-deployment testing, and post-deployment monitoring.

![AI Commons for Global Health AI Evals Workstream graphic recording from GDHF 2026](ai-evals-graphic-recording.png "Graphic recording from the AI Evals table at GDHF 2026: 'Safety is an ecosystem job.'")

Four practical themes came out of that room:

1. **Define context before metrics.** Map local regulators, data readiness, population biases, and clinician workflow needs before picking accuracy scores.
2. **Use stage gates with feedback loops.** Pair go/no-go checkpoints with silent shadow-mode trials before live clinical use, and loop field findings back upstream.
3. **Post-deployment monitoring is the biggest blind spot.** Almost nobody owns or funds ongoing safety checks after a pilot launches.
4. **Ship shared tools over more slide decks.** Participants asked for a shared clinical triage benchmark library, vendor disclosure templates, and worked evaluation examples.

![Dr. Shubs Upadhyay facilitating the AI Evals Working Group table at GDHF 2026](ai-evals-workshop-table.jpg "Dr. Shubs Upadhyay facilitating the AI Evals Working Group table at the December 3 AI Commons co-design workshop, with worksheets and the lifecycle confidence heat map.")

The workshop worksheets, lifecycle companion, and early v2 draft are open in the [AI Evals Working Group repository on GitHub](https://github.com/ohs-foundation/ai-evals-wg/tree/main/research/gdhf-2026).

## Looking ahead to WHA 2027 {kicker="What comes next"}

Over the next five months leading up to our next major moment at the **World Health Assembly in May 2027**, we are focusing on three practical fronts:

- **Community calls and working groups.** Keep implementers, maintainers, and AI Evals contributors building together between conferences on Discord and regular calls.
- **Reusable capacity building.** Turn hands-on codelabs and sandboxes from workshops like Convergence Bangkok into self-serve guides for local ministry and engineering teams.
- **Founding Member Cohort.** Keep our Founding Member window open through WHA 2027, while keeping participation free for individual contributors, Associate members (ministries, NGOs, and universities), and pre-revenue Implementers.

{{< closer >}}
Thank you to everyone who showed up, tested code, argued through evaluation workflows, and shared honest lessons from the field in Bangkok.

**Explore the [projects](/projects.html), [join the community](/community.html), follow OHS-SF on [LinkedIn](@linkedin), or read about the [Founding Member Cohort](/members.html#founding-cohort).**
{{< /closer >}}
