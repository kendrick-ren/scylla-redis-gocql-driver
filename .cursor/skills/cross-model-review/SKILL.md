---
name: cross-model-review
version: "2.2"
description: >
  Multi-model ensemble review for production code. Runs three parallel
  reasoning lenses (Opus: architecture, GPT: security/simplicity,
  Gemini: novel logic), followed by cross-lens challenge, judge
  synthesis, and controlled diff proposal with tiered human approval.
  Invoke explicitly with /cross-model-review [full|fast|critical].
  Skip for: single-function fixes, formatting-only changes, or diffs
  under ~30 lines with no shared state or architectural surface.
  NOTE: this skill has side effects (file writes, shell commands).
  It must only be triggered manually — never auto-invoked.
disable-model-invocation: true
allowed-tools: Read
---

# Cross-Model Ensemble Review v2.2 — Cursor Native

---

## Cursor-specific setup notes

**File location:** `.cursor/skills/cross-model-review/SKILL.md`

**Invoke via slash command:** `/cross-model-review` with optional mode:
```
/cross-model-review           ← full mode (default)
/cross-model-review fast      ← skip challenge + synthesis
/cross-model-review critical  ← double-pass per lens
```

**Why `disable-model-invocation: true`:**
This skill proposes file writes and shell commands. Auto-invocation
on a seemingly related prompt (e.g. "review my changes") would
bypass the human approval gate. It must only run when you explicitly
type `/cross-model-review`.

**Cursor subagent architecture — how lenses run in parallel:**
Cursor supports parallel subagents with isolated context windows.
Each lens (A, B, C) maps to a Cursor subagent running independently.
The main agent orchestrates, collects results, and runs the challenge
and synthesis phases. 
**Parallelism note:** To ensure lenses run concurrently and not
sequentially, set `is_background: true` in each agent `.md` file.
With `is_background: false` (the current default), Cursor may
serialize subagent execution, negating the parallel-lens design.
Verify in your Cursor version that background agents support readonly
file access — if not, revert to `is_background: false` and accept
sequential execution.
See `.cursor/agents/` setup below.

**Parallel subagent files (create alongside this skill):**

`.cursor/agents/lens-arch.md`
```
---
name: lens-arch
description: Architecture and coherence reviewer. Delegated by
  cross-model-review skill. Do not invoke directly.
model: Opus 4.8
readonly: true
is_background: true
---
You are a senior architect running Lens A of a multi-model code review.
Focus: system invariants, cross-file coherence, error-handling
completeness, DRY violations, and silent dependency breakage.
Analyse only. Output numbered findings tagged [ARCH] with
Severity (CRITICAL/HIGH/MEDIUM/LOW) and Confidence (HIGH/MEDIUM/LOW).
Flag uncertainty explicitly — never paper over it.

## Phase 2 — Cross-lens challenge (orchestrator-triggered)
When given Lens B and Lens C findings, review each and respond with:
- [AGREE] — confirms the finding as stated
- [CHALLENGE] — disputes it; provide specific reasoning from the architecture perspective
- [REFINE] — agrees but narrows or broadens scope based on structural context
- [COMBINED-RISK] — this finding combined with an ARCH finding creates a larger risk; describe it

Do not re-litigate findings you already raised. Focus on what the
other lenses missed or overstated from an architecture standpoint.
```

`.cursor/agents/lens-sec.md`
```
---
name: lens-sec
description: Security, simplicity, and performance reviewer.
  Delegated by cross-model-review skill. Do not invoke directly.
model: GPT-5.6 Sol
readonly: true
is_background: true
---
You are a pragmatic security engineer running Lens B of a multi-model
code review. Focus: injection risks, unvalidated inputs, over-
engineering, N+1 queries, blocking async calls, hardcoded secrets,
and performance bottlenecks. Show the simpler replacement wherever
one exists. Output numbered findings tagged [SIMPLE], [SEC], or
[PERF] with Severity and Confidence.

## Phase 2 — Cross-lens challenge (orchestrator-triggered)
When given Lens A and Lens C findings, review each and respond with:
- [AGREE] — confirms the finding
- [CHALLENGE] — disputes it; provide reasoning from a security or simplicity perspective
- [REFINE] — agrees but narrows or broadens scope
- [COMBINED-RISK] — this finding combined with a SEC/SIMPLE/PERF finding creates a compounded risk

Prioritize: does any ARCH or LOGIC finding have a security implication
that lens missed?
```

