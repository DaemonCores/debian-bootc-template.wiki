# Handoff — decisions

- 2026-11-02 (P-707): the template ships lint, tests and the GitHub community-health files, because they make a template repository credible and discoverable. Contact details are not hard-coded: private vulnerability reporting is the channel.
- 2026-11-02 (P-707): explanations of the YAML files live in this wiki, not in extra READMEs, like every other repository.
- 2026-11-02 (P-707): every `.md` of the repository carries the DaemonCores header and footer, as in the other repositories.
- 2026-11-02 (P-704): the product APT repository is configured by `Containerfile.base` from CI-derived build arguments; no URL or key hash is written in the repository.
- 2026-11-02 (P-704/P-705): a single fine-grained secret `PIPELINE_PAT` (Secrets and Actions read/write); image and package pushes use the job token.
- 2026-11-02 (P-707): the template is prepared as a plain folder first, and the repository is created only after the owner validates the structure.
- 2026-11-02 (P-708): repository and wiki created on the owner's explicit order, conditional on the Pages URL case check; a shareable `.claude` waited for the owner's opinion.
- 2026-11-02 (P-709): shareable `.claude` approved: generic, opt-in, no personal rule, no host or path.
- 2026-11-02 (P-710): hadolint DL3007 is ignored only on the `FROM ...:latest` line of `Containerfile.base`: the image follows the published base and its digest is part of the content hash. The template `Lint` workflow gets `workflow_dispatch` so it can be run by hand.
- 2026-11-02 (P-711): the desktop flavour is postponed by the owner; the template is considered ready.
- 2026-11-02 (P-714): the repository is renamed `debian-bootc-template` for discoverability: search matches the words people type; the DaemonCores brand stays in the organisation, description, topics, header and footer. The old `daemoncores-template` ghcr package is deleted by the owner and the next pipeline run publishes the new one.
