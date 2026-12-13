# Lab sheet 6: Supply Chain and Measurement

Team: DJERADI Fares Abdelouahab, RECIOUI Mohammed, ROUIGHI YACINE , SACI abdelhak

Image analysed: `ghcr.io/flookizz/devops-project:e2660e1b159e1566c993cd554de6ae0e98fdca48` (Parts A and B), then `...:bef472f3397a393936d458be169099c442be694a` (Parts C and D).

## Exercise 1

**(a) The three numbers:**

| What | Command | Result |
|---|---|---|
| Everything found in the SBOM | `jq '.packages \| length' sbom.spdx.json` | 126 |
| By type | `syft scan "$IMG" -o json \| jq -r '.artifacts[].type' \| sort \| uniq -c` | 25 python, 87 deb (OS), 13 binary |
| Declared in requirements.txt | `grep -cvE '^\s*(#\|$)' requirements.txt` | 7 |

The 126 SPDX entries are the 125 packages cataloged by syft plus one root entry that describes the image itself.

**(b)** `requirements.txt` only lists the 7 packages we chose ourselves (direct dependencies). The SBOM lists everything that is physically inside the image:

- Python packages (25): our 7 direct dependencies, 15 transitive dependencies (for example `requests` brings `idna`, `urllib3`, `certifi` and `charset-normalizer`; `fastapi` brings `starlette`, `pydantic` and `opentelemetry-api`), our own `ctf-scoreboard` package, and `pip` (listed twice).
- Operating-system packages (87 deb): everything the Debian base image brings (libc, openssl, zlib, apt/dpkg, ...). We never declared them; they come from the `FROM` line of the Dockerfile.
- Binaries (13): the Python 3.12.16 interpreter and 12 "Simple Launcher" executables bundled inside pip (`pip/_vendor/distlib/*.exe`).

So 126 is much larger than 7 because of transitive Python packages and, above all, because of the OS layer.

**(c)** The `pip-audit` gate only sees the Python packages (those in `requirements.txt` and their dependencies). It cannot see the 87 operating-system packages or the binaries, because they are not Python packages and are not in the PyPI advisory database. They are only visible to an image scanner such as Grype or Trivy.

## Exercise 2

**(a)** Grype (`--only-fixed`) found 31 high and 0 critical matches (84 matches in total across all severities). They are 11 distinct CVEs, because Grype reports one match per affected package: for example, one OpenSSL CVE appears three times (libssl3t64, openssl, openssl-provider-legacy). Most come from OpenSSL 3.5.9 in the Debian base image. Trivy in lab sheet 3 found 1 high (zlib1g, CVE-2026-85091) and 0 critical. The numbers are very different, and Grype does not report zlib1g. The lab 3 Trivy run was done on an earlier build and was not repeated on this image, so the comparison is not like for like.