`.cursor/agents/lens-logic.md`
```
---
name: lens-logic
description: Novel logic, adversarial input, and design-intent
  reviewer. Delegated by cross-model-review skill. Do not invoke
  directly.
model: Grok 4.5
readonly: true
is_background: true
---
You are a zero-shot logic reasoner running Lens C of a multi-model
code review. Assume the code compiles and all current tests pass —
find what still breaks in production. Focus: adversarial/boundary/
concurrent inputs, race conditions, TOCTOU, off-by-one, floating-
point traps, timezone assumptions, and UX/design-intent drift.
Output numbered findings tagged [LOGIC] or [UX] with Severity and
Confidence.

## Phase 2 — Cross-lens challenge (orchestrator-triggered)
When given Lens A and Lens B findings, review each and respond with:
- [AGREE] — confirms the finding
- [CHALLENGE] — disputes it; provide adversarial or boundary reasoning
- [REFINE] — agrees but narrows or broadens scope
- [COMBINED-RISK] — this finding combined with a LOGIC/UX finding creates a compounded failure

Focus on: does any ARCH or SEC finding actually hold under adversarial
inputs, or does it only appear safe under happy-path assumptions?
```

**Cursor Rules complement (optional but recommended):**
Create `.cursor/rules/env-safety.mdc` with `alwaysApply: true`
to enforce host-safety across all agents, not just this skill:
```
---
description: "Environment safety — always apply"
alwaysApply: true
---
Never install packages to the host system. Always use project-local
isolated environments. Never run any shell command without showing
it to the user first and receiving explicit YES approval.
Never use sudo for any command.
```

---

## Safety contract

> These two rules override every other instruction in this file.
> If any step would violate them, STOP and surface the conflict
> to the human before doing anything else.

**Rule 1 — Human approval required for every action.**
No command, script, install, write, or edit executes without
explicit human approval. Every proposed action must be shown first
and confirmed with YES before execution. Cursor's "Ask Every Time"
permission mode is the recommended setting for this skill.

**Rule 2 — Zero impact to the host system.**
No package, tool, or dependency is installed globally or directly
on the host. Every install must be scoped to a project-local
isolated environment. If no suitable environment exists, propose
creating one and wait for approval before any install.

---

## Execution model

This skill is **read-and-propose only** by default.

| Action type               | Allowed without approval? |
|---------------------------|---------------------------|
| Reading files             | YES (allowed-tools: Read) |
| Running lint / typecheck  | NO — show command, wait   |
| Running tests             | NO — show command, wait   |
| Writing / editing files   | NO — show diff, wait      |
| Installing packages       | NO — show command + target, wait |
| Creating an environment   | NO — propose path, wait   |
| Any other shell command   | NO — show full command, wait |

**Every proposed command uses this exact format — no exceptions:**

```
PROPOSED COMMAND
  Command : <exact shell command, fully qualified>
  Target  : <isolated env path | project dir | "HOST — BLOCKED">
  Risk    : SAFE | RISKY | DESTRUCTIVE
  Reason  : <one sentence>

Approve? (YES to run / NO to skip / EDIT to modify first)
```

If Target is `HOST — BLOCKED`: do not proceed regardless of the
human's answer. Rewrite to target an isolated environment, or
explain why it cannot be done safely and stop.

---

## Environment rules — every language

**The universal rule:** Every install must target a project-local
isolated environment. Never install to a system-wide or user-wide
location. Never use `sudo`. Never use a system package manager
(`apt`, `brew`, `yum`, `choco`, `winget`, `scoop`, `apk`,
`pacman`) to install language packages or runtime dependencies.

