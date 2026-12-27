# Skills

Agent skills: reusable instructions that tell AI coding agents how to do a
specific job the way we want it done. Each skill is a folder with a `SKILL.md`
(YAML frontmatter + Markdown), compatible with Claude Code / Agent Skills.

## Skills

| Skill | What it covers |
|---|---|
| [git-workflow](skills/git-workflow/SKILL.md) | Branching from `develop`, pre-commit, small clean commit messages, pushing to open MRs, keeping pipelines green |
| [python-secure-coding](skills/python-secure-coding/SKILL.md) | Latest Python and packages, ruff, bandit, pip-audit, secure coding patterns |
| [js-ts-secure-coding](skills/js-ts-secure-coding/SKILL.md) | Latest Node LTS and packages, ESLint security rules, strict TypeScript, npm audit, secure patterns |
| [secure-dockerfiles](skills/secure-dockerfiles/SKILL.md) | Pinned latest base images, multi-stage, non-root, no secrets in layers, hadolint, Trivy |
| [container-build-scan](skills/container-build-scan/SKILL.md) | Image pipeline: hadolint, labelled build, syft SBOM, hoppr-cop scan with a severity gate, OpenSCAP STIG/CIS, sign and push |
| [ci-pipelines](skills/ci-pipelines/SKILL.md) | Standard CI stages, SHA-pinned actions, least-privilege tokens, OIDC, actionlint, zizmor |
| [terraform-security](skills/terraform-security/SKILL.md) | Latest Terraform/OpenTofu and providers, tflint, checkov, remote state, secure resource defaults |
| [go-secure-coding](skills/go-secure-coding/SKILL.md) | Latest Go and modules, golangci-lint with gosec, govulncheck, race detector, secure Go patterns |
| [rust-secure-coding](skills/rust-secure-coding/SKILL.md) | Latest Rust and crates, clippy with strict lints, cargo-audit, cargo-deny, minimal unsafe |
| [kubernetes-security](skills/kubernetes-security/SKILL.md) | Restricted pod security, pinned images, limits, least-privilege RBAC, default-deny network, kubeconform, kube-linter |
| [secrets-management](skills/secrets-management/SKILL.md) | No secrets in git, gitleaks in pre-commit and CI, runtime loading, OIDC, leaked-secret response |
| [code-review](skills/code-review/SKILL.md) | Reviewing PRs/MRs: what to check, verifying findings, severity labels, writing actionable comments |
| [clean-code](skills/clean-code/SKILL.md) | Readable code: naming, small single-purpose functions, guard clauses, explicit errors, why-comments, no dead code, safe refactoring |
| [pragmatic-coding](skills/pragmatic-coding/SKILL.md) | Smallest change that solves the real problem: YAGNI, one source of truth, tracer bullets, fail fast, debug by evidence, finish the job |
| [testing](skills/testing/SKILL.md) | Behaviour-focused tests: what and at which level to test, fakes at the edges, failing-test-first fixes, proving tests can fail, flaky-test causes, coverage, per-language commands |
| [material-design-3](skills/material-design-3/SKILL.md) | Material Design 3 UI: official library per platform (Compose, Flutter, Angular, web), theme from a seed colour, colour roles and surface tiers, type/shape/elevation/motion tokens, window size classes, component choice, accessibility checks |

Browse them at **https://kelleyblackmore.github.io/Skills/**.

**One-click install:** the [Agent Skills extension](extensions/vscode/README.md) for VS Code,
Cursor and Windsurf adds a skill to the open project (or your home folder) from a sidebar.

## Layout

```
skills/
  <skill-name>/
    SKILL.md          # required: frontmatter (name, description) + instructions
    references/       # optional: longer docs the skill links to
    scripts/          # optional: helper scripts the skill runs
templates/SKILL.md    # starting point for a new skill
scripts/              # repo tooling (validation, site build)
site/                 # GitHub Pages template, styles, intro
extensions/vscode/    # Agent Skills extension for VS Code, Cursor, Windsurf
```