**(b)** Two scanners can disagree on the same image because they use different vulnerability databases (different feeds, updated at different times) and different matching logic (for example, how an OS package is matched to its source package, or how a distribution's "will not fix" status is treated). The `--only-fixed` filter also removes findings that have no fix yet, and Trivy was not run with the same filter. In our case the two scans were also run at different times on different builds.

**(c)** The SBOM is a frozen list of exactly what is in this build. When a new advisory appears months later, we can scan `sbom.spdx.json` again with the fresh vulnerability database and know within seconds whether this build is affected, without pulling or rebuilding the image.

## Exercise 3

**(a)** The successful `gh attestation verify` (exit=0) proves that:

- the attestation belongs to this exact image, identified by its digest `sha256:0954ff85a20dbbafb56c3c47e1d9e08dc1f13359f1a0281f44b22b69298e760f`;
- it was built from our repository `FLOoKiZz/devops-project`;
- it was built by our workflow `.github/workflows/ci.yml@refs/heads/main`, on a GitHub-hosted runner;
- it was built from commit `bef472f3397a393936d458be169099c442be694a` (the merge commit of PR #14), which is also the image tag; the workflow runs on a push to `main`;
- the statement is a SLSA provenance (`https://slsa.dev/provenance/v1`) signed with a certificate issued for the GitHub Actions OIDC issuer (`https://token.actions.githubusercontent.com`), so anyone can check it.

The same command on `nginx:latest` fails with exit=1 (HTTP 404): there is no attestation for that image coming from our repository.

**(b)** It does not prove that the image is safe. It only proves where the image comes from and how it was built. The image can still contain vulnerabilities (see Exercise 2), or bugs and malicious code that were in the source at that commit.

**(c)** The permission `id-token: write` lets the job ask GitHub for a short-lived OIDC identity token for this run. The token is signed by GitHub and states which repository, workflow, branch and commit the run belongs to. Sigstore's Fulcio exchanges it for a certificate that is valid for only a few minutes, tied to a temporary key pair created during the run. The job signs the statement with that temporary key, and the key is discarded afterwards. Since the identity comes from the run itself and nothing is reused, there is no long-lived private key to store, rotate or leak.

## Exercise 4

**(a)** A tag (`:<sha>` or `:latest`) is a mutable name: anyone who can push to the registry (or an attacker with a stolen token) can make the same tag point to different content tomorrow. A digest (`@sha256:...`) is the hash of the image content itself, and different content gives a different hash. So the image we deploy is guaranteed to be byte for byte the image that was scanned and attested. We checked this: `docker inspect` gave the same digest (`sha256:0954ff85...`) that `gh attestation verify` loaded.

**(b)** We keep the manifest readable by putting the human-readable information next to the hash. In `k8s/deployment.yaml` the `image:` line is pinned by digest, and the comment above it records the commit, the branch and that the image was attested:

```yaml
# built from bef472f3397a393936d458be169099c442be694a on main (PR #14), attested by ci.yml
image: ghcr.io/flookizz/devops-project@sha256:0954ff85a20dbbafb56c3c47e1d9e08dc1f13359f1a0281f44b22b69298e760f
```

The commit message (`deploy: pin the attested image by digest`) also says what changed. We pushed this to the `deploy` branch (commit `2f93d62`), but we did not check the rollout in the cluster from our machines.

## Exercise 5

**(a)** The four DORA numbers of our team:

| Metric | Value | Where it comes from | Assumption |
|---|---|---|---|
| Deployment frequency | 5 deploys over 8 days (4 on 2026-12-06, 1 on 2026-12-14) | `git log origin/deploy --grep='^deploy:' --format='%ad' --date=short \| sort \| uniq -c` | Each `deploy:` commit on the deploy branch is one real deployment (Argo CD syncs it). |
| Lead time for changes | 3 min 32 s, measured on one change only | PR #14 merged on `main` at 00:05:34, pinned on `deploy` (commit `2f93d62`) at 00:09:06 (`git log -1 --format='%ad' --date=iso`) | Earlier deploys were lab edits that do not map to a specific commit on `main`, so only this change could be measured. |
| Change failure rate | 1 revert / 5 deploys = 20% | `git log origin/deploy --format='%ad %s' --date=iso \| grep -E 'deploy:\|Revert'`; for comparison, CI on `main` had 2 failed / 8 runs | A `Revert` on `deploy` means the deployment it reverts failed. CI failures on `main` are not counted, because they never reached production. The one failure was the deliberate 20% error injection of the chaos lab, so this is a weak measurement. |
| Time to restore | 2 min 47 s | Bad deploy `deploy: inject 20% errors on /scoreboard` at 04:16:19, revert at 04:19:06 (both -0500) | The revert restored the service as soon as Argo CD synced it. |

The older `Revert "refactor(scoring)..."` commit (2026-10-23) is on `main` and never went through the `deploy` branch, so it is not counted.

**(b)** Time to restore cannot be measured honestly from this history. Git only shows when someone pushed the revert, not when the failure started, when it was detected, or when users were really back to normal. A failure fixed by a new commit (a forward fix) instead of a revert is invisible. We should have recorded an incident log: start time, detection time, resolution time, the deploy (commit or digest) that caused it, and how it was fixed. Change failure rate has the same weakness: failures not fixed by a revert are not counted.

**(c)** Two ways a team can deploy more often and make its software worse:

- Lowering the bar: removing or skipping tests, scans and reviews, or merging without checks. Deployments become faster and more frequent, but more bugs and vulnerabilities reach production.
- Gaming the number: splitting work into many trivial commits, or deploying empty or cosmetic changes, so that frequency goes up while real delivery does not improve (and nobody learns anything from the metric).