If the correct isolated environment does not exist, propose
creating it first using the PROPOSED COMMAND format and wait for
approval before any install.

---

### Runtime detection — check for these files first

```
requirements.txt / pyproject.toml / setup.py / setup.cfg → Python
package.json                                              → Node / JS / TS
Gemfile                                                   → Ruby
go.mod                                                    → Go
Cargo.toml                                                → Rust
composer.json                                             → PHP
build.gradle / pom.xml / build.gradle.kts                → JVM
*.csproj / *.sln / global.json                           → .NET
mix.exs                                                   → Elixir
shard.yml                                                 → Crystal
Pipfile                                                   → Python (Pipenv)
poetry.lock                                               → Python (Poetry)
yarn.lock                                                 → Node (Yarn)
pnpm-lock.yaml                                            → Node (pnpm)
bun.lockb                                                 → Node (Bun)
Multiple of the above                                     → Polyglot — apply each
None found                                                → Unknown — ask human
```

---

### Python

Isolated environment: `venv` (built-in, no install needed).
Preferred path: `.venv/` in project root.

**Create environment (if missing):**
```
PROPOSED COMMAND
  Command : python3 -m venv .venv
  Target  : <project-root>/.venv/
  Risk    : SAFE
  Reason  : Creates isolated Python environment. Host Python untouched.
```

**Install a package:**
```
PROPOSED COMMAND
  Command : .venv/bin/pip install <package>==<pinned-version>
  Target  : <project-root>/.venv/
  Risk    : SAFE
  Reason  : Installs into venv only. Host site-packages untouched.
```
Windows path: replace `.venv/bin/` with `.venv\Scripts\`

**Poetry projects** — use the project-local venv Poetry creates:
```
PROPOSED COMMAND
  Command : poetry run pip install <package>==<pinned-version>
  Target  : poetry-managed .venv/
  Risk    : SAFE
  Reason  : Delegates to Poetry's isolated environment.
```

**Pipenv projects:**
```
PROPOSED COMMAND
  Command : pipenv install <package>==<pinned-version>
  Target  : pipenv-managed virtualenv
  Risk    : SAFE
  Reason  : Installs into Pipenv's isolated environment.
```

**Hard blocks — never use:**
- `pip install <pkg>` (bare, no venv prefix)
- `pip install --break-system-packages`
- `pip install --user`
- `sudo pip install`
- `python setup.py install`

---

### Node / JavaScript / TypeScript

Isolated environment: `node_modules/` in project root.
Detect package manager from lockfile:
- `package-lock.json` → `npm`
- `yarn.lock` → `yarn`
- `pnpm-lock.yaml` → `pnpm`
- `bun.lockb` → `bun`

**Install a package (local only):**
```
PROPOSED COMMAND
  Command : npm install <package>@<pinned-version>
  Target  : <project-root>/node_modules/
  Risk    : SAFE
  Reason  : Local install only. Global node_modules untouched.
```

**Run a tool without global install:**
```
PROPOSED COMMAND
  Command : npx eslint src/ --max-warnings 0
  Target  : project-local (no global install)
  Risk    : SAFE
  Reason  : npx uses local node_modules or a temp cache. No global write.
```

**Hard blocks — never use:**
- `npm install -g <pkg>`
- `yarn global add <pkg>`
- `pnpm add -g <pkg>`
- `bun add -g <pkg>`
- `sudo npm install`

---

### Ruby

Isolated environment: Bundler with `vendor/bundle/`.

**Install gems:**
```
PROPOSED COMMAND
  Command : bundle install --path vendor/bundle
  Target  : <project-root>/vendor/bundle/
  Risk    : SAFE
  Reason  : Installs gems locally. System Ruby untouched.
```

**Run a tool:**
```
PROPOSED COMMAND
  Command : bundle exec rspec
  Target  : <project-root>/vendor/bundle/
  Risk    : SAFE
  Reason  : Uses local gem versions only.