## Using the skills

Copy each skill folder (`SKILL.md` plus any `scripts/`, `references/`, and
`assets/`) into a directory the harness reads. After you update this repo,
copy again so the installed skills match.

Clone once:

```bash
git clone https://github.com/kelleyblackmore/Skills ~/src/skills
```

On Windows, the same clone is `git clone https://github.com/kelleyblackmore/Skills $HOME\src\skills`.

### Where each harness reads skills

| Harness | User (every project) | Project |
|---|---|---|
| Shared / cross-agent | `~/.agents/skills` | `.agents/skills` |
| Grok Build Agents Window, editor, legacy CLI | `~/.cursor/skills`, `~/.agents/skills` | `.cursor/skills`, `.agents/skills` |
| Grok Build Terminal UI | `~/.grok/skills`, `~/.agents/skills` | `.grok/skills` |
| Claude Code | `~/.claude/skills` | `.claude/skills` |
| GitHub Copilot | `~/.copilot/skills`, `~/.agents/skills` | `.github/skills`, `.agents/skills`, `.claude/skills` |
| Codex | `~/.agents/skills` (legacy: `~/.codex/skills`) | `.agents/skills` |
| Gemini CLI | `~/.gemini/skills`, `~/.agents/skills` | `.gemini/skills`, `.agents/skills` |
| OpenCode | `~/.config/opencode/skills`, `~/.agents/skills` | `.opencode/skills`, `.agents/skills` |
| Windsurf | `~/.codeium/windsurf/skills`, `~/.agents/skills` | `.windsurf/skills`, `.agents/skills` |

Grok Build also loads `~/.claude/skills` and `~/.codex/skills` for compatibility.
Grok Build's built-in skills live in `~/.cursor/skills-cursor`.

`~/.agents/skills` is the shared user folder for Grok Build, Codex, Copilot,
Gemini CLI, OpenCode, and Windsurf. Claude Code reads `~/.claude/skills`.

### Install every skill for your user account

Pick the destination for the harness you use, then copy every skill folder into
it. Repeat for each destination you need.

```bash
dest=~/.claude/skills          # change this per harness; see the table above
mkdir -p "$dest"
for skill in ~/src/skills/skills/*/; do
  name=$(basename "$skill")
  rm -rf "$dest/$name"
  cp -R "$skill" "$dest/$name"
done
```

Windows PowerShell:

```powershell
$src = "$HOME\src\skills\skills"
$dest = "$HOME\.claude\skills"   # change this per harness; see the table above
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Get-ChildItem $src -Directory | ForEach-Object {
  $target = Join-Path $dest $_.Name
  if (Test-Path $target) { Remove-Item $target -Recurse -Force }
  Copy-Item $_.FullName $target -Recurse -Force
}
```

To cover every harness in the table in one pass, use these destinations:

```bash
for dest in \
  ~/.agents/skills \
  ~/.cursor/skills \
  ~/.grok/skills \
  ~/.claude/skills \
  ~/.copilot/skills \
  ~/.codex/skills \
  ~/.gemini/skills \
  ~/.config/opencode/skills \
  ~/.codeium/windsurf/skills
do
  mkdir -p "$dest"
  for skill in ~/src/skills/skills/*/; do
    name=$(basename "$skill")
    rm -rf "$dest/$name"
    cp -R "$skill" "$dest/$name"
  done
done
```

```powershell
$src = "$HOME\src\skills\skills"
$dests = @(
  "$HOME\.agents\skills",
  "$HOME\.cursor\skills",
  "$HOME\.grok\skills",
  "$HOME\.claude\skills",
  "$HOME\.copilot\skills",
  "$HOME\.codex\skills",
  "$HOME\.gemini\skills",
  "$HOME\.config\opencode\skills",
  "$HOME\.codeium\windsurf\skills"
)
foreach ($dest in $dests) {
  New-Item -ItemType Directory -Force -Path $dest | Out-Null
  Get-ChildItem $src -Directory | ForEach-Object {
    $target = Join-Path $dest $_.Name
    if (Test-Path $target) { Remove-Item $target -Recurse -Force }
    Copy-Item $_.FullName $target -Recurse -Force
  }
}
```

