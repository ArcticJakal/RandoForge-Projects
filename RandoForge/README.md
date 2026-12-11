# RandoForge — Multiworld Studio

[← Ecosystem overview](../README.md) · [RandoForge Update Manager](../RFUM/README.md)

<!-- FUTURE ASSET: RandoForge — Multiworld Studio product banner. Add approved artwork only; suggested location: ../assets/branding/. -->

**Created by ArcticJakal**  
RandoForge aims to make randomizers and multiworlds easier to discover, prepare and enjoy while preserving user control and the independence of existing community tools.

**Status:** RandoForge is in private development, with established creative presentation tools and ongoing development of randomizer and multiworld management capabilities. The six pillars below represent our long-term vision.

**Documentation revision:** 1.1 (review candidate) · **Capability evidence last reviewed:** December 2, 2026  
**Accepted private application build at review:** v0.7.8007.

## From a personal project to a gaming studio

RandoForge began as a personal project driven by my passion for gaming, randomizers and creative presentation. What started as customizable gameplay alerts for Archipelago gradually evolved into a broader workspace designed to simplify the gaming experience.

Planning a multiworld exposed another set of problems. Games and APWorld versions, player settings, reusable YAML files, trackers, and stream assets each have their own tools and places to live. RandoForge grew into a studio that can bring those workflows together while letting players keep the tools they already use.

[Archipelago](https://archipelago.gg/) is the first ecosystem RandoForge is being built around. An APWorld is a package for a game or implementation in that ecosystem. Players can choose the features that suit their needs, whether organizing multiworlds, managing configurations, customizing gameplay alerts or presenting their experiences on stream. The broader design leaves room for other randomizers and ways to play over time.

## What the private builds do today

| Area | Scope demonstrated so far |
| --- | --- |
| **Alert art** | Browse, organize and associate artwork with supported gameplay events using the Card Library and Gallery. Gallery behavior has been smoke-tested on Windows. Import review, drafts and optional local OCR have source and regression-test coverage. |
| **Custom gameplay notifications** | Preview and queue customizable visual alerts, with optional presentation through an OBS Studio-compatible browser overlay. Earlier Card Bridge use demonstrated OBS display. Recent private-build checks cover presentation and session workflows within a narrower test scope. |
| **World Manager preview** | Organize local APWorlds, profiles, original YAMLs and saved revisions. Selected Windows workflows have exercised package search, YAML naming and review, exports and saved multiworld player rosters with readiness checks. Catalog coverage varies by game and package. Some configurations need raw YAML. |
| **[RandoForge Update Manager](../RFUM/README.md)** | The separately versioned companion manages updates and recovery. Targeted Windows checks in disposable installations have exercised parts of installation, recovery and temporary test-environment management. |

Current World Manager work focuses on making it easier to identify the right packages and configurations, preserve originals, review changes and prepare a multiworld. Native Windows generation and broader end-to-end compatibility still need verification. Local generation experiments have a limited test scope. Public installation and update instructions will depend on a reviewed public package.

## The six pillars

| Pillar | Where RandoForge is headed |
| --- | --- |
| **Discover** | Find games, randomizer releases and relevant resources. See where they came from and which versions or setups they apply to. |
| **Configure** | Organize settings, templates, presets and player configurations. Keep source files available and make proposed changes easy to review. |
| **Create** | Check readiness, stage generation and retain the settings and outputs needed to understand or reproduce a seed. |
| **Play** | Organize a session and bring together compatible clients, trackers and launch tools as support is verified. |
| **Progress** | Build a useful record of runs, events and milestones, with clear information about what each record can establish. |
| **Broadcast** | Personalize gameplay and broadcasts through customizable alerts, overlays and future presentation tools. |

## Application previews

These are historical screenshots from real private builds, not previews of a public release. The interface may have changed since these captures.

![RandoForge Home screen with studio navigation and the World Manager Preview entry](../assets/screenshots/rando-forge-home-0.7.8004.png)

*Historical application screenshot — RandoForge v0.7.8004, Home. The archived interface shows where the early World Manager preview appeared alongside the studio tools.*

![APWorld Catalog Review dialog showing the Jigsaw package, partial option coverage and raw YAML availability](../assets/screenshots/world-manager-catalog-review-0.7.8006.png)

*Historical application screenshot — World Manager in RandoForge v0.7.8006 Testing. The catalog review shows partial static coverage for one package. The browser frame and local library details were removed.*

![World Manager raw YAML editor with a synthetic draft and a formatting-only review result](../assets/screenshots/world-manager-yaml-review-0.7.8005.png)

*Historical application screenshot — RandoForge v0.7.8005 Testing. Review of a comment-only change in a synthetic YAML draft. The editor reports parsed syntax, unknown compatibility and generator not run.*

<!--
FUTURE APPLICATION PREVIEWS — add verified current captures when ready.
**[Planned screenshot — Card Gallery and reactive-card preview from an identified private build, using artwork cleared for public display.]**

**[Planned screenshot — Current World Manager with synthetic test data and an identified build.]**
-->

## Working alongside existing tools

RandoForge is an independent project. Archipelago and its world authors, tracker and client maintainers, and the people behind [OBS Studio](https://obsproject.com/) make these workflows possible. RandoForge aims to help users find authoritative sources, credit the people who maintain them and connect the parts of a workflow under user control. Discovery, configuration and live integration each depend on the capabilities and permissions of the individual source. Any shared package or starter content would need its own distribution review.

## Local data and portability

RandoForge is designed around user-controlled libraries, settings, artwork and configuration files. Keeping source files, working revisions and recovery points distinct makes changes easier to inspect and recover from. Some reviewed export and backup workflows already exist. Broader transfer between installations remains in development.

Local-first describes where the workspace and its data are managed. Features such as a live Archipelago connection still use the network. Any public build will need its own documentation for network behavior, data handling and recovery coverage.

## How RandoForge is developed

RandoForge is **human-directed, AI-assisted, and independently developed**. AI substantially assists with research, implementation, documentation, tests, technical review and troubleshooting. ArcticJakal sets priorities, evaluates usability, tests Windows workflows hands-on and makes release decisions.

Development uses scoped automated checks, dependency review and targeted investigations, with particular attention to preserving data during updates and recovery. The scope of a test depends on the build and workflow it exercised. AI-assisted review and security scanning serve different purposes from an external human audit. This disclosure describes development. Runtime requirements and data behavior will be documented for the package users receive.

## Availability, credits and contact

RandoForge is currently in private development. Public downloads, installation and support instructions are pending. A public software license and pricing model remain undecided.

Created by **ArcticJakal**. ArcticJakal Ice is the configurable default theme. Thanks to the maintainers and communities behind Archipelago, APWorlds, trackers, randomizer tools and OBS Studio. Third-party software, data and artwork retain their own credit and licensing requirements.

For project inquiries and feedback, email [contact.arcticjakal@gmail.com](mailto:contact.arcticjakal@gmail.com) or visit the [ArcticJakal GitHub profile](https://github.com/ArcticJakal).

---

[← Back to RandoForge Ecosystem](../README.md) · [Explore RandoForge Update Manager](../RFUM/README.md)