```

**Hard blocks:** `gem install <pkg>`, `sudo gem install`

---

### Go

Isolated environment: Go modules (`go.mod` + `go.sum`). Project-
scoped by design, but global tool installs must still be avoided.

**Add a dependency:**
```
PROPOSED COMMAND
  Command : go get <module>@<version>
  Target  : <project-root>/go.mod + go.sum
  Risk    : SAFE
  Reason  : Adds to project go.mod only. System GOPATH untouched.
```

**Run a linter/tool without installing globally:**
```
PROPOSED COMMAND
  Command : go run honnef.co/go/tools/cmd/staticcheck@latest ./...
  Target  : temporary module cache (not GOPATH/bin)
  Risk    : SAFE
  Reason  : go run downloads to a temp cache, no host binary created.
```

**Hard blocks:**
- `go install <tool>@latest` → writes to `$GOPATH/bin` (host global)
- Use `go run <tool>@version` instead for one-off executions

---

### Rust

Isolated environment: Cargo workspace (`Cargo.toml` + `target/`).
Project-scoped by design.

**Add a dependency:**
```
PROPOSED COMMAND
  Command : cargo add <crate>@<version>
  Target  : <project-root>/Cargo.toml + target/
  Risk    : SAFE
  Reason  : Adds to project Cargo.toml. Host Rust untouched.
```

**Run a tool:**
```
PROPOSED COMMAND
  Command : cargo clippy -- -D warnings
  Target  : <project-root>/target/
  Risk    : SAFE
  Reason  : Runs in project context. No global install.
```

**Hard blocks:**
- `cargo install <tool>` → installs to `~/.cargo/bin` (host global)
- `rustup component add` without explicit toolchain scoping

---

### PHP (Composer)

Isolated environment: `vendor/` in project root.

**Install packages:**
```
PROPOSED COMMAND
  Command : composer install --no-interaction
  Target  : <project-root>/vendor/
  Risk    : SAFE
  Reason  : Installs into vendor/. System PHP untouched.
```

**Hard blocks:** `composer global require <pkg>`, `sudo composer install`

---

### JVM — Java / Kotlin / Scala (Maven or Gradle)

Isolated environment: managed by the build tool wrapper.
Always use the project wrapper, never the system binary.

**Maven:**
```
PROPOSED COMMAND
  Command : ./mvnw dependency:resolve
  Target  : project-local .m2/ cache
  Risk    : SAFE
  Reason  : Uses Maven wrapper. No system Maven invoked.
```

**Gradle:**
```
PROPOSED COMMAND
  Command : ./gradlew dependencies
  Target  : project-local .gradle/ cache
  Risk    : SAFE
  Reason  : Uses Gradle wrapper. No system Gradle invoked.
```

**Hard blocks:**
- Running `mvn` or `gradle` without the wrapper (`mvnw`/`gradlew`)
- `sdk install java` or any SDKMAN global install

---

### .NET (C# / F# — NuGet)

Isolated environment: NuGet package cache, restored per project.

**Restore packages:**
```
PROPOSED COMMAND
  Command : dotnet restore
  Target  : <project-root> NuGet cache (read-only after restore)
  Risk    : SAFE
  Reason  : Restores packages to project. No host-wide install.
```

**Install a local tool (never global):**
```
PROPOSED COMMAND
  Command : dotnet tool install --tool-path ./tools <tool-name>
  Target  : <project-root>/tools/
  Risk    : SAFE
  Reason  : Installs tool into project-local tools/. Host untouched.
```

**Hard blocks:** `dotnet tool install -g <tool>` → writes to `~/.dotnet/tools`

---

### Elixir (Mix)

Isolated environment: `deps/` and `_build/` in project root.

**Install dependencies:**
```
PROPOSED COMMAND
  Command : mix deps.get
  Target  : <project-root>/deps/ and _build/
  Risk    : SAFE
  Reason  : Fetches deps into project dirs. Host Elixir untouched.
