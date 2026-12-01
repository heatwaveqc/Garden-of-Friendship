# Garden-of-Friendship — agent bootstrap and local contract

Shared repository: heatwaveqc/Tyr-Development-Standards
Revision: 501e4bb84f58e98f06f31a971c114a20c68111f4
Profile: Minecraft

Before mutations retrieve [shared core](https://github.com/heatwaveqc/Tyr-Development-Standards/blob/501e4bb84f58e98f06f31a971c114a20c68111f4/AGENTS.md), applicable routes and Minecraft profile at the exact revision. Follow shared adoption, engineering, work-management, branch lifecycle, integration and QA rules. If unavailable, stop affected mutations and report. Upgrade the pin only via reviewed PR.

## Local contract
- Purpose: Standalone Garden of Friendship mod; survey current source and shared service needs before migration. Pack-specific configuration remains in packs.
- State: historical source import merged in #3; this repository is the standalone development destination. Installed TMM source and existing donor workstreams remain authoritative until reviewed cutover; no release implied.
- Design: approved decisions in linked GitHub issues and reviewed docs; distinguish proposals. Preserve donor history, licenses, tests, IDs, save compatibility and provenance. No duplicate active implementations.
- Writers: one writer per coherent workstream; Tyr Dev ecosystem integration manager has full integration authority over this repository (owner delegation 2026-12-01), subject to shared review, check and preservation requirements. Existing donor authority and release gates remain unchanged. Search live work in donor and destination before starting.
- Branches: main is the only permanent branch initially; temporary issue-linked PR branches from main. Initial empty-repo governance commit is bootstrap only. No force pushes or unapproved retirement.
- Checks: owner-authorized standalone CI on pull requests and main (Java 21, Gradle 9.2.1, check jar); require exact prospective merge evidence and passing nonempty JUnit. CI records source/tree and JAR hashes; no binary publication. Do not claim gameplay acceptance.
- Runtime/release: no full Minecraft boot, full pack assembly, launcher packaging, publishing or dependency cutover without applicable explicit authorization. Packs consume immutable reviewed versioned artifacts, not floating branches. No secrets in source.
- Work ledger: GitHub issues and linked PRs, using pinned status vocabulary. Label administration must be verified; use exact textual statuses as fallback. Source import #1 completed. Standalone CI adoption #4; owner-approved release tooling adoption #6. Rehearsal is read-only; draft staging requires separate rights review, repository enablement and owner exact-version dispatch (direct or via pinned owner-only shared bridge on console #9; fresh explicit chat authorization per stage request, one-use receipts, no automatic retry). Owner manually publishes only after applicable QA/approval; Bridge adoption and first standalone release pilot tracked in #8; no other new automation or exceptions authorized.
- Dependency direction: standards govern; library never depends on products; products may depend on approved library artifacts; packs own integration and pack-specific data. Any shared extraction needs demonstrated consumers, narrow contracts, regression evidence and reviewed migration.

Minecraft target for initial migration investigation: 1.21.1 NeoForge; verify exact loader, mappings, Java and dependency versions from donor before selecting build configuration.
