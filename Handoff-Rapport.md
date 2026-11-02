# Handoff — Rapport

The report of the group of work this template belongs to is kept in the DaemonCores-CI wiki (`Handoff-Rapport.md`): one report per group, never moved. This page records what concerns the template.

| Demand | State | Proof |
|---|---|---|
| Template repository skeleton (bare debian-bootc structure, example package, commented Containerfile) | IN-PROGRESS | Folder prepared; owner reviews the structure before any repository is created. |
| Implicit product APT repository | DONE-UNVERIFIED | `Containerfile.base` written; not yet built by the pipeline. |
| Lint, tests and community-health files in the template | DONE-UNVERIFIED | `make check-yaml check-shared` pass locally; hadolint not run. |
| Wiki explaining each YAML file | DONE-UNVERIFIED | This wiki. |

| P-707 | 2026-11-02 | DEMAND | Template with lint, tests and community-health files; wiki as sibling folder. | DONE-UNVERIFIED | Lint green on `f39b152`; image build pending the pipeline run. |
| P-708 | 2026-11-02 | DEMAND | Create the template repository and wiki. | DONE-PROVEN (repository and wiki pushed) | - |
| P-709 | 2026-11-02 | DEMAND | Shareable `.claude` for the template. | DONE-PROVEN (commit `d59486d`, hook tested) | - |
| P-710 | 2026-11-02 | DEMAND | Make the template lint pass. | DONE-PROVEN (Lint green on `f39b152`) | - |
| P-711 | 2026-11-02 | DEMAND | Desktop flavour. | DROPPED-BY-OWNER (postponed) | - |
| P-714 | 2026-11-02 | DEMAND | Rename to debian-bootc-template. | DONE-PROVEN (remote renamed, fetch OK) | Old ghcr package deleted by the owner. |
