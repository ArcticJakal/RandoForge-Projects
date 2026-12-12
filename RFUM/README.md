# RandoForge Update Manager

[← Ecosystem overview](../README.md) · [RandoForge](../RandoForge/README.md)

<!-- FUTURE ASSET: RFUM companion banner. Add approved artwork only; suggested location: ../assets/branding/. -->

**Created by ArcticJakal**  
A standalone companion for managing installations, updates, data protection and recovery, helping users protect their investment in RandoForge.

**Status · Private Windows development.** There is no public download. The workflows below have been exercised in private builds, with newer portability work still undergoing review.

**Documentation revision:** 1.1 (review candidate) · **Capability evidence last reviewed:** December 2, 2026  
**Accepted private manager build at review:** v1.0.2 Candidate 2.

## What RFUM does

**RandoForge Update Manager (RFUM)** helps you answer practical questions before a change to [RandoForge](../RandoForge/README.md). Which installation are you about to update? What will change? Where is the recovery copy? What would restoring it bring back?

As RandoForge evolved from a personal gameplay alert system into a broader gaming workspace, its growing libraries, configurations and multiworld records created a greater need for reliable updates, backups and recovery. RFUM developed alongside RandoForge to address those needs. RFUM has its own version and compatibility records. RandoForge focuses on preparing, organizing and enhancing gaming experiences, while RFUM focuses on application maintenance, data protection and continuity.

## What has been exercised

| Area | What the private builds demonstrate |
| --- | --- |
| **Installation and updates** | Identify the registered application, inspect compatible local update packages before applying them and verify the resulting installation. Selected Windows tests covered incremental application updates and separate manager installation and rollback. |
| **Recovery points** | Make and verify managed Smart Backup points. RFUM can reuse stored copies of identical files across points. Available restore choices depend on what the selected point contains and the target’s compatibility. |
| **Application and data recovery** | Exercised workflows include application-only rollback and separate User Data restoration. Application-only rollback returns the application files to a supported earlier version while leaving the active user data in place. A data restore can replace the selected environment’s active dataset. |
| **Independent compact archives** | Save a verified archive for one selected installation environment, including the application, registered data and artwork, and its archived manager. Supported archives have been restored into separate folders. External files and some installation history need separate coverage. |
| **Isolated testing** | Private Windows testing has exercised preparing a separate temporary environment, applying a verified test build to the daily installation’s application files, and detaching eligible temporary Testing while retaining its files on disk. |

### A typical update

1. **Review the package and target.** Confirm the intended installation and its current version. RFUM checks whether the selected package applies to that setup.
2. **Review the changes and recovery scope.** Check what the operation affects and what the available recovery point covers, particularly when artwork or working files live elsewhere.
3. **Approve the operation and read the result.** RFUM records what was checked and the outcome. After an interruption or unclear result, verify the current installation and review its history before retrying.
4. **Choose recovery by what needs to be restored.** An app problem and a dataset problem can call for different recovery scopes. The contents and compatibility of the selected recovery point determine which choices are available.

## Application previews

These are historical screenshots from real private builds, not previews of a public release. The interface may have changed since these captures.

![Update Manager Overview showing RFUM 1.0.2 and registered Primary and temporary Testing application versions](../assets/screenshots/rfum-1.0.2-candidate-2-overview.png)

*Historical application screenshot — RFUM 1.0.2 Candidate 2, isolated Windows owner testing on November 28, 2026. Overview shows the manager and the two registered application versions. Local paths and verification time were obscured.*

![Restore Preview showing Testing as source and target, with Application Only selected](../assets/screenshots/rfum-1.0.1-candidate-2-application-restore-preview.png)

*Historical application screenshot — RFUM 1.0.1 Candidate 2, isolated Windows owner testing on November 27, 2026. The preview shows the selected application-only scope before confirmation. Local path and inventory details were obscured.*

![Update Manager History tab showing archive verification, restore and temporary Testing detachment results with local dates obscured](../assets/screenshots/rfum-1.0.2-candidate-2-history.png)

*Historical application screenshot — RFUM 1.0.2 Candidate 2, Windows owner testing on November 28, 2026. Cropped to History. Local paths, recovery identifiers and timestamps were removed.*

<!--
FUTURE APPLICATION PREVIEWS — add verified current captures when ready.
**[Future graphic — RFUM companion banner, pending artwork approval.]**

**[Planned screenshot — RFUM Overview and recovery preview from an identified build, using synthetic data and showing the recovery scope before confirmation.]**
-->

## Backups, portability and update trust

A Smart Backup point belongs to the manager’s recovery store. An independent archive can be kept and verified separately. A compact archive covers the selected environment and its declared files. Other environments, the managed recovery store, external references and rebuildable runtime files can fall outside that scope. Restoring an archive and recreating the runtime are separate checks. Runtime reconstruction can require internet access.

The newer private portability candidate explores moving a complete compatible RandoForge User Data dataset into another verified installation. It replaces the selected target dataset under a reviewed recovery workflow. Selective import and merge remain future work. User Data archives can contain private material. The candidate’s transfer format is unencrypted and intended for private use.

RFUM uses file checks and package records to help establish integrity and compatibility. A matching checksum shows that the bytes match the expected file. Trust in who supplied an update requires a separate authenticated distribution process, which remains part of public release preparation.

## How RFUM is developed

RFUM is **human-directed, AI-assisted, and independently developed**. AI substantially assists research, implementation, documentation, tests, technical review and troubleshooting. ArcticJakal directs the design and usability, exercises Windows workflows hands-on and makes release decisions.

Development checks include package verification, controlled interruption scenarios, recovery tests and dependency review. Automated checks and owner walkthroughs each establish what happened in the workflows they exercised. AI-assisted review is separate from a qualified external human audit. Public runtime requirements, connectivity and data handling will be documented against the actual package.

## Availability and contact

RFUM is in private development. Current priorities include clearer recovery and storage information, protected portability and a more readable Windows interface. Public installation instructions, supported configurations, update delivery, support, licensing and pricing remain pending.

RFUM is created by **ArcticJakal** as a companion to **RandoForge — Multiworld Studio**. For project inquiries and feedback, email [contact.arcticjakal@gmail.com](mailto:contact.arcticjakal@gmail.com) or visit the [ArcticJakal GitHub profile](https://github.com/ArcticJakal).

---

[← Back to RandoForge Ecosystem](../README.md) · [Explore RandoForge](../RandoForge/README.md)
