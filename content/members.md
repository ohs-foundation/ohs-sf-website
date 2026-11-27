---
title: Members & supporters
description: "The organisations behind the Open Health Stack Software Foundation — Foundation members, supporting organisations and advisory partners."
layout: members
pageStyle: members
navSection: members

# ─── Page content ──────────────────────────────────────────────────────────
# The organisations and their logos are in data/members.yaml; this file only
# holds the wording. Text fields accept Markdown.

hero:
  label: Members & supporters
  heading: The organisations behind Open Health Stack.
  lead: >-
    Foundation members, supporting organisations and advisory partners working together on shared,
    open building blocks for global digital health.

# One band per group, in this order, on alternating backgrounds. `tiers` are tier
# ids from data/members.yaml; `featured` tiers get the larger cards; `columns: 6`
# puts six logos per row on wide screens (fewer on smaller ones). A band with no
# organisations to show is hidden.
bands:
  - id: members
    label: Foundation members
    heading: Members & strategic partners.
    lead: >-
      Organisations that have joined the Foundation, or partner with it strategically, to fund and
      govern shared open infrastructure.
    tiers: [premier_strategic, general_associate]
    featured: [premier_strategic]
    link: { label: Explore membership options, url: "#membership" }
  - id: supporters
    label: Supporting organisations
    heading: Supporting the mission.
    lead: >-
      Ecosystem organisations supporting the adoption and mission of Open Health Stack. They are not
      Foundation members.
    tiers: [supporters]
    columns: 6
  - id: advisory
    label: Advisory support
    heading: With advisory support from.
    lead: Global organisations advising the Foundation's work.
    tiers: [advisory_support]

