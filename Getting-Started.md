# Getting started

1. Create a repository from the template.
2. Settings → Pages → Source: **GitHub Actions**. The pipeline publishes the APT repository of your packages there.
3. Add the secret `PIPELINE_PAT` (repository or organisation level): a fine-grained personal access token restricted to your repositories, with repository permissions **Secrets** (read and write) and **Actions** (read and write). It writes the generated repository secrets and dispatches pipelines across repositories. Pushing images and packages uses the job's own token, no PAT.
4. Run the `Full Pipeline` workflow. The first run generates the APT signing keys and the Secure Boot material, stores them as repository secrets, and restarts itself.
5. Replace `example-package` and `src/overlay/usr/share/example-overlay` with your own content and adapt [Boot-Tests](Boot-Tests).

Results: images at `ghcr.io/<owner>/<repo>`, packages at `https://<owner>.github.io/<repo>`.

Why a PAT at all: the job token cannot write repository secrets and cannot start a workflow in another repository. Without `PIPELINE_PAT` the pipeline still builds and pushes with the keys that already exist, but cannot generate missing ones.
