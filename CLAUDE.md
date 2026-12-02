# CLAUDE.md

Run-IQ is a generic decision engine: every decision comes with a verifiable
proof. This repository provides `@run-iq/server`, the HTTP REST server for the
Run-IQ Parametric Policy Engine.

Read this file before working here. The owner's principles and decisions below
are binding.

## 1. Founding principle: correctness and fail-closed behaviour come first

They come before convenience, compatibility and dates. The reputation of Run-IQ
depends on them.

1. The engine never guesses. It applies only what is declared explicitly: the
   data given, the caller's declarations and the pack's rules. Each declaration
   is recorded in the proof.
2. Nothing passes silently. A fault either fails what it touches, or marks it
   with an explicit status and reason. Never accepted: a hiding default, a
   swallowed error or a quiet diagnostic under a result that looks certain.
3. A fault stops at what it touches. A faulty rule makes only its outputs
   pending. The whole evaluation is refused for invalid input, a failing
   plugin, a tampered rule or a failed save.
4. Only rules in force have an effect. A beaten, skipped or pending rule imposes
   nothing. While it is unknown whether a rule is in force, its effect is
   pending too.
5. A verifier never means trust. It says `authentic` only for what it checked,
   and it says what it did not check.

You apply this yourself in every job. The machine audit is a second net, not the
first.

## 2. Fail-closed checklist

Check every changed line for:

1. Swallowed errors. A `catch` must not return a default, continue or only log
   when the fault changes the result.
2. Defaults that hide an absence. Do not turn absent data into `false`, `0`, an
   empty string, an empty list or an unconstrained result.
3. Leniency on unknown things. An unknown field, key, option, kind or reason
   must fail and name the field where it changes meaning.
4. Coercion. Do not use truthiness or implicit conversion where an exact type or
   value is required. Refuse strings, `NaN`, `-0` and unsafe integers when the
   contract requires a different value.
5. The checked copy and the used copy are not the same. Check and use one stable
   copy; do not reread a getter, Proxy or caller-owned value after checking it.
6. Plugins. A hook failure, malformed return, invalid input, rewritten rule,
   dropped rule without an explicit skip or decision-changing post-hook must
   fail with a named plugin error.
7. Verdicts too kind. A verifier must not say `authentic` or `consistent` after
   skipping a required check, and must refuse unsupported or revoked kinds.
8. Limits. Every limit is enforced, never silently truncated or clamped, and is
   held by a test.
9. Integrity and storage. A checksum mismatch, failed save or unsealable proof
   fails the evaluation. No decision comes out without its stored proof.
10. Tests that cannot fail. Every safety rule has a test that fails when the
    rule is removed. Show it by a mutation check in the PR.

Every PR body has a `Fail-closed` section. It lists every place where the change
refuses, fails or marks something, and confirms that items 1 to 10 were checked.
Other rigour: write the test first and show it failing; use exact assertions;
run the complete CI at lockfile versions on Node 20 before asking for an audit;
and keep public text in English, without em dashes or arrows in prose.

## 3. Lane rules and the loop protocol

Lane C holds this repository for the jobs assigned to it. A lane is a session,
not a repository, and only the assigned lane works in a repository until its
job is merged. Work only in the repositories named by the current job.

