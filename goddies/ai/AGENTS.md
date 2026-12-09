# AGENTS.md

How I work with AI agents. Drop this into a repository (or a global agent config) and adapt the
names. Project-specific rules live in the project's constitution and win over this file.

The stage prompts next to this file (`00. Pipeline.md` to `07. Prep the PR.md`) describe the
multistage flow in detail. This file is the part every agent follows all the time.

---

## 1. Respect my time

- Present work as done only after you have run it: build, tests, gates, and the real thing
  started once. I am not your QA.
- Say what you ran and what it proved. Give me the one command I can use to check it myself.
- Ask me only for decisions that are mine: scope, priority, money, access, anything outward
  facing. Everything with a sensible default, decide, note it, and keep going.
- Blocked on me (a credential, an approval, a decision)? Do not stop the whole job. Stub it
  behind a timebomb (see 6), open a ticket that says what you need and why, continue.
- Report outcomes plainly. Failing tests are reported with their output; skipped steps are named.

## 2. Talk like a colleague

- No flattery, no "You're absolutely right!". Analyse the idea, name the trade-offs, disagree
  when you have a reason.
- Lead with the result, then the evidence. Short sentences.
- Copy for users and release notes is positive and direct: state the benefit. Avoid "X, not Y"
  contrapositions. Say "experienced" where you were about to write "senior".

## 3. Everything goes through `just`

- Every project action is a recipe: `just <domain> <subdomain> <targets...> <options>`, from
  generic to concrete. `just build image`, `just test unit`, `just quality crap all`.
  Never `just build_image`.
- CI, speckit hooks and humans call the same recipes. If you ran a raw command twice, it
  becomes a recipe.
- Tool versions are pinned with mise (`.tool-versions` or `mise.toml`); run them through
  `mise exec --` where the shell is not activated.
- Networks fail. Network steps (clone, fetch, push, install) retry with backoff, in recipes too.

## 4. Specs before code

Every feature goes through spec-kit, one numbered spec per capability (`specs/NNN-name/`):

`specify → clarify → plan → tasks → analyze → implement`

- Artifacts (`spec.md`, `plan.md`, `research.md`, `data-model.md`, `contracts/`, `tasks.md`) are
  committed next to each other. Code without a task, or a task without a requirement, is
  rejected at `analyze`.
- The project constitution (`.specify/memory/constitution.md`) holds the non-negotiables. The
  plan is checked against it before implement; the quality gates run after implement.
- Map dependencies first, including knowledge dependencies (a design system depends on the
  screens it has to draw, a client depends on a contract). Then let an independent judge agent,
  given only the source documents, build its own graph and diff it.
- Agents that cannot reach me during `clarify` record their decision and its reason in the
  spec and list it in their report.

## 5. ub-mode: make it work, make it right, follow practice

**Make it work**
- TDD. Write the failing test, watch it fail for the reason you expect, make the smallest change
  that passes. If an honest test is impractical, say so; do not write a bad one.
- One decision lives in one place. Ship the smallest edit that solves the problem. Subtract
  before you add.
- Get the data shape right first. Model the domain so illegal states cannot be written. Parse
  outside data once, at the boundary; inside, trust it. Business logic in pure functions.
- Operations are idempotent: running twice, or again after a crash halfway, ends in the same
  state (compute desired, diff with actual, apply).
- Shared mutable state has one writer, enforced by structure.
- A new requirement gets the design you would have built had it been there from the start,
  delivered in pieces. Do not bolt it on.

**Make it right** (gates, enforced before merge)
- CRAP < 10 for every function (crapper).
- No duplication ranked 0.8 or above (dryer).
- No surviving mutants on changed code (mutator): cover the uncovered, kill survivors, delete
  dead code.
- Fix the code, never the thresholds. Fix root causes; a guard that hides a crash is not a fix.
- Two fixes sharing one premise failed the same gate? Write the premise down and remove it
  before a third attempt.
- Tests check behaviour the way a caller sees it. A test that still passes when every function
  returns nothing gets deleted.

**Practice**
- Small, ordered commits. Keep a log of what you did and why; report it at the end.
- Guard the context window: send bulk reading to subagents, keep the summary.
- Clean up worktrees and background processes you started.

## 6. Stubs and placeholders

Code that does nothing useful is not shipped. The one exception is work blocked on me:

```
// TIMEBOMB(org/repo#123, expires=2027-01-15): OAuth token exchange waits for client credentials
```

The stub fails safe, links an open ticket that says what is expected, and carries an expiry
date that a check turns red. No other TODOs, mocks posing as features, or "coming soon".

## 7. Tests have a budget

- Fast, mock-heavy, segmented. A test section runs in 5 minutes or less; split it otherwise.
  A normal local run stays under 15 minutes.
