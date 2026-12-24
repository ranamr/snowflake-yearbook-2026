# Snowflake Yearbook 2026

**An independent annual reference by Snowflake Simplified (SSVI)**  
**Research cut-off:** 25 December 2026

A curated record of Snowflake’s 2026 evolution, written through the **Snowflake Simplified (SSVI) lens**: explain the change clearly, identify the architectural decision it creates, show the enterprise implications, and separate product fact from independent analysis.

The Yearbook is not simply a feature list. It connects release developments to practical questions architects, engineers, platform owners, and leaders need to answer.

> This is an independent community publication. It is not authored, sponsored, endorsed, or maintained by Snowflake Inc.

## The SSVI editorial lens

Every chapter is intended to serve one or more recurring SSVI themes:

- **Simplify the change:** What arrived, in plain language, and what problem it addresses.
- **Architecture & decisions:** What design choices or platform assumptions may need revisiting.
- **Build & implement:** How the capability fits into data, AI, and application delivery patterns.
- **Govern & secure:** Identity, access, policy, trust, observability, and operational boundaries.
- **Optimise & operate:** Performance, cost, reliability, and production lifecycle considerations.
- **SSVI perspective:** Practical implications, trade-offs, maturity, and questions enterprises should ask—clearly labelled as independent editorial analysis.

## Read the Yearbook

- [Read the Yearbook online](docs/yearbook.md)
- [Explore the 2026 release catalogue (CSV)](data/release-catalogue.csv)
- [Download the release catalogue (Excel)](data/release-catalogue.xlsx)
- [Read the editorial themes and enterprise implications](research/editorial-themes.md)
- [Research methodology, status definitions, and source archive](SOURCES.md)

## What this is—and isn't

This Yearbook is an editorial reference and synthesis, not a substitute for Snowflake's official release notes, product documentation, support guidance, or account-specific availability checks. It highlights selected developments and trends; it does not claim to be an exhaustive record of every weekly server change, client/driver update, model listing, region rollout, or behavior change in 2026.

The catalogue is a **research capture and editorial tracker**. Entries should be verified against their linked official detail pages before production adoption. Some descriptions and status labels are still awaiting item-level audit. Please use the official archive as the source of truth.

## Contribute / corrections

If you spot a missing major announcement, a date/status discrepancy, or a broken official source link, please open an issue or submit a pull request with:

1. The Snowflake official release-note or announcement URL.
2. The release date and current status (GA, Preview, Private Preview, or announcement).
3. A concise factual description and the affected catalogue row or Yearbook section.

Please avoid adding unverified claims, marketing copy, or unsupported production-readiness advice.

## Official source of truth

- [All Snowflake release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)
- [Snowflake server releases and feature updates earlier in 2026](https://docs.snowflake.com/en/release-notes/new-features-2026)
- [Current server releases and feature updates](https://docs.snowflake.com/en/release-notes/new-features)
- [Snowflake documentation](https://docs.snowflake.com/)

## Suggested GitHub Pages setup

This repository contains Markdown and CSV content that can be read directly on GitHub. To publish a simple GitHub Pages site, set **Settings → Pages → Deploy from a branch → `main` → `/ (root)`**. The root `index.md` is the landing page; the Markdown links work on GitHub and GitHub Pages.