membership:
  label: Membership
  heading: Take a seat at the table.
  lead: >-
    Help shape the charter, budget, and direction while sustaining shared open-source infrastructure
    for global digital health. Contributing code is always free.
  # The membership options as described on this page (prices and benefits).
  # (The logos above are grouped separately, by the tiers in data/members.yaml.)
  groups:
    - label: Standard tiers · Linux Foundation model
      tiers:
        - name: Premier
          meta: $100k / year · 3-year baseline (Board exception to min 1 year)
          text: >-
            For anchor funders and strategic technology partners. Includes an appointed Governing
            Board seat (within an 8-seat Premier and Qualified Grantor cap), a voting Technical
            Advisory Council (TAC) seat, Working Group and committee leadership, Linux Foundation
            Silver benefits, founding-member recognition, and upfront grant compatibility. The
            Governing Board (with LF concurrence) may approve a shorter initial term (minimum 1
            year) in exceptional cases.
        - name: General
          meta: 6-band sliding scale · $10k–$60k / yr ($5k–$40k OHS-SF w/ $0 LF Associate)
          text: >-
            For digital health builders, implementers, and NGOs. Annual fees scale across six
            consolidated headcount bands (see schedule below); approved non-profits, academic
            institutions, and public-sector entities may pair with **$0 LF Associate** and pay only
            the OHS-SF General fee. Includes **member-elected Governing Board representation** (1
            seat per 5 General members, up to 2), **TAC Observer access**, Working Group Chair and
            Co-Chair eligibility, and annual leadership and technical access.
        - name: Associate
          meta: $0 / year · non-profit, academic, multilateral & government entities
          text: >-
            Reserved at no cost for approved non-profits, academic and research institutions,
            multilaterals, and government entities (including Ministries of Health). Includes open
            Working Groups, monthly community calls, Discord channels, website recognition, and up
            to two Board-invited Designated Associate voting seats (1-year term, up to 3 consecutive
            years; employees, officers, directors, and designated secretariat leads are eligible).
    - label: Additional pathways · OHS-SF
      tiers:
        - name: Implementer
          meta: $0 / year · Board-approved pre-revenue startups (<10 staff)
          text: >-
            Strictly for commercial, pre-revenue builders with **under 10 consolidated employees**
            actively building on OHS, subject to Governing Board approval (exempt from paid LF
            Silver corporate dues while pre-revenue; not a blanket regional fee waiver). Includes
            website recognition, open Working Group access, and **1 elected non-voting Governing
            Board Observer seat**, with annual review and graduation to General membership once
            revenue-generating.
        - name: Qualified Grantors & sponsorships
          meta: Min $300k aggregate (up to 3 yrs) · Custom targeted sponsorships
          text: >-
            Qualifying strategic grants of **at least $300,000 aggregate** (e.g., $100k/year over 3
            years via the Linux Foundation, LF Charities, or LF Europe) confer **full Premier
            governance parity** for up to 3 years — an appointed Governing Board seat (within the
            8-seat cap), voting TAC seat, and Committee participation. Ring-fenced **Targeted
            Project Sponsorships** (such as AI Commons evals or regional training) are also welcome
            and do not confer an additional Governing Board seat.
  feeSchedule:
    label: General tier · Annual fee schedule
    heading: Sliding scale by organization size.
    lead: >-
      Predictable annual dues across six consolidated headcount bands, with $0 Linux Foundation
      Associate pairing for eligible non-profit, academic, and public-sector organizations.
    columns:
      - Organization size
      - Combined total (new to LF)
      - "OHS-SF General fee (existing LF & non-profits†)"
      - LF Silver (commercial)
    rows:
      - { size: "5,000+ employees",       combined: "$60,000 / yr", ohs: "$40,000 / yr", lf: "$20,000 / yr" }
      - { size: "2,000 – 4,999 employees", combined: "$50,000 / yr", ohs: "$35,000 / yr", lf: "$15,000 / yr" }
      - { size: "1,000 – 1,999 employees", combined: "$45,000 / yr", ohs: "$30,000 / yr", lf: "$15,000 / yr" }
      - { size: "500 – 999 employees",     combined: "$35,000 / yr", ohs: "$20,000 / yr", lf: "$15,000 / yr" }
      - { size: "100 – 499 employees",     combined: "$25,000 / yr", ohs: "$15,000 / yr", lf: "$10,000 / yr" }
      - { size: "Under 100 employees",     combined: "$10,000 / yr", ohs: "$5,000 / yr",  lf: "$5,000 / yr" }
    footnotes:
      - >-
        † **Non-profit, academic, public-sector & existing LF rate:** Approved organizations eligible
        for **$0 LF Associate** membership — as well as existing Linux Foundation corporate members —
        pay only the OHS-SF General fee column ($5,000–$40,000/yr).
      - >-
        **Always open:** Contributing code, Project TSC participation, and open Working Group
        participation remain 100% free for everyone.
  generalBenefits:
    label: General member benefits
    heading: Governance voice plus Linux Foundation perks.
    columns:
      - title: OHS-SF governance, 1:1s & deep dives
        color: core
        items:
          - Elect up to 2 shared Governing Board seats (1 per 5 members) and observe the TAC
          - Chair or Co-Chair Foundation Working Groups and Committees
          - Annual strategy roundtable with Governing Board representatives
          - Bi-annual 45-minute 1:1 consultations with OHS-SF executive and technical leads
          - Two 60-minute tailored deep dives per year plus training and certification discounts
      - title: Linux Foundation Silver perks (commercial)
        color: ai
        items:
          - 10 annual LF training and certification coupons plus LFX Mentorship access
          - Free TODO Group (OSPO) and SPDX membership plus LF Legal Summit access
          - 1 LF Member Summit invite, 20% off LF & AAIF events, and 1 Linux.com feature article/yr
          - Optional $0 LF Associate pairing for eligible non-profits and public entities
        link:
          label: View all Linux Foundation benefits
          url: https://www.linuxfoundation.org/join/benefits
  foundingWindow:
    label: Founding member window · Ahead of WHA '27 launch
    heading: Join the founding cohort.
    lead: >-
      Founding member onboarding is open ahead of our official launch at the World Health Assembly
      in May 2027 (WHA '27), with bi-annual in-person Governing Board meetings at WHA and GDHF.
    items:
      - title: Founding-member recognition
        text: Early brand recognition on ohs.foundation, in launch press, and at the WHA '27 launch convening.
      - title: Direct say in 2027 priorities
        text: Help shape Foundation policies, the 2027 operating budget, and initial Working Group plans.
      - title: Inaugural governance seats
        text: Take the first seats on the Governing Board, TAC, External Advisory Council, and Working Groups.
  docs:
    title: Foundation Governance & Charter
    text: >-
      Read the official Linux Foundation agreement defining membership rights, board composition,
      and Foundation bylaws.
    note: >-
      Amended Charter and 6-band Exhibit C fee schedule approved by the Governing Board in November
      2026; updated Linux Foundation PDF publishing shortly.
    button: View Governance Docs
  # "Join now" goes to the LFX enrollment link and "Get in touch" emails the
  # membership address — both set in hugo.yaml (params.links / params.contact).
  joinButton: Join now
  contactButton: Get in touch
  contactNote: >-
    Prefer a 30-minute 1:1 intro on tier fit and Working Groups? Email
    [membership@ohs.foundation](mailto:membership@ohs.foundation).
---
