# Changelog

## v0.9.0 — 2026-12-12

### Changed

- `skills/sdlc-kit` mirrors cskwork/sdlc-kit v3.24.21. Its Codex engine now defaults to GPT-6.3 Astra on the default service tier, not GPT-6.2 Sol on Fast.
- `skills/db-intelligence` comes from cskwork/skills and has a shorter read-first description.
- `AGENTS.md` follows the operating contract in THE-SYSTEM-PROMPT.

### Added

- `.github/workflows/sync-sdlc-kit.yml` keeps `skills/sdlc-kit` in step with cskwork/sdlc-kit `main` every day at 06:27 KST, and on manual dispatch.

## v0.8.0 — 2026-10-12

### Added

- Load [cskwork/skills](https://github.com/cskwork/skills) as a Pi git package instead of vendoring its skills. `call-agent`, `gpt-image-2`, `handoff`, `impeccable`, `improve-codebase-architecture`, `wait-what`, and `writing-for-agents` leave `skills/` (their copies here dated from August), and Pi now also gets `bughunt`, `image-first-ui`, `quality-loop`, `simless`, `swiftui-pro`, `diagram-design`, `mobile-ui-ux`, `motion-graphics`, `jk`, `prototype`, `retro`, `sql-walkthrough`, `verify-app`, and `ponytail`. `db-intelligence` and the `sdlc-kit` mirror still load from `skills/`; the package filter excludes the package's copies.
- Connect Hindsight memory to Pi with the `git:github.com/cskwork/pi-hindsight-memory` package, which loads Hindsight's official Pi adapter (`~/.hindsight/coding-agents/dist/pi.js`): recall is injected before each turn, each turn is retained after it, and the `hindsight_*` tools are registered, in the same memory Claude Code and Codex use. The adapter installs its `hindsight-coding-agent` skill into `skills/`, which is now gitignored. This replaces the MCP-only registration from the first pass.
- On macOS, `install.sh` loads a launchd watcher, `scripts/sync-live-config.sh`, that copies valid live `settings.json` and `~/.pi/acp.json` changes into the checkout and restores the symlinks Pi replaces during atomic writes.
- Add `npm:billion-context-pi` for context compression. `acp.json` turns its delegate off, and pi-subagents agents receive the ACP tools.
- `browser-qa` gains a collaborative mode (`reference/collaborative-qa.md`): the user drives the screen while the agent observes, compares, and keeps one Markdown report.
- `scripts/sync-sdlc-kit-mirror.sh` pushes `skills/sdlc-kit` when the kit clone moves.
- Add `scripts/check-removed-fields.sh`. The installers and check-docs CI run it against `settings.json` and the profiles and fail while any override still has `fallbackModels`; pass a project's `.pi/settings.json` to check that file before opening Pi there.

### Changed

- The default model is `openai-codex/gpt-6.1-sol` at `high` with Fast mode, replacing `auto/jev`; `extensions/sol-fast.ts` is registered in `settings.json`. UI, frontend, documents, architecture, and hard debugging use Opus 5.5 at `medium`. The pi-jev-router package stays installed.
- The sdlc-kit mirror moves from v0.6.1 to v2.1.0: four phases (intent → plan → build → evidence) with scored, routed evidence.
- Humanizer is now the default prose-editing skill. The `unslop` skill is retired and archived under `archive/deprecated-packs/20260922/`; remove any `unslop` symlinks in `~/.agents/skills`, `~/.claude/skills`, and `~/.codex/skills`. The upstream Humanizer package and writing policy ship with the normal skills install.
- Refresh vendored skills to their upstream HEADs: Matt Pocock's `code-review`, `diagnosing-bugs`, `domain-modeling`, `grilling`, `implement`, `research`, `tdd`, and `teach` (`49dd158`), `api-and-interface-design` (`1be8e34`), `agent-browser` (`d957091`, drops the references and templates upstream removed in April), `ego-browser` 2.0.0 (`dca7003`), and Humanizer 3.1.0 (`225a6f3`, now only `SKILL.md` and `LICENSE`).
- `agent-browser` keeps only its upstream `SKILL.md`; its CLI serves the instructions that match the installed version.
- Keep live-only settings: `npm:@duarteocarmo/pi-jumper`, `powerline.welcome: false`, and the `pi-background-tasks` extension filter.
- `AGENTS.md` follows the THE-SYSTEM-PROMPT v0.11.2 operating contract.
- A DRY/KISS pass trims wording in `browser-qa`, `find-skills`, `pi-settings`, `sync-agent-prompt`, and `verify`.
- `.sync-public` keeps `models.json` public-owned: the private copy has providers that read keys from local token scripts, and the public copy omits them.

### Fixed

- Default `PI_BG_FEATURES` to `process,delegate,fusion,attested` in both env loaders. pi-background-tasks 2.6.2's `attribution` feature replaces Pi's Anthropic provider and loops forever on transcript system messages under Pi 0.86+, so every Claude request hung at 100% CPU. Exported values still win.
- Remove `fallbackModels` from every subagent override and profile. pi-subagents 0.68.0 (2026-09-15) dropped the field, and 0.70.1 refuses to load while it is present (`Builtin override '<name>' ... uses removed field 'fallbackModels'`). check-docs now fails if the field returns. The installers no longer scan fallback lists for provider credentials.
- Installers read object package entries (`{"source": ..., "skills": [...]}`) and install `git:` packages. Before, `install.sh` crashed on the `pi-ponytail` object entry and both installers skipped `git:` sources; `check-docs.py` crashed on the same entry.
- Exclude pi-ponytail's bundled `ponytail` skill. The shared `~/.agents/skills/ponytail` copy is newer, and the two collided at Pi startup.
- call-agent's Codex calls close stdin (`</dev/null`), which ended ~90-minute stalls, and run inside the sandbox (`--network`, `--add-dir`); `danger-full-access` needs `CODEX_ASYNC_ALLOW_FULL_ACCESS=1`. Both fixes ship in the cskwork/skills copy Pi now loads.

### Verification

- check-docs CI passed on 5ee3b80, the content of this release.
- The public sync (pi-setup-public 315093d) passed check-docs, check-launchers, and the public link check.

## v0.7.0 — 2026-08-30

### Added

- **`sync-agent-prompt` skill (the 31st).** Keeps every copy of the operating
  contract identical: live `~/.agents/AGENTS.md`, the private and public
  repos, the `prime-agent-sync` mirror, and the promptbox onboarding prompt.
  One status command, per-file newest-wins direction proven by `git log`, and
  a hard ask-before-write gate. The public copy is sanitized: private
  checkout paths become `<private>/`, pinned `keep-public` in `.sync-public`
  so sync-public.sh never overwrites it.

### Changed

- **Every Claude route now defaults to `high` thinking.** `settings.json`
  left `oracle` at `medium` and `claude-only` left 20 roles at `medium`;
  all `anthropic` routes now run `high`. `openai-codex/gpt-5.6-sol` is the
  only model allowed `medium`. The README and landing-page profile tables
  show `high` in the claude-only cleaner and qa cells.
- **README and landing-page copy rewritten.** Removed every em dash (51 on the
  landing page alone), the colon-as-connector constructions, the promotional
  words (curated, lean, friendly-by-default), and the feeling-words that named
  no mechanism. `Rails only where it matters` now says which commands are
  guarded. Bold inline-header lists end in a period and lead into new detail
  instead of restating the label.
- **Landing-page counts corrected.** The meta tag said 26 skills and 19
  packages, the hero said 29 skills. `skills/` has 30 and `settings.json` lists
  18 packages.
- **`check-docs.py` Layout regexes follow the new wording**, `agent skills` and
  `에이전트 스킬` in place of `curated skills` and `선별한 스킬`.
- **Every GLM-routed QA gate runs on GLM-5.3-Flash at max thinking.**
  `mix`, `glm-max`, `two-pack` and `four-pack` all pointed `qa` at
  `zai/glm-5.3`; they now use `zai/glm-5.3-flash`, which `models.json` already
  declares with reasoning and a `max` thinking level. QA reads a given artifact
  and checks it, so the cheaper reasoning model covers the gate. The README and
  landing-page tables also said `glm-5.3 · med` for `mix`, which the profile
  never matched.

### Fixed

- **`check-docs` failing on both repos.** The skill headers and Layout
  blocks said 30 while `skills/` had 31, and the skills tables had no
  `sync-agent-prompt` row. Headers, tables, and the landing-page counts now
  say 31.
- **`check-public-links` failing in the public repo.** The published
  `sync-agent-prompt/SKILL.md` named the private checkout paths. The public
  variant now uses the `<private>/` placeholder and a `keep-public` rule.

### Verification

All gates green on both repos before tagging: `check-docs.py`,
`check-public-links.sh` (public), `test-pi-env.sh`, `test-pi-node-heap.sh`,
`test-prune-sessions.sh`. A policy check confirms no `anthropic` route sits
below `high` in any of the seven JSON routing files.

## v0.6.0 — 2026-08-29

### Added

- **sdlc-kit is included by default.** Fresh installs now ship the complete
  runtime subset: the router, six stage skills, agent contract, roles, gates,
  templates, and project initializer. No second clone is required.

- **Portable provider-credential setup** — the installers now create
  `~/.pi-setup.env` (mode `600`) from the tracked `.env.example` and add a
  managed `pi-setup provider env` profile block that sources
  `scripts/pi-env.{sh,ps1}` before Pi starts. The live secret file lives
  outside the repository, so it cannot be committed or reach the public
  mirror. `PI_SETUP_ENV_FILE` overrides the path.
- **Install-time credential check** — the installers name every provider
  routed in `settings.json` that has no credential and print the exact
  variable to set, instead of leaving the failure to appear later as a
  per-subagent runtime warning.

### Fixed

- **No key now means no warning.** pi-subagents warns once per launch for every
  model whose provider is unregistered, and offers no setting to mute it. The
  loader now exports a placeholder value for a routed provider that has no key,
  which registers the provider and silences the warning. The wrong-credential
  path was already quiet: Pi tries the model, the call fails, and it moves to
  the next candidate. A real key always overrides the placeholder, including on
  re-source in the same shell; `PI_SETUP_NO_PLACEHOLDER=1` opts out.
- **`zai/glm-5.3-flash` fallback warning on every subagent launch** — Pi reads
  `ZAI_API_KEY`, but the key was exported as `Z_AI_API_KEY` (the name the Z.ai
  Vision MCP server uses). The `zai` provider therefore never registered, and
  all 29 `zai` routes in `settings.json` printed
  `[pi-subagents] Skipping fallback model 'zai/glm-5.3-flash' because it is
  unavailable in this environment.` The loader now mirrors the two names in
  both directions from one stored secret, so a fresh machine does not
  reproduce the warning.

### Verification

`tests/test-pi-env.sh` covers the loader, alias normalization in both
directions, exported-environment precedence, secret-file creation and
non-clobbering, both managed profile blocks, and the routed-provider warning.
It is a gate in `check-launchers` on macOS and Git Bash. Two mutations
(removing alias normalization; removing env precedence) were confirmed to fail
it.

Measured end to end in a fresh login shell with no key anywhere: `coder`, `qa`,
and `architect-glm` each exited 0 with zero stderr. With the real key present,
`architect-glm` still ran on GLM with zero stderr. Each run used an isolated
`PI_SUBAGENTS_TEMP_ROOT`, because model exclusions are per-process and leak
between back-to-back runs otherwise.

## v0.5.1 — 2026-08-28

Hardens setup and publishing while keeping Pi's model routing, shell launchers,
and public documentation reproducible across supported platforms.

### Added

- **Pi-only 8 GiB V8 launchers** for bash, zsh, Git Bash, Windows PowerShell
  5.1, and PowerShell 7. They preserve existing `NODE_OPTIONS`, resolve the
  active NVM/npm Pi executable on every call, and leave other Node processes
  unchanged.
- **Native Windows PowerShell installation** plus cross-platform launcher CI for
  argument forwarding, exit codes, profile idempotence, and heap size.
- **Provider-specific low-cost roles** — `architect-glm` and `tester-glm` keep
  GLM-5.3-Flash as their primary route while using settings-owned fallback
  chains. `pi-oracle` adds isolated ChatGPT Pro/Grok web jobs.
- **Guarded private-to-public sync** with an explicit file policy, domain leak
  checks, staged review, and public-link CI.
- **Maintenance tools and skills** — 90-day session transcript pruning with a
  reversible backup, and the vendored `api-and-interface-design` skill.

### Changed

- **GPT-first routing** — the session default is
  `openai-codex/gpt-5.6-sol` at `xhigh`; subagents use role-specific Sol/Luna
  tiers with Anthropic and Z.ai fallbacks. GLM-5.3-Flash remains registered for
  native text and image input.
- **One Bash permission authority** — `@gotgenes/pi-permission-system` now owns
  command approval without a second local prompt layer.
- **Normal work prompts less often** while recursive deletion, privilege
  escalation, disk writes, and destructive Git commands remain guarded.
- **Over-engineering is explicitly rejected** in `AGENTS.md` unless a current
  requirement justifies the abstraction, dependency, or configurability.

### Fixed

- **Recursive deletion guard bypasses** — uppercase and reordered recursive
  `rm` flags now ask for approval; commands targeting filesystem root are
  denied after the broader rule is evaluated.
- **Subagent routing CI** — GLM role files no longer pin frontmatter models, and
  both roles now have explicit `settings.json` routes and fallback chains.
- **Session backup privacy and empty-prune behavior** — transcript archives are
  mode `0600`, the sessions root survives when every old file is removed, and
  size calculation works on macOS and Linux.
- **Stale configuration documentation** — README default-model text, skill
  tables, layout counts, profile tables, and public setup links now match the
  files users actually install.
- **Git Bash launcher edge cases** — path conversion, symbolic-link emulation,
  and platform-specific profile selection are covered by regression tests.

### Verification

`check-docs`, public-link checks, recursive-permission cases, session-pruning
regressions, POSIX launchers, Git Bash, Windows PowerShell 5.1, and PowerShell 7
are release gates.

## v0.5.0 — 2026-08-27

Makes subagent model profiles actually authoritative. Every agent now follows
the loaded profile, and the profiles cover the utility agents too.

### Fixed

- **Agent frontmatter silently overrode every profile** — pi-subagents
  resolves a `.md` file's `model:` field *before* `agentOverrides`, so the 9
  agents that pinned one (`planner`, `security`, `refactorer`, `doc-writer`,
  `git-ops`, `javascript-pro`, `typescript-pro`, `reviewer`, `tester`,
  `debugger`) ignored `/subagents-load-profile` entirely. The `model:` line is
  removed from all 19 `agents/*.md`; profiles are now the single source of
  truth for routing.

### Added

- **Utility agents routed in every profile** — `planner`, `security`,
  `refactorer`, `doc-writer`, `git-ops`, `javascript-pro`, `typescript-pro`,
  and `delegate` gained entries in all 6 profiles plus `settings.json`, on a
  two-tier scheme: `planner` and `security` take the profile's deep model
  (they decide what to build), the rest take the cheap/fast one. Previously
  these agents had no override at all — no fallback chain, so a single dead
  provider failed the launch outright.
- **Frontmatter gotcha documented** — README (EN/KO) and the landing page now
  state the `model:`-beats-`agentOverrides` precedence rule, so the bug does
  not get reintroduced.

### Changed

- **`README.ko.md` profile table corrected** — the `codex-only` coder cell
  read `sol · high`; the profile has always been `luna · max`. All 24 gate
  cells re-verified against the JSON.

### Verification

`grep -l '^model:' agents/*.md` returns nothing in both repos. Every profile
resolves `planner` to its tier model (claude-only → opus-5, codex-only → sol,
mix → opus-5, glm/four/two-pack → glm-5.3, settings.json → glm-5.3-flash).
Uncovered agents remain only where a pack deliberately excludes the role.

## v0.4.0 — 2026-08-27

Routes every subagent to Z.ai's new GLM-5.3-Flash, swaps in Matt Pocock's
skill set, and makes `install.sh` Windows-tolerant.

### Changed

- **All 18 subagents now run `zai/glm-5.3-flash` at thinking `max`** —
  settings.json agentOverrides plus every agent frontmatter file. The default
  session model is untouched (`anthropic/claude-opus-5`); only delegated
  roles moved to Flash.
- **`glm-5.3-flash` registered as a custom model in `models.json`** (zai
  provider) — mirrors the built-in glm-5.3 entry: 1M context, 131072 max
  output, zai thinking format, coding-plan endpoint. pi's registry doesn't
  know the id yet; without the registration subagent preflight rejects it.
- **Skill set swap (26 skills)** — obra's systematic-debugging and
  test-driven-development replaced by Matt Pocock's `diagnosing-bugs` and
  `tdd` (MIT); added code-review, implement, research, domain-modeling,
  improve-codebase-architecture, resolving-merge-conflicts, grilling,
  wait-what, writing-for-agents, handoff, teach.
- **Landing page moved to pi-setup-public** — private repos can't serve
  GitHub Pages; `docs/` now lives only in the public replica.
- **`install.sh` cross-platform hardening** — symlink failure (Windows
  without Developer Mode) falls back to copying, and `python3` falls back to
  `python` where only the latter exists.

### Fixed

- **Agent frontmatter pinned the dead `sonnet` alias** — pi-subagents
  precedence is frontmatter > agentOverrides, so the stale pins silently
  outranked settings and broke launches with "Unknown subagent model".
  Frontmatter now pins `zai/glm-5.3-flash` directly.

### Verification

- Fresh `pi -p` run: `reviewer` subagent returned `SUB-FLASH-OK` on
  flash/max; direct `--model zai/glm-5.3-flash --thinking max` runs clean
  with no custom-model warning.

## v0.3.0 — 2026-08-26

Swaps pi's memory for the first-party `pi-memory` extension, stops forcing a
skill on every turn, and puts the memory backup on a daily schedule.

### Added

- **`db-intelligence` skill** — one consolidated database skill for
  PostgreSQL, MySQL, SQLite, and MongoDB: engine detection, credential-safe
  connect, schema-before-SQL, read-first writes with approval, and a domain
  evidence artifact (entity-relationship graph slice + ubiquitous language +
  data shapes). Per-engine references under `reference/`; private per-project
  routing lives in gitignored `reference/domain/` packs.
- **Six-pack Wave 0 — parallel explore fanout** — before specification, the
  parent fetches Jira requirements (atlassian-cli) while read-only DAG nodes
  run in parallel: code graph (scout), DB evidence (scout + db-intelligence),
  browser as-is (qa). Artifacts `01`–`04` become the edges the spec must cite;
  a merge gate requires the code/entity/UI graphs to agree.
- **`npm:pi-ponytail`** — lazy-senior-dev (YAGNI) mode; `ponytail` skill wired
  to the coder, `ponytail-review` to cleaner/refactorer. Default mode `off`.
- **`npm:pi-agent-browser-native`** — agent-browser as a native `agent_browser`
  tool; now rank 0 in browser-qa's engine cascade (CLI stays as fallback).
- **Skill wiring across all profiles** — specifier/hardender/qa get
  `db-intelligence`, sw-architect gets `api-and-interface-design`; synced
  through settings.json and all six profiles so a wholesale load strips
  nothing.

- **Pack profiles `two-pack` and `four-pack`** (`profiles/pi-subagents/`) —
  load a decided pack's gate set with `/subagents-load-profile two-pack |
  four-pack`. Both pin the `glm-max` models and keep utility agents' skill
  lists.
- **Four-pack follows upstream SwarmForge's role order** — the pipeline is now
  `specifier → coder → refactorer → sw-architect → qa`: the refactorer runs
  as the behavior-preserving cleanup gate (artifact `25-refactorer.md`),
  matching upstream's four-pack branch. The independent QA gate stays in
  every pack.
- **Daily memory backup** — the `com.cskwork.pi-memory-sync` LaunchAgent runs
  `sync-memory.sh` at 21:00 (plist checked in under `configs/`). Logs land in
  `~/Library/Logs/pi-memory-sync.*.log`.

### Changed

- **Memory is now `npm:pi-memory`** (<https://pi.dev/packages/pi-memory>),
  replacing `@samfp/pi-memory` and the `ai-memory` server wiring. Memory lives
  as plain markdown under `~/.pi/agent/memory/` — no server, no port, no
  autostart. The five facts held in the old SQLite store were migrated into
  `MEMORY.md` with their original timestamps.
- **Skill routing is no longer mandatory.** `AGENTS.md` dropped the
  "route through `using-superpowers`" directive from the routing line and from
  step 1, and the step 4 interview is now conditional on intent still being
  unclear. The router skill stays installed and model-invokable; it is simply
  not commanded every turn.
- **`sync-memory.sh` backs up the markdown store** instead of the retired
  SQLite database, and refuses to push when the remote is not private.

### Removed

- **`extensions/ai-memory-pi.ts`** — the generated ai-memory lifecycle hooks.
  The ai-memory server and its wiring for other agents are untouched.
- **`extensions/superset-hooks.ts`** — Superset lifecycle notifications.

## v0.2.0 — 2026-08-24

First tagged release. Adds real-time code feedback, retunes the subagent model
profiles against current model pricing, and makes the six-pack pipeline keep
evidence instead of bulk.

### Added

- **`pi-lens`** — real-time code feedback while the agent edits: LSP
  diagnostics, linters, formatters, type-checking, and structural rules.
  Note: it ships a git-guard that holds commit and push while findings are
  unresolved.
- **`README.ko.md`** — Korean README, kept in step with the English one.

### Changed

- **Cleaner and QA moved to `gpt-5.6-luna` in `codex-only`**, at `xhigh`
  thinking with the priority tier on. The models they replaced were dominated:
  `codex-spark` cost roughly nine times more than luna with half the context
  and no tool search, and `gpt-5.4` cost more than terra while doing less.
- **`mix` spends its Anthropic budget upstream.** `opus-5` now writes the
  spec; codex sol builds and reviews against it; glm-5.3 verifies. Three
  providers, with the cross-provider check between spec and code.
- **`claude-only` specifier raised to `high` thinking.** A vague spec is the
  one defect no later gate repairs, because every gate checks against it.
- **Codex fallback chains step down through `gpt-5.6-terra`** before `gpt-5.5`,
  which is cheaper and more capable than the model it precedes.
- **Six-pack runs now leave a reconstructable record.** Artifacts live in
  `.sixpack/<run-id>/`, numbered in pipeline order, with the directory ignored
  through `.git/info/exclude` so no tracked file changes.
- **The fix loop writes artifacts.** Each round produces a fix report and a
  targeted re-check report; accepted and declined findings are both recorded.
- **Bulk stays out of the repo.** Every gate writes screenshots, probe logs,
  and traces to `<RUN>/scratch/`, reads them, quotes the deciding lines, then
  deletes them.
- **QA must save a screenshot before reading it.** `glm-vision` hooks the read
  tool, so an in-memory capture is never described — without this, QA would
  report from page text while appearing to check the screen.
- **The run report ships with the code it describes**, in one commit, at
  `docs/changes/<run-id>.md`, written in plain language.
- **The commit step stops for the user.** The staged list and message are shown
  and approval is required; the previous wording let an agent print and
  continue.

### Fixed

- The scratch sweep in the commit step is guarded, so it no longer fails when
  gates cleaned up properly and the directory is absent.
- The README subagent table described retired models (`codex-spark`,
  `gpt-5.4`); it now shows per-gate routing that matches the profile files.
- The skills count said 10 while 12 were listed.
