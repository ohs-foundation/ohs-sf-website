---
title: Foundation
description: "An independent, community-owned software foundation hosted by the Linux Foundation — mission, charter, governance and membership."
layout: foundation
pageStyle: foundation
navSection: foundation

# ─── Page content ──────────────────────────────────────────────────────────
# Text fields accept Markdown: **bold**, *italic*, [links](https://…).
# Icons: see WRITING.md → "Icons". Colours: core, toolkit, ai (or leave out).

hero:
  label: The next chapter
  heading: An independent, community-owned software foundation.
  lead: >-
    We're transitioning the current Open Health Stack from a Google-led project into an umbrella
    project at the Linux Foundation — creating a neutral home built to support the global health
    ecosystem it serves.

mission:
  label: The charter · North star
  heading: Catalyze sustainable, next-gen digital health solutions.
  text: >-
    The OHS-SF aims to accelerate "next-gen" digital health aligned with the "Full-STAC remedy"
    approach — co-authored by the WHO Digital Health Unit and a community of partners — by lowering
    the cost of innovation and promoting open standards for health.

charter:
  label: The charter
  heading: Four commitments, one clear boundary.
  lead: What the foundation will do — and the one thing it deliberately won't.
  # Numbered 01, 02, … automatically, in this order.
  commitments:
    - title: Develop & maintain open-source code
      text: >-
        Supporting standards based development that promote interoperability (HL7 FHIR) and
        reusable AI commons libraries and tooling (built on skills, MCP).
    - title: Enable safe AI adoption
      text: >-
        Identifying initiatives like evals and benchmarks to support efforts to develop safe,
        effective, Verifiable AI (with WHO and partners).
    - title: Capacity building, advocacy & ecosystem support
      text: >-
        Promoting person-centered digital transformation and growing local developer capacity
        through workshops, bootcamps, practitioner certifications, and shared deployment playbooks
        and blueprints.
    - title: Standards collaboration
      text: >-
        Partnering with standards development organizations and other software foundations to
        proliferate reference architectures and open standards.
  boundary:
    title: The boundary — no "complete products"
    text: >-
      The foundation will not publish standalone, deployable end-user solutions. It builds the
      blocks; the community builds the applications.

governance:
  label: Governance
  heading: Four-part governance. Balanced voices.
  lead: >-
    Clear roles across fiduciary, technical, project, and advisory bodies keep funding,
    maintainers, and country voices in balance.
  cards:
    - icon: balance
      color: ai
      meta: Fiduciary stewardship · up to 16 seats
      title: Governing Board
      text: >-
        Approves the charter, policies, and annual budget. Up to 14 voting seats — Premier &
        Qualified Grantors (capped at 8), Google, up to 2 elected General representatives, up to 2
        Board-invited Associate network representatives (3-year cap, officers and directors
        eligible), and the elected TAC Chair — plus non-voting WHO and Implementer Observer seats.
    - icon: layers
      color: core
      meta: Cross-pillar technical vision
      title: Technical Advisory Council (TAC)
      text: >-
        Coordinates technical vision and architecture across FHIR Foundations, Reference Toolkit,
        and AI Commons, and recommends engineering and budget priorities. Includes one voting
        representative per Project TSC, Premier Members, and Qualified Grantors, with WHO
        participation and General Member observer access.
    - icon: code
      color: toolkit
      meta: Maintainer-led · 100% free participation
      title: Project TSCs & Open Working Groups
      text: >-
        Maintainer-led Technical Steering Committees govern day-to-day code, security, roadmaps,
        and releases — 100% free and open to any contributor. Open Working Groups (AI Evals,
        Capacity Building, Blueprints & Playbooks) are open to all, with Chair and Co-Chair roles
        led by Premier, Qualified Grantor, and General members.
    - icon: users
      meta: Sovereign & global health input · $0 barrier
      title: External Advisory Council (EAC)
      text: >-
        Advises the Governing Board on global health, country, and sovereign priorities at a $0 fee
        barrier (no Foundation membership required) — bringing together multilateral agencies
        (including World Bank Group and UNICEF), Ministries of Health, NGOs, and standards bodies.
  # The link is the governance docs URL in hugo.yaml (params.links.governanceDocs).
  docsButton: View Governance Docs

model:
  label: Why this model
  heading: Built for neutrality, sustainability and scale.
  items:
    - icon: building
      title: Neutral, open governance
      text: >-
        A trusted non-profit holds the project's assets and trademark. Decisions are made
        transparently by those doing the work.
    - icon: banknote
      title: Sustainable, diverse funding
      text: Tiered memberships and grants de-risk the project — no single funder, no single point of failure.
    - icon: bulb
      color: ai
      title: Future-ready platform
      text: An umbrella structure ready to house new initiatives like an AI Commons — ready for what comes next.
    - icon: wrench
      title: Cost-effective by design
      text: >-
        The Linux Foundation shared "Foundation-as-a-Service" model keeps overheads low meaning the
        majority of funds support coordination of technical projects and the community.

# The membership options (prices, benefits, join buttons) are on the Members page:
# content/members.md → membership. This is the short pointer to them.
membership:
  label: Membership
  heading: Take a seat at the table.
  lead: >-
    Help shape the charter, budget, and direction while sustaining shared open-source infrastructure
    for global digital health. See the membership options, and the organisations already at the table.
  buttons:
    - { label: Membership options, url: /members.html#membership, style: primary, icon: arrow-right-16 }
    - { label: Meet our members & supporters, url: /members.html, style: ghost }
---