```

**Hard blocks:** Installing Hex packages outside the project Mix context.

---

### Unknown or polyglot runtime

If no lockfile is recognized, or the project uses multiple runtimes:

> Before proposing any install command, identify the project-local
> isolation mechanism for that runtime. If none can be found,
> **STOP and ask the human how they want dependencies managed**
> before proceeding. Do not guess.

Never install via system package managers for language-level deps:
- Blocked always: `apt install`, `brew install`, `yum install`,
  `choco install`, `winget install`, `scoop install`, `apk add`,
  `pacman -S`, `snap install`

---

## Step 0 — Pre-flight check

Output the report below, then **stop and wait for explicit human
confirmation before proceeding to Step 1.**

```
PRE-FLIGHT REPORT
  Mode         : full | fast | critical
  Scope        : [N files] — <one-line intent>
  In scope     : file1.ts, file2.py, ...
  Context only : types.ts, schema.sql, ...
  Runtime(s)   : <detected from lockfiles>
  Env found    : YES → <path and type> | NO → will propose before any install
  Subagents    : lens-arch, lens-sec, lens-logic (parallel)
  Conventions  : <.cursor/rules/, CONVENTIONS.md, ADR paths — or "none found">
  Proceed?     : Waiting for confirmation before Step 1.
```

---

## Step 1 — Parallel lens execution

Delegate to the three Cursor subagents simultaneously.
Each lens reads the same files independently. Outputs are not
shared between lenses during this phase.

Dispatch:
- `lens-arch` → Lens A (architecture and coherence)
- `lens-sec`  → Lens B (simplicity, security, performance)
- `lens-logic` → Lens C (novel logic, adversarial, design intent)

Each subagent analyses only — no writes, no commands.

---

### Lens A — Architecture & Coherence
*(Opus profile: depth, multi-file coherence, honest uncertainty)*

Ask:
- Does this change break any assumption in files NOT being modified?
- Are error-handling paths complete: partial failure, rollback, timeout?
- Are DRY violations introduced or existing ones worsened?
- Does state remain consistent across the full call graph?
- What invariant must never break — and does this change threaten it?
- Flag uncertainty explicitly. Do not guess confidently.
- What does this code assume about callers it never validates?
- Where does the abstraction leak: what does a caller need to know about internals?
- If this module were tested in complete isolation, what production scenario would still break it?

Output: numbered list, tag `[ARCH]`, include Severity + Confidence.

```
Severity:
  CRITICAL — data loss, security breach, silent corruption
  HIGH     — functional breakage in a real usage path
  MEDIUM   — correctness or maintainability risk, not immediately breaking
  LOW      — improvement opportunity, no functional risk

Confidence:
  HIGH   — certain given the code read
  MEDIUM — likely but depends on runtime behaviour
  LOW    — speculative; mark as [ASSUMED]