### Per harness

**Grok Build.** Copy into `~/.agents/skills` for both the Agents Window and the
Terminal UI. Also copy into `~/.cursor/skills` for the Agents Window, editor,
and legacy CLI, and into `~/.grok/skills` for the Terminal UI. Start a new chat,
or reload the window, so Grok Build picks the skills up. Cloud Agents see
personal skills after you turn on **Sync Skills for Cloud Agents** in
Settings → Agents; that sync uses `~/.cursor/skills`.

**Claude Code.** Copy into `~/.claude/skills`. For one project, copy into that
project's `.claude/skills/`. Claude desktop and claude.ai: use **Download ZIP**
on a skill's page on the [skills site](https://kelleyblackmore.github.io/Skills/),
then upload it under Skills in Claude's settings.

**GitHub Copilot.** Copy into `~/.copilot/skills` or `~/.agents/skills`. For one
project, copy into `.github/skills/`, `.agents/skills/`, or `.claude/skills/`.

**Codex.** Copy into `~/.agents/skills`. Codex still reads the legacy
`~/.codex/skills` folder as well. For one project, copy into `.agents/skills/`.

**Gemini CLI.** Copy into `~/.gemini/skills` or `~/.agents/skills`. For one
project, copy into `.gemini/skills/` or `.agents/skills/`. You can also run
`gemini skills install` against this repo, or `/skills link` a local skill
folder. Check with `/skills list`.

**OpenCode.** Copy into `~/.config/opencode/skills` or `~/.agents/skills`. For
one project, copy into `.opencode/skills/` or `.agents/skills/`.

**Windsurf.** Copy into `~/.codeium/windsurf/skills` or `~/.agents/skills`. For
one project, copy into `.windsurf/skills/` or `.agents/skills/`.

### One skill, or one project

Copy a single folder when you only want that skill:

```bash
mkdir -p ~/.claude/skills
cp -R ~/src/skills/skills/git-workflow ~/.claude/skills/git-workflow
```

For a project, copy into that project's harness folder from the table (for
example `.claude/skills/` or `.agents/skills/`) and commit it so teammates and
cloud agents get it too.

A symlink from the clone also works on tools that follow links, and then
`git pull` in `~/src/skills` updates the skill:

```bash
mkdir -p ~/.claude/skills
ln -s ~/src/skills/skills/git-workflow ~/.claude/skills/git-workflow
```

On Windows, use a directory junction if you prefer a link:
`New-Item -ItemType Junction -Path "$HOME\.claude\skills\git-workflow" -Target "$HOME\src\skills\skills\git-workflow"`.

## Adding a skill

1. `cp -r templates skills/<skill-name>` and edit `SKILL.md`.
   `name` must match the folder name (lowercase, hyphens).
2. Write the `description` around *when* to use the skill; that's what agents
   match on.
3. Add the skill to the table above.
4. `pre-commit run --all-files` must pass.

## Development

```bash
pip install pre-commit
pre-commit install   # installs pre-commit and commit-msg hooks
```

Work happens on `develop` (or branches off it); MRs target `develop`.
CI runs pre-commit and checks commit messages on every PR.

## Site

The GitHub Pages site is generated from `skills/` by `scripts/build_site.py`
and deployed by `.github/workflows/pages.yml` on every push to `develop`.
Alongside the pages it publishes:

- `skills.json`: an index of every skill with each file's path, size and SHA-256
  (what the extension reads)
- `raw/<skill>/<file>`: the skill files themselves
- `zips/<skill>.zip`: one ZIP per skill, ready to upload to Claude desktop / claude.ai

```bash
pip install -r requirements-site.txt
python3 scripts/build_site.py
python3 -m http.server -d _site
```
