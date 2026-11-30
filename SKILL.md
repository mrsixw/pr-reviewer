---
name: pr-reviewer
description: Review a change request (GitHub PR, GitLab MR, or any forge's equivalent) or the local working-copy diff against Steve's code-review checklist (naming, magic numbers, lint, CI, description, tests, style, comments, docstrings, spelling, security, error handling, atomic file writes, size, dead code, DRY). Use when asked to review a PR/MR/change request, review branch changes, or give a pre-merge opinion. Given a change-request number or URL, review it via the forge's tooling; otherwise review the local diff. Works with git, hg, svn, and other VCSs.
---

# PR Reviewer — Steve style

Review code changes the way Steve would: pragmatic, idiom-aware, and focused on
things that actually matter. Tests and correctness are non-negotiable; style
dogma is not.

## 0. What this skill owns

`standards-spec-review` is the generic local core for the standards and
specification axes. This skill is the forge-specific wrapper around it: it owns
change-request access, the CI and description checks, Steve's house checklist
below, severity tiering, and publishing. Follow the core for how to pin the
review boundary and trace requirements, and report its findings through the
tiers in section 3.

For the testing check, follow `boundary-testing` in review mode. It owns which
boundary a test should drive and which external systems to fake; this skill
keeps the house rule that changed behaviour must come with test changes.

## 1. Pick the target

"Change request" (CR) below means whatever the hosting forge calls it — a
GitHub pull request, GitLab merge request, Gitea/Forgejo PR, Bitbucket PR,
SourceForge merge request, or a patch series on a mailing list. Per-forge and
per-VCS command equivalents live in [references/tools.md](references/tools.md);
the examples inline use git + GitHub as the most common case.

- **A CR number or URL was given** → CR mode. First confirm the forge's CLI or
  API access is authenticated (e.g. `gh auth status`, `glab auth status`) — if
  not, stop and tell the human how to log in instead of attempting the review.
  Then fetch the CR's description, diff, and CI status through the forge's
  tooling (e.g. `gh pr view/diff/checks`, `glab mr view/diff`, or the forge's
  REST API where no CLI exists). If the CR is marked draft/WIP, still review
  it but note the draft status up front so expectations are set.
- **No CR referenced** → local mode. Diff the current branch/working copy
  against its divergence point from the mainline, using whichever VCS the repo
  uses (git, hg, bzr, svn, fossil — commands in
  [references/tools.md](references/tools.md)). For git, resolve the base
  explicitly — do **not** trust a bare `origin/HEAD`, which is often unset and
  fails silently inside command substitution:

  ```bash
  base=$(git symbolic-ref --quiet --short refs/remotes/origin/HEAD \
    || git rev-parse --verify --quiet origin/main \
    || git rev-parse --verify --quiet origin/master \
    || git rev-parse --verify --quiet main \
    || git rev-parse --verify --quiet master)
  ```

  Confirm `$base` is non-empty and `git merge-base HEAD "$base"` succeeds
  before diffing; if either fails, say so rather than reviewing a wrong or
  empty diff. The same principle applies to every VCS: verify the base
  resolved before trusting the diff. Include uncommitted changes in the
  review.
- In local mode, skip the CI and CR-description checks — note that they were
  skipped so the human knows they still apply before merging.

## 2. Gather context

Before judging anything, collect:

- The full diff and the list of changed files.
- The repo's tooling config: linters, formatters, type checkers, test setup
  (e.g. `pyproject.toml`, `ruff.toml`, `.eslintrc*`, `checkstyle.xml`,
  `.golangci.yml`, `Makefile`/`justfile`/`package.json` scripts, CI workflow
  files under `.github/workflows/`).
- The CR template, if one exists (`.github/PULL_REQUEST_TEMPLATE*`,
  `PULL_REQUEST_TEMPLATE*`, `docs/PULL_REQUEST_TEMPLATE*`,
  `.gitlab/merge_request_templates/`, or the forge's equivalent).
- Enough surrounding code to judge changes in context — review the diff, but
  read the touched files where the diff alone is ambiguous.

## 3. The checklist

Grade every finding into one of three tiers:

- **Blocker** — would reject the CR: broken logic, failing/absent CI, missing
  tests for changed behaviour, secrets in the diff.
- **Should fix** — expect it fixed before merge, but wouldn't die on the hill:
  lint violations, swallowed errors, misleading names, stale PR description.
- **Nit** — take it or leave it: minor naming, comment polish, small style
  points. Prefix with "Nit:" so it's skimmable.

The tiers listed per check below are defaults — use judgement when the impact
is clearly higher or lower.

### Naming (Should fix / Nit)

Names must be meaningful and follow the language's conventions — Python things
pythonic (`snake_case`, no Java-style getters), Java things Java-ish
(`camelCase`, conventional bean names), and so on for each language.

The bar: **would a reader pause or guess wrong?** Flag names that mislead,
over-abbreviate, or say nothing (`data2`, `tmp`, `handleStuff`, `mgr`). Stay
silent on names that are merely improvable — do not carpet the review with
naming nits. `i`/`j` are fine for simple loop counters; single letters are fine
where convention blesses them (`e` in a short except clause, `k, v` over items).

### Magic numbers (Should fix; Blocker when values must agree)

Steve's pet hate, so always check. Flag any bare literal whose meaning a reader
has to guess or look up: exit codes, HTTP or status codes, timeouts, retry
counts, thresholds, sizes, offsets, and magic strings such as states or mode
names. Ask for a named constant defined once, in the language's idiom: shell
`readonly NAME=3`, Python a module-level `UPPER_CASE` (`Final`, or an `IntEnum`
for a family of codes), JS/TS `const`, and so on.

- **Blocker** when the same literal has to agree in more than one place, such
  as a script that `exit 3`s and a CI workflow that checks `-eq 3`, or a
  producer and consumer that each spell out the same status string. They drift
  apart silently. Ask for one definition that every side reads (a sourced
  `exit_codes.sh`, a shared constants module).
- Also flag a named constant that is defined and then bypassed with the bare
  value elsewhere in the diff.
- **Not magic:** `0` and `1` as plain counting or identity values, idiomatic
  shell `return 0`/`return 1` in a yes/no function, and test data where the
  literal is the example under test. Asserting against a contract (exit
  status, HTTP code) is not test data: use the code's named constant.
- **Placement (Should fix):** flag a constant the diff defines partway down a
  module, beside the function that uses it. Constants belong in the block
  near the top, below the imports and `__all__`, or in the project's
  constants module. The only exception is a value computed from a function or
  class in the same file, which has to follow its definition. Existing
  mid-file constants are not this diff's to fix, but say so if the diff copies
  one.

### Lint & static analysis (Should fix; Blocker if CI enforces it)

If the repo has lint/format/type-check config, the diff must come up clean
against it:

- Run the configured tools **locally on the changed files** (e.g.
  `ruff check`, `eslint`, `mypy`, `golangci-lint run`, `mvn checkstyle:check`)
  and report violations with file:line.
- **CR mode caveat**: local tools see the checked-out working copy, not the
  CR. Only run them if the working copy is clean and you have checked out the
  CR's code (`gh pr checkout <n>`, `glab mr checkout <n>`, or the VCS
  equivalent; return to the original branch afterwards). If the working copy
  is dirty or checkout isn't possible, skip local analysis, rely on CI, and
  say so.
- In CR mode, **also** check CI lint jobs — a local pass with a red CI lint
  job (or vice versa) is itself a finding.
- Respect the repo's config files; do not impose rules the repo hasn't adopted.
- If tools can't run locally (missing deps, no environment), say so and rely on
  CI rather than guessing.

### CI (Blocker) — CR mode only

The forge's checks (`gh pr checks`, `glab ci status`, pipeline status via the
forge API) must be green. Failing checks are a Blocker; pending checks mean
the review verdict is provisional — say so. No CI configured at all is worth a
Should-fix note suggesting some.