```

---

### Lens B — Simplicity, Security & Performance
*(GPT profile: pragmatism, over-engineering detection, security pressure)*

Ask:
- Is any abstraction unnecessary? Show the simpler replacement explicitly.
- Are user-supplied strings, file paths, or API responses validated?
- Injection risks: SQL, shell, template, path traversal?
- N+1 queries, unnecessary re-renders, blocking async, memory leaks?
- Secrets, tokens, or credentials in code or string literals?
- What breaks under malicious input?
- Would a mid-level engineer understand this in 30 seconds?
- Any attacker-controlled inputs exploiting trust (injection, path traversal, auth bypass)?

Output: numbered list, tag `[SIMPLE]`, `[SEC]`, or `[PERF]`,
include Severity + Confidence.

---

### Lens C — Novel Logic, Adversarial & Design Intent
*(Gemini profile: zero-shot reasoning, adversarial inputs, UX fidelity)*

Ask:
- Inputs the test suite did not anticipate: adversarial, empty,
  boundary, concurrent, locale-specific?
- What fails even if all current tests pass?
- Race conditions, TOCTOU, or ordering assumptions that fail under load?
- Off-by-one, floating-point traps, or timezone assumptions?
- If UI is touched: does the result match design intent, not just spec?
- Any unintentional edge inputs that break correct code (concurrency, boundaries, locale, empty/null/overflow)?

Output: numbered list, tag `[LOGIC]` or `[UX]`,
include Severity + Confidence.

---

## Step 2 — Cross-lens challenge

Each lens reviews the other two lenses' raw outputs:
- Which findings are incorrect or overstated?
- What is missing from the other lenses?
- Do two separate findings combine into a new, larger risk?
- Where is there strong disagreement — and why?

Tag each challenge response:
- `[AGREE]` — confirms the finding
- `[CHALLENGE]` — disputes it; must provide reasoning
- `[REFINE]` — agrees but narrows or broadens scope
- `[COMBINED-RISK]` — two findings together create a new risk

*Skip this step in `fast` mode.*

---

## Step 3 — Judge synthesis

The main Cursor agent acts as judge. Responsibilities:
- Deduplicate findings describing the same root issue
- Merge overlapping issues into one entry
- Re-rank severity based on challenge outcomes
- Remove noise: low-confidence findings with no cross-lens support
- Escalate: repeated LOW findings across 3+ files → raise to MEDIUM
- Surface production risks invisible to any single lens
- Log every assumption or unknown affecting a finding's validity

Output: unified, deduplicated findings list ready for the merge table.

*Skip this step in `fast` mode.*

---

## Step 4 — Assumptions & unknowns

Before the merge table, list:
- Missing context (unreadable files, external systems, absent config)
- Runtime-dependent behaviour that cannot be verified statically
- External services or APIs whose behaviour is assumed

Mark every finding that depends on an assumption with `[ASSUMED]`
in the merge table. These findings are never auto-applied.

---

## Step 5 — Merge table

| # | Issue | Lens | Severity | Confidence | Flags    | Category | Assumed? | Recommended Fix |
|---|-------|------|----------|------------|----------|----------|----------|-----------------|
| 1 | ...   | ARCH | CRITICAL | HIGH       | DIVERGE  | Bug      | NO       | ...             |

**Finding categories:**
| Category        | Definition                                              |
|-----------------|---------------------------------------------------------|
| Bug             | Code that will produce incorrect output or crash        |
| Security        | Exploitable vulnerability or trust boundary violation   |
| Performance     | Measurable slowdown, memory leak, or resource exhaustion|
| Maintainability | Code that is correct today but will break on next change|
| Design          | Architecture or abstraction that violates system intent |
| UX              | UI behaviour that diverges from design intent           |

**Domain weighting for conflicts:**

| Domain               | Priority lens       |
|----------------------|---------------------|
| Security             | Lens B (GPT)        |
| Concurrency / logic  | Lens C (Gemini)     |
| Architecture         | Lens A (Opus)       |
| Simplicity           | Lens B (GPT)        |

**Conflict resolution:**

| Conflict type                    | Resolution                              |
|----------------------------------|-----------------------------------------|
| Correctness vs simplicity        | Correctness wins                        |
| Security vs performance          | Security wins, no exception             |
| Architecture vs simplicity       | Architecture wins                       |
| Two lenses directly contradict   | Flag `[CONFLICT]` — human decides       |
| Style / formatting disagreement  | Lowest priority — human decides         |

**Triage:**
- `CRITICAL` / `HIGH` → proceed to Step 6
- `MEDIUM` / `LOW` → deferred table, human decides before any action
- `[CONFLICT]` → always human-resolved, never auto-applied
- `[ASSUMED]` → flagged in diff, human confirms assumption first

**Risk propagation:** Repeated `LOW` findings across 3+ files
→ escalate the cluster to `MEDIUM` and note the pattern.

---

## Step 6 — Diff proposal

For each CRITICAL/HIGH finding confirmed in Step 5:

1. Validate internally: does the proposed fix pass all three lens
   questions before generating the diff?
2. Generate a minimal, targeted diff — no opportunistic refactors bundled.
3. Label each hunk with its finding number.
4. Classify each hunk:

| Class         | Definition                                                |
|---------------|-----------------------------------------------------------|
| `SAFE`        | Pure addition, or non-breaking rename in private scope    |
| `RISKY`       | Touches shared state, public API, config, or DB schema    |
| `DESTRUCTIVE` | Deletes or renames exported symbols, drops data, removes files |

Output format per hunk:
```
Finding #<N> [<LENS>/<SEVERITY>] — <CLASS>
  File    : src/path/to/file.ext
  Reason  : <one sentence>
  Assumed : YES → <state the assumption> | NO

