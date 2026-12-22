# Self-hosted Git, mirrors, wikis and CI

> **Optional module.** Use it if your source of truth is a self-hosted Git server mirrored to a public forge. Delete it otherwise.

## Pushing to the self-hosted server

### Push to self-hosted Git — always via SSH

Non-standard SSH port common on self-hosted instances — always check. URL format:

```
ssh://git@<your-git-host>:<port>/<username>/<repo>.git
```

Configure the remote:

```bash
git remote set-url origin ssh://git@<your-git-host>:<port>/<username>/<repo>.git
```

SSH keys on the workstation must be pre-authorized on the instance.
**Never use HTTPS for git push to a self-hosted instance**: CLI HTTPS auth is often not configured.

### Self-hosted Git API (REST)

Store the API token in a local file outside the repository.
Never embed the token value in a URL or shell argument.
Pass it only via header:

```bash
curl -H "Authorization: Bearer $(cat /path/to/.token | tr -d '\n')" \
     https://<your-git-host>/api/v1/...
```

## Wikis on several platforms

> Applies to any project hosted on a self-hosted Git instance with a push mirror to GitHub.

Wiki repos are **independent git repositories**, separate from the code repo.
Push mirrors (code repo) do **not** cover the wiki repos.
Both wikis must be pushed independently on every documentation update.

### Repository URLs

```
Self-hosted wiki  :  ssh://git@<your-git-host>:<port>/<username>/<repo>.wiki.git  (branch: <default-branch>, see below)
GitHub wiki       :  https://github.com/<github-user>/<repo>.wiki.git             (branch: master)
```

**Never hard-code the self-hosted wiki branch.** The Gitea wiki UI reads only the repository's default
branch (HEAD), whatever it is — it depends on the instance's `DEFAULT_BRANCH` when the wiki repo was
created, and it can change over time. Pushing to another branch silently creates an orphan branch that
the UI never shows. Always check before pushing:

```bash
git ls-remote --symref ssh://git@<your-git-host>:<port>/<username>/<repo>.wiki.git HEAD
# → ref: refs/heads/<default-branch>
```

GitHub wikis, on the other hand, stay on `master`, even when the code repo moved to `main`.

### Initial setup

```bash
# Clone from self-hosted Git
git clone ssh://git@<your-git-host>:<port>/<username>/<repo>.wiki.git wiki-<repo>/
cd wiki-<repo>/

# Add GitHub remote (credential store provides the token automatically)
git remote add github https://github.com/<github-user>/<repo>.wiki.git

# Push both
git push origin <default-branch>
git push github master --force   # --force only if GitHub had an init placeholder page
```

> **GitHub prerequisite:** the GitHub wiki repo does not exist until a first page is created
> via the UI (`github.com/<user>/<repo>/wiki` → "Create the first page"). Do this before the first push.

### Ongoing updates

```bash
cd wiki-<repo>/
# … edit .md files …
git add -A && git commit -m "docs: <description>"
git push origin <default-branch>   # self-hosted Git
git push github master   # GitHub
```

### README links

Use **dual links** — each platform points to its own wiki:

```markdown
Documentation: [Gitea](https://<your-git-host>/<username>/<repo>/wiki) · [GitHub](https://github.com/<github-user>/<repo>/wiki)

| Page | Self-hosted | GitHub |
|------|-------------|--------|
| Architecture | [↗](https://<your-git-host>/<username>/<repo>/wiki/Architecture) | [↗](https://github.com/<github-user>/<repo>/wiki/Architecture) |
```

Never use a single link that only resolves correctly on one platform.

## CI: self-hosted Git → push mirror → GitHub Actions

> Reusable template for any project hosted on a self-hosted Gitea instance
> (no local CI runner), with automated builds via free GitHub Actions runners.

### Architecture

```
Local development
       ↓  git push / git push origin <tag>
  Self-hosted Gitea (private)   ← source of truth, no runner
       ↓  automatic push mirror
  GitHub (public or private)    ← passive mirror
       ↓  tag v*.*.*
  GitHub Actions                ← CI/CD, build, release
```

### Configuring the push mirror in Gitea

Gitea → Settings → Repository → **Push Mirrors**:
- Mirror URL: `https://github.com/USER/REPO.git`
- Credentials: GitHub token with `repo` scope
- Sync: immediate on every push

All commits, branches, and tags pushed to Gitea are automatically replicated to GitHub.
Never push directly to GitHub — the self-hosted instance is the source of truth.

### Reference GitHub Actions workflow

```yaml
name: Release

on:
  push:
    tags:
      - 'v*.*.*'

jobs:
  build:
    # Guard clause: only run on GitHub, not on Gitea
    # (safety net if self-hosted Gitea gains a runner later)
    if: github.server_url == 'https://github.com'
    runs-on: ubuntu-latest
    permissions:
      contents: write   # required to create a GitHub Release

    steps:
      - uses: actions/checkout@v4
      # … project-specific build steps …
      - name: Create GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          files: dist/*
```

**Key points:**
- Trigger `push.tags: ['v*.*.*']` — intentional builds, not on every commit.
- Guard `if: github.server_url == 'https://github.com'` — safe if architecture evolves.
- `permissions: contents: write` — required for `action-gh-release`.
- Secrets (keystores, tokens): stored in GitHub → Settings → Secrets, never in the repo.

### Automated changelog generation

Extracts `feat:` and `fix:` commits between the previous tag and HEAD:

```bash
PREV_TAG=$(git tag --sort=-version:refname | grep -v "^${{ github.ref_name }}$" | head -1)

FEATS=$(git log "${PREV_TAG}..HEAD" --pretty=format:"%s" --no-merges \
  | grep -E "^feat(\([^)]+\))?: " \
  | sed -E 's/^feat(\([^)]+\))?: //' \
  | sed 's/^/- /')

FIXES=$(git log "${PREV_TAG}..HEAD" --pretty=format:"%s" --no-merges \
  | grep -E "^fix(\([^)]+\))?: " \
  | sed -E 's/^fix(\([^)]+\))?: //' \
  | sed 's/^/- /')
```

Requires commit messages following [Conventional Commits](https://www.conventionalcommits.org/).

### Release workflow

```bash
# Normal development
git commit -m "feat(scope): description"
git push                        # mirrored to GitHub automatically

# Trigger a release
git tag v1.x.y
git push origin v1.x.y          # tag mirrored → Actions triggered → Release created
```

### Build sequencing — hard rule

**One build at a time.** Never push a tag (or any other CI trigger) while a previous
build is still running.

- After each `git push origin vX.Y.Z`: wait for explicit confirmation that the build
  passed before tagging again.
- If multiple commits are ready: push them to `main` without a tag, then tag only
  when the time comes.
- Never batch-push tags that each trigger independent CI builds.

Rationale: concurrent builds waste runner minutes, produce race conditions on release
asset uploads, and make it harder to bisect which tag introduced a regression.