### CR description (Should fix) — CR mode only

The description must be accurate and match the actual diff — flag descriptions
that describe changes not present, or miss significant changes that are. If
the repo has a CR template (`.github/PULL_REQUEST_TEMPLATE*`,
`.gitlab/merge_request_templates/`, or the forge's equivalent), the
description should follow it, with sections actually filled in rather than
left as boilerplate.

### Testing (Blocker when behaviour changed)

- Code changes must come with test changes in all but the rarest cases
  (pure comment/doc changes, mechanical renames). Changed behaviour with
  untouched tests is a Blocker — either the tests are missing or they weren't
  actually exercising the code.
- If the repo has no tests for the touched area, suggest specific ones where
  applicable.
- `boundary-testing` owns the rule for what a test should drive and which
  external systems to fake, and its own table covers Python. Use
  [references/test-frameworks.md](references/test-frameworks.md) to extend that
  rule to the other languages it does not cover — it lives alongside this
  SKILL.md in the skill's own directory, not in the repo under review. If the
  stack in the diff appears in neither, search the web for a mature,
  well-rated option before recommending anything. Flag hand-rolled mock
  scaffolding where a standard library would make the tests cleaner.

### Style (Nit)

Match the language's idioms and norms — comprehensions over index loops in
Python, streams where natural in Java, early returns over arrow-shaped nesting.
But be lenient on dogma that doesn't earn its keep: 80-char lines, one-class-
per-file zealotry, cargo-culted patterns. If the linter doesn't care and it
reads fine, let it go.

### Comments (Should fix / Nit)

- Convoluted blocks — dense logic, non-obvious algorithms, workarounds — should
  carry a comment explaining the **why**, not the what.
- Flag comments that merely repeat the code (`# increment counter`), and
  comments the diff has made stale or wrong (worse than no comment).

### Docstrings (Should fix)

Always check: every function, method and class the diff adds or changes has a
docstring, private helpers (`_name`) and nested functions included. Steve's
rule, not a style preference.

- Match the style the codebase already uses (Google, NumPy, reST, JSDoc,
  rustdoc). Where it documents arguments, returns and raised errors, a new
  function does the same once it has more than one line to say.
- A docstring the diff has made wrong (renamed argument, changed return,
  removed behaviour) is worse than none: Should fix.
- **Tooling is a suggestion, never a requirement.** If the repo has no
  docstring check, you may add one Nit per review naming the tool for its
  language, below. Say when that tool only covers public names. Never raise it
  as Should fix or Blocker, and never repeat it per finding.

  | Language | Tool and setting | Private helpers? |
  | --- | --- | --- |
  | Python | pylint `missing-function-docstring` and `missing-class-docstring`, with `no-docstring-rgx = ^test_` in place of the `^_` default | Yes |
  | Python | ruff / pydocstyle `D1xx` | No, public only |
  | JS / TS | eslint-plugin-jsdoc `jsdoc/require-jsdoc`, with `MethodDefinition`, `ArrowFunctionExpression` and `ClassDeclaration` switched on in `require` | Yes, unless `publicOnly` is set |
  | Rust | `missing_docs` plus clippy `missing_docs_in_private_items` | Yes |
  | Java | Checkstyle `MissingJavadocMethod`, scope `private` | Yes |
  | Go | revive `exported` | No, exported only |
  | Kotlin | detekt `UndocumentedPublicFunction` | No, public only |
  | Shell | none standard | No |
- **Optional for test cases:** a test method or function (`test_*`, or the
  framework's equivalent) may have one but need not; never flag a missing one.
  Everything else in a test file, such as fixtures, fakes and helpers, needs
  one like any other function. Generated code is exempt.

### Spelling & grammar (Should fix / Nit)

- Typos in **identifiers and public API names** are Should fix — they
  propagate into every call site and haunt the codebase forever
  (`recieve`, `seperate`, `initalize`).
- Typos and grammar slips in comments, docstrings, docs, log messages, and
  the CR description are Nits — flag them, but briefly.
- **User-facing strings** (UI text, error messages shown to end users) get the
  Should-fix bar: those typos ship.
- Match the dialect the codebase already uses (British vs American English);
  don't flag consistent use of either.

### Security basics (Blocker)

Cheap to check, embarrassing to miss: credentials/API keys/tokens committed in
the diff, obvious injection (string-built SQL/shell commands from user input),
disabled TLS verification, secrets logged.

### Error handling (Should fix)

Swallowed exceptions, bare `except:`, ignored error returns, missing cleanup
(unclosed resources where a context manager / try-with-resources / defer
belongs), errors caught and reduced to a log line where the caller needed to
know.

### File writes (Should fix)

Code must not write important files in place — a crash, kill, or full disk
mid-write leaves a truncated or corrupt file behind. Flag direct writes to
config, state, data, or output files that other code (or a later run) reads.
The pattern to demand: write to a temporary file **on the same filesystem**
(same directory is the easy way), then atomically move it into place
(`os.replace` in Python, `rename(2)` semantics generally — not a cross-device
move, which is a copy and not atomic). Where durability matters, fsync before
the rename. Use the language's tempfile facility (`tempfile.mkstemp`,
`os.CreateTemp`, `Files.createTempFile`) rather than hand-rolled `.tmp`
names. Be pragmatic: scratch files, logs, and append-only streams don't need
this — files whose partial state would break something do.

If the CR does several unrelated things or is too large to review honestly,
say so and suggest how to split it. Review what's there anyway — flagging size
is not an excuse to skim.

### Dead code & debug leftovers (Should fix)

Commented-out blocks, stray `print`/`console.log`/debug logging, leftover
`TODO remove`, unused imports and variables the linter didn't catch.

### DRY (Should fix / Nit)

Flag copy-paste duplication the diff introduces — within the diff itself, or
duplicating an existing helper the author apparently didn't find. Apply the
rule of three: two similar blocks may be coincidence; don't demand premature
abstractions that make the code harder to read than the duplication did.

## 4. Report

Structure the review as:

1. **Verdict** — one line: approve / approve with nits / request changes, plus
   a one-sentence summary of the change as you understood it.
2. **Blockers**, **Should fix**, **Nits** — in that order, each finding with
   `file:line` and, where useful, a concrete suggested fix. Omit empty tiers.
3. **Skipped checks** — anything not run (no CI in local mode, linter couldn't
   execute) so the human knows what's still unverified.

Be specific and honest: if the change is good, say so briefly and don't
manufacture findings to look thorough. If nothing survives, an approval with
zero findings is a valid review.

## 5. Posting the review (CR mode)

Nothing gets posted without the human seeing it first — **no exceptions**:

1. **Preview first, always.** Show the exact content that would be posted:
   the review summary/verdict, and every inline comment with its
   `file:line` anchor and full body, formatted as it will appear on the forge.
2. **Wait for explicit approval.** Only post after the human confirms; apply
   any edits they ask for and re-show anything that changed materially. If
   they don't want it posted, the terminal review from section 4 stands on
   its own.
3. **Post findings as inline comments**, anchored to the relevant diff line —
   not as one monolithic comment. Submit everything as a single review so it
   arrives as one notification. On GitHub:

   ```bash
   # event is APPROVE / REQUEST_CHANGES / COMMENT per the verdict
   gh api repos/{owner}/{repo}/pulls/{n}/reviews \
     -f body='<summary + any findings that have no diff anchor>' \
     -f event='COMMENT' \
     -f 'comments[][path]=<file>' -F 'comments[][line]=<line>' \
     -f 'comments[][side]=RIGHT' -f 'comments[][body]=<finding>' ...
   ```

   Equivalents for GitLab, Gitea/Forgejo, Bitbucket, and others are in
   [references/tools.md](references/tools.md). Where the forge has no inline
   review support (SourceForge, plain patch/email workflows), fall back to a
   single structured comment or a reply quoting the relevant hunks — still
   previewed and approved first.

   Inline comments can only attach to lines present in the diff; findings
   about untouched code, or repo-wide points (missing CI, CR size), go in the
   review body instead. Prefix nits with "Nit:" in the comment body so the
   author can triage at a glance.