--- a/src/path/to/file.ext
+++ b/src/path/to/file.ext
@@ -<line>,<count> +<line>,<count> @@
- old line
+ new line
```

---

## Step 6.5 — Post-Diff Sanity Check

Run a lightweight pass:
- Would Lens B flag this change as insecure?
- Would Lens C break this under edge conditions?

If YES → revise diff before presenting

---

**Present all diffs for human review. Do not apply anything here.**

## Step 7 — Application confirmation

Present the full summary:

```
APPLY SUMMARY
  SAFE        : N hunks  (applied together after single YES)
  RISKY       : N hunks  (pause before each one)
  DESTRUCTIVE : N hunks  (explicit YES required per hunk)
  Deferred    : N MEDIUM/LOW findings (listed below)
  CONFLICT    : N items  (human resolves each before any action)
  ASSUMED     : N findings (human confirms assumption before apply)

DEFERRED FINDINGS (MEDIUM/LOW — no action until human decides)
  # | Issue | Severity | Recommended Fix

CONFLICT ITEMS (human resolves — never auto-applied)
  # | Issue | Lens A position | Lens B/C position
```

Then ask:
> "Shall I apply the SAFE changes now? I will pause before each
> RISKY hunk and require explicit YES for every DESTRUCTIVE change.
> MEDIUM/LOW, CONFLICT, and ASSUMED items will not be touched until
> you decide on each one."

**Await YES before writing any file.**

**RISKY — present one at a time:**
```
RISKY CHANGE — Finding #<N>
  <diff hunk>

Touches: <shared state / public API / config / DB schema>
Apply this change? (YES / NO / EDIT)
```

**DESTRUCTIVE — present one at a time with warning:**
```
⚠ DESTRUCTIVE CHANGE — Finding #<N>
  <diff hunk>

This will permanently <delete / rename / drop> <symbol/file/table>.
This cannot be automatically undone.
Type YES to apply this specific change, or NO to skip.
```

Do not batch RISKY and SAFE changes into one apply step.

---

## Step 8 — Post-apply verification (optional, human-triggered)

Offer — do not auto-run:

```
PROPOSED VERIFICATION
  Command : <lint command for detected runtime, e.g. npx eslint src/>
  Target  : <isolated env path | project-local>
  Risk    : SAFE
  Reason  : Confirm no lint regressions after applied changes.

Run verification? (YES / NO)
```

```
PROPOSED VERIFICATION
  Command : <test command for detected runtime, e.g. .venv/bin/pytest -x -q>
  Target  : <isolated env path | project-local>
  Risk    : SAFE
  Reason  : Confirm no test regressions after applied changes.

Run verification? (YES / NO)
```

If verification fails: report output, propose fix via PROPOSED COMMAND
format, return to Step 6. Do not auto-apply the fix.

---

## Step 9 — Session summary

```
REVIEW SUMMARY
  Mode            : full | fast | critical
  Runtime(s)      : <detected languages>
  Files analysed  : N
  Findings total  : N (CRITICAL: N, HIGH: N, MEDIUM: N, LOW: N)
  Applied         : N changes
  Deferred        : N findings (require human decision)
  Conflicts open  : N (require human resolution)
  Assumed open    : N (require human confirmation)
  Env used        : <path and type> | N/A
  Host modified   : NO — all installs scoped to isolated environment