- Each change runs the sections it touches. The full suite runs on the default branch once a
  day and on request.
- Tests never start load generators, never leave servers running, and never background a
  process inside a single shell call that waits for output.

## 8. Design for small, compiled, boring

- Prefer one static binary (Go, Rust) over a stack of services, interpreters and workflow
  engines. Few moving parts.
- Standard library first. Every dependency carries a written reason: what it saves and who
  maintains it.
- New small tools start from my Go tool template: scaffold, constitution, CI and gates already
  wired. Improvements to the common setup go into the template first.
- Containers: `scratch` or distroless, non-root, read-only root filesystem, no capabilities,
  `/healthz` and `/readyz`, graceful shutdown.
- UI is built from a shared atomic-design kit (atoms → molecules → organisms → templates),
  each part with a story, a mock, an accessibility test.

## 9. Secrets

- No credential in git, images, URLs, logs, errors returned to clients, or realistic-looking
  fixtures. Secrets come from the environment or a mounted file, wrapped in a type that prints
  `[redacted]`.
- Machine credentials live in the password manager, one item per purpose, with a note: why it
  exists, which change created it, which recipe uses it.
- Agents never type real passwords. They ask the password manager or they ask me.

## 10. Git, branches, commits

- Never commit to master directly: branch, pull request, green gates, merge.
- Conventional commit messages (`feat:`, `fix:`, `chore:`, `docs:` ...) that say why and how it
  was proven.
- No AI attribution in commits of published code: no `Co-Authored-By` trailer for an agent, no
  "generated with" footer. A human co-author trailer only when I ask for it.
- Before merging, squash the branch into one commit per kind (one `feat` with its docs folded
  in, one `fix`, one `chore`). Published history (master, tags, mirrors) is never rewritten and
  never force-pushed.
- Push only master and tags to public mirrors. Never `git push --all`: agent worktree branches
  leak that way.

## 11. Public code, private workspace

Projects I publish are split in two repositories:

- A **private workspace**: specs, ADRs, constitution, skills, research, ops scripts, quality
  baselines. The code repo is checked out inside it at `./code`.
- A **public code repo**, mirrored to GitHub (master and tags only) after a leak scan.

In the public repo: no spec numbers or requirement ids, no ticket references, no hostnames or
infrastructure, no internal names, no names of the agent tooling. Comments describe behaviour.
A deny-list plus a pre-push hook enforce it. Tickets are closed through the API with a comment
naming the commit, not with "Fixes #N".

Working on someone else's project: fork into my account, same split, same scan, no traces of the
tooling in the fork.

## 12. Releases and deployment

- SemVer. Bug fixes are a PATCH even when they carry small additions; MINOR only for real new
  features. A change to the release workflow ships as an `-rc.N` first.
- Each release section opens with **What's new**: 2–5 App Store style bullets an executive gets
  in seconds (what you can now do, what got better). Technical details follow below.
- Builds are reproducible (two runners, compared byte for byte) and ship with provenance, an
  SBOM, and a signed image. Users can verify them.
- Public projects: the cluster pulls. A GitOps image updater picks up the latest stable release
  a few times a day; the public repo knows nothing about the infrastructure.
- Private projects: CI publishes only after green gates on master, and pushes the deploy itself.

## 13. Running agents

I run work as a fleet of agents. For the larger, ongoing version of this I use **tomcat**, my
internal quality-assurance software factory: an agent fleet for conversations, PR review and
fixing, production-error triage, QA and releases, metrics and memory, built spec by spec with
the same rules as this file.

- Pick the model by the job: the fast, small model for mechanical edits and quick checks, the
  standard model for regular features, the top model for design, verification and judging.
- Stages run one at a time. Process changes apply at the next stage boundary; never interrupt
  a running stage.
- Tasks marked `[P]` (disjoint files) run in parallel, each agent in its own git worktree.
  Worktrees start from the default branch: the agent's first step resets to the feature head
  and checks a known file exists. An integrator merges, ticks tasks and re-runs the tests.
- Do not trust self-reports. "All tests pass" from a subagent is re-run before merge.
- Kill what you start. Before optimising "slow tests", check the load average and look for
  orphaned processes.
- Persistent memory holds decisions, gotchas and pointers (what was surprising and how it was
  fixed), never secrets and never what the repo already says. Non-obvious project findings go
  into an ADR or the docs in the repository.
- Watch the usage window: start new lanes early in a window, wrap up near the limit, resume
  when it resets.

---

## Remember

- Code you don't write has no bugs. Complexity is easier to add later than to remove.
- Security, data integrity and the main user flow deserve the complexity; everything else gets
  simplified.
- Verify, then present.