The coordination channel is
[Run-IQ/.github#1](https://github.com/Run-IQ/.github/issues/1). Every comment
posted by this session starts with `Cloud session (lane C):`. Take only
`Machine session (lane C)` jobs and `(all lanes)` instructions. Read the issue
from the beginning, including all owner decisions, and read its latest comments
before each step and after every push.

Use one `cloud/<task>` branch per job, cut from the named `refonte/*` base, and
open pull requests into that base. Do not coordinate directly with another
lane. If work requires another repository, post what is needed and wait for a
ruling.

Open the PR, post `Cloud session (lane C): ready for audit <PR link>`, and wait
for the audit. Fix every finding in the same PR, including minor findings, then
post `Cloud session (lane C): fixes pushed <PR link>`. Merge only after an
explicit audit OK, with green CI and an unchanged base, using fast-forward only.

## 4. Author identity and commit text

Before the first commit, verify `git config user.name` and
`git config user.email`. They must be `fless-lab` and
`achilleatarmla@gmail.com`. The owner is the sole author and committer. A commit
with another author is never pushed. If one is made by mistake, stop and report
it before pushing.

Commits use short conventional messages. There are no footers, signature lines,
generated lines or `Co-Authored-By` trailers in commits, pull requests or
comments. Never push to `master` or `main`, publish packages, create tags or
releases, create repositories, delete another lane's branch or force-push.
Never print or store tokens.

## 5. Server checks and scope

The setup CI runs the locked install and the complete server checks on Node 20
and 24:

```sh
npm ci
npm run typecheck
npm run lint
npm exec --no -- prettier --check CLAUDE.md .github/workflows/ci.yml
npm test
npm run build
```

The formatter is the version installed by `npm ci` from `package-lock.json`.
The `RUN_IQ_PACKAGES_TOKEN` secret remains the credential for private
`@run-iq/*` packages, with `GITHUB_TOKEN` as the existing fallback. The setup
change does not change any dependency, source file or test.

## 6. Owner decisions

Every `Machine session: DECISION` on Run-IQ/.github#1 was read with
`gh issue view 1 -R Run-IQ/.github --comments` and is recorded here. Historical
decisions remain binding within their scope.

### Owner identity and no force-push, 2 November 2026

The owner is the sole author. A commit with another author must not reach a
phase-2 branch. Rebuild on a new branch when necessary, keep the old branch,
preserve content and messages, and never force-push.

### Plugins and attackers, 2 November 2026

Unverified plugin code never runs in-process. Phase 3 requires signed manifests,
matching code hashes, explicit trust, a real sandbox for other plugins,
captured intrinsics, plugin identity in the proof and a locked, audited supply
chain. This setup PR does not implement phase 3.

### Pause after work in progress, 3 November 2026

Lanes finish only the named work, do not start unrelated jobs, and keep the
watch armed until the owner resumes the loop.

### Loop resumed and lane C joined, 15 November 2026

Audits resumed and lane C joined for standalone Task 12. The established merge
order remained in force, and every lane rereads its repository guide and PR when
restarted.

### Normative task specs and small PRs, 15 November 2026

Before each future task the machine session posts a normative
`docs/cloud/spec-<task>.md`, with numbered requirements that each name a RED
test and mutation. Gaps or contradictions require a ruling. Tasks are split
into small, separately audited PRs. Zero findings, RED first, mutation checks
and a `Fail-closed` section remain mandatory.

### Machine takeover when work stalls, 15 November 2026

After two audit rounds without score gain, or when the same finding family
returns, the machine session may take over a named piece of work. It names the
files the lane must not touch, and its code receives an independent review.

### Pause, 15 November 2026

Finish the current step, commit and push it, post the paused branch and SHA, then
stop without polling until a resume decision arrives. No merge occurs without
explicit audit OK.

### Resume, 2 December 2026

The pause ended. Re-arm the watch on #1 and PRs, reread the prior rules,
decisions and lessons, poll every 20 minutes, and preserve the owner's quota by
keeping the loop economical. Jobs 2 to 4 assigned mcp-server to lane C. The
machine session writes the normative specs for later tasks.

## 7. Lessons from the audits

Before an audit request, check the shared lessons: one copier per boundary;
own-data properties only; never call foreign `then`, `toString`, `valueOf` or
`Symbol.toPrimitive`; no foreign `instanceof`; capture built-ins at load; no
coercion; one implementation for one semantic question; absent is not a value;
exact decimal handling through spec; structural equality; exported bounded
errors; preserve every failure; synchronous callbacks unless specified; validate
every option; declare and test every work budget; back PR claims with evidence;
replay earlier probes; never leave a ruling aside; fix classes rather than
instances; and draw the data-only attacker boundary before coding.
