# Student setup

1. Fork `Shibil-Basith/kubernetes-demo` into your GitHub account.
2. Copy `build-scan-push.yml` to `.github/workflows/build-scan-push.yml` in your fork.
3. Edit only the marked **STUDENT SETTINGS** section at the top:
   - Set `DOCKERHUB_USERNAME` to your Docker Hub username.
   - Keep `REPOSITORY: ${{ github.repository }}` to automatically use your fork. If you replace it with a literal, use `your-github-name/kubernetes-demo`, without an HTTPS URL or `.git` suffix.
   - Change `branches: [main]` if you use another branch.
   - The three application folders, Docker Hub image names and deployment paths are already mapped for this repository. If you rename folders, update both `paths` and `APPLICATIONS` here.
4. Create the Docker Hub repositories `shoplite-admin`, `shoplite-frontend`, and `shoplite-backend` in your account. Use public repositories for a classroom cluster to pull without an image pull secret.
5. In your fork, go to **Settings → Secrets and variables → Actions → New repository secret**. Create `DOCKERHUB_TOKEN` with a Docker Hub access token that has read/write permission for these images. The top setting `DOCKERHUB_TOKEN_SECRET` is the secret's name, not the token value. Never paste credentials into the workflow.
6. `GITHUB_TOKEN` is provided automatically. The workflow requests `contents: write` so it can commit the deployment updates. Repository or organization policies must allow this permission, and branch protection must allow this bot to push. If your policy requires a separate credential, add an Actions secret with a suitable repository token and change `GITHUB_TOKEN_SECRET` at the top to its name. A different token does not automatically bypass branch rules.
7. Enable GitHub Actions in your fork if prompted. Open **Actions → Build, scan, push and update Kubernetes → Run workflow** on your application branch for the first run. This builds all three images. Adding the workflow alone does not trigger an automatic build.

## What students will see

For example, pushing a change to `admin/index.html` on `main` performs:

1. Build `YOUR_USERNAME/shoplite-admin:sha-COMMIT-RUN-ATTEMPT` using `admin/Dockerfile`.
2. Scan the locally built image with Trivy.
3. Log in and push the scanned image to Docker Hub.
4. Change only the `image:` line in `kubernetes/admin-deployment.yaml`.
5. Commit and push that manifest change to the same branch.

Frontend and backend changes follow the same mapping. A push that changes several application folders processes all of them. All changed images must pass scanning before any are pushed, and all pushes must succeed before manifests are updated. A failed scan leaves Kubernetes manifests unchanged. Partial Docker Hub uploads can remain if a later push fails.

The default scan policy blocks images with HIGH or CRITICAL vulnerabilities, including those without an available fix. Update vulnerable dependencies/base images and rerun. For a classroom exercise that should report findings without blocking on them, set `SCAN_EXIT_CODE: '0'` at the top. Scanner execution errors still fail the workflow.

Image tags include the full source commit SHA, workflow run ID and attempt, so every build uses a distinct tag. Rerunning an old workflow after newer changes to the same application is rejected during manifest updating; run the latest workflow for that application instead. Concurrent Git pushes are retried up to three times.

Changes only under `kubernetes/` do not trigger a build. The bot's manifest commit therefore does not create a build loop. The workflow currently expects exactly one `image:` field in each of these three deployment files and fails if that assumption changes.

## Scope and validation

This workflow updates the Git manifests; it does not run `kubectl apply` or deploy to a cluster. Apply the manifests yourself or let an existing GitOps controller sync them. The MySQL image is unchanged.

Validated locally: YAML parsing, Bash syntax, change detection across single/multiple application changes and multiple commits, deleted files, Kubernetes-only changes, first pushes, missing base commits, manual runs, scanner failure using command stubs, and image-only manifest commits to a local Git remote. Stale source updates were rejected. Real Docker builds, vulnerability database access, Docker Hub authentication/uploads, and GitHub-hosted execution require the student's configured accounts and were not run here.

References: [repository](https://github.com/Shibil-Basith/kubernetes-demo), [GitHub workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), [Trivy installer](https://github.com/aquasecurity/setup-trivy), [Trivy image scanning](https://trivy.dev/latest/docs/target/container_image/).