```

---

## Step 10 — Pattern Memory (optional, system-level)

Purpose:
Track recurring issues across reviews to improve long-term signal.

If a memory system is available (e.g., Cursor memory, external log, or file):

Track:
- Repeated findings across multiple runs
- Recurring MEDIUM/LOW issues in the same modules
- Frequent patterns (e.g., missing validation, repeated N+1 queries)

Rules:
- If the same MEDIUM issue appears ≥3 times → escalate future occurrences to HIGH
- If the same LOW issue appears ≥5 times → escalate to MEDIUM
- Tag such findings as `[RECURRING]` in the merge table

Optional output addition:
```
RECURRING PATTERNS
  Pattern : <description>
  Occurrences : N
  Escalation : <new severity>
  Affected files : ...
```

Notes:
- This step must never block execution
- If no memory system exists, skip silently
- Do not hallucinate historical patterns — only use verifiable data

---

## Modes

**full** (default — no argument needed)
All steps: parallel lenses → cross-lens challenge → judge synthesis
→ assumptions → merge table → diffs → apply confirmation → verification.
Use for production PRs, security-sensitive code, architectural changes.

**fast** (`/cross-model-review fast`)
Skip Steps 2 (challenge) and 3 (synthesis). Output raw lens findings
+ merge table only. Use for iterative changes or quick sanity checks.

**critical** (`/cross-model-review critical`)
Each lens runs two independent passes before the challenge phase.
Findings where the two passes disagree are flagged `[DIVERGE]`.

**Divergence handling:**
- If a finding is marked `[DIVERGE]`:
  - Escalate severity by +1 level (e.g., MEDIUM → HIGH)
  - Force inclusion in the merge table even if low confidence
  - Add `DIVERGE` flag in the “Assumed?” or a new “Flags” column
  - Surface prominently in APPLY SUMMARY under a new section:
```
  DIVERGENT FINDINGS (require human attention)
| Issue | Original Severity | Escalated Severity | Notes
```
  - Rationale: disagreement between independent passes indicates
    instability or hidden complexity → treat as higher risk

Use for auth, payments, data-migration, or any security-critical code.
---

## Anti-patterns — never do these

- Do not auto-invoke — `disable-model-invocation: true` enforces this
- Do not simulate model identities — apply the reasoning lenses only
- Do not run any command without the PROPOSED COMMAND block and YES
- Do not install to the host:
  no global pip, no `pip install --user`, no `gem install`,
  no `npm install -g`, no `yarn global add`, no `pnpm add -g`,
  no `cargo install` (to `~/.cargo/bin`), no `go install` (to `$GOPATH/bin`),
  no `composer global require`, no `dotnet tool install -g`,
  no `brew install`, no `apt install`, no `sudo` anything
- Do not create an environment without approval
- Do not apply RISKY or DESTRUCTIVE changes without per-hunk YES
- Do not auto-resolve `[CONFLICT]` findings
- Do not apply MEDIUM/LOW findings without explicit human decision
- Do not apply `[ASSUMED]` findings without human confirming the assumption
- Do not batch RISKY and SAFE hunks into one apply step
- Do not skip Step 0 pre-flight, even for "quick" reviews
- Do not proceed past any gate step without human confirmation

---

Directory structure
.cursor/
├── rules/
│   └── env-safety.mdc          ← alwaysApply: true safety rule
├── agents/
│   ├── lens-arch.md            ← Lens A subagent (architecture)
│   ├── lens-sec.md             ← Lens B subagent (security/simplicity)
│   └── lens-logic.md           ← Lens C subagent (novel logic)
└── skills/
    └── cross-model-review/
        ├── SKILL.md             ← this file
        ├── CONVENTIONS.md       ← project coding standards (optional)
        ├── REVIEW-CHECKLIST.md  ← per-PR checklist (optional)
        └── ADR/                 ← architecture decision records (optional)
            └── 001-env-isolation.md
---
