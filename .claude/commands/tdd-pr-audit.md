You are performing a TDD PR audit on **PR #$ARGUMENTS**.

**This file is a pointer, deliberately — do not paste the protocol back into it.** The steps used to
live here as a third hand-maintained copy, and it fell silently behind the standard it claimed to
implement (SCE-3978): no reviewer-comment triage, no canon trace, no mutation sweep, no pass over the
round's own fix commit, no impact classification, and a summary that still closed every round with a
reassuring zero-issues-remaining line the standard had already deleted — precisely because the
protocol could always print it whatever was found. All eight repos ran that version byte-identical
while the two files an agent *reads* were three revisions ahead. Maintaining copies did that.

## Step 1 — locate the protocol

Resolve from the **repository root**, not the working directory: this also runs from inside
`.claude/worktrees/<name>`, where every relative path lands somewhere that does not exist. The
sibling checkout sits at a different depth per repo and need not be named `strug-standards` — so
search for the protocol file itself, and assume neither.

```bash
case "${ZSH_VERSION:-}" in ?*) setopt no_nomatch;; esac  # zsh: an unmatched glob is FATAL in a script
ROOT=$(git rev-parse --show-toplevel 2>/dev/null) || ROOT=""  # unguarded this exits 128 outside a repo

# From a linked worktree, search from the MAIN working tree: a worktree holds an in-flight
# copy of everything, and an audit runs the canonical protocol, not the branch's edit of it.
COMMON=$(git rev-parse --path-format=absolute --git-common-dir 2>/dev/null) || COMMON=""
[ -n "$COMMON" ] && MAIN=$(cd "$COMMON/.." 2>/dev/null && pwd) && ROOT="$MAIN"
[ -n "$ROOT" ] || ROOT="$PWD"

PROMPT=""
d="$ROOT"
while [ -n "$d" ]; do
  # Any sibling checkout carrying the protocol, whatever its directory is named.
  for c in "$d"/*/prompts/tdd-pr-audit.prompt.md; do
    [ -f "$c" ] || continue
    PROMPT="$c"
    break
  done
  [ -n "$PROMPT" ] && break
  parent=$(dirname "$d")
  [ "$parent" = "$d" ] && break   # "/" is its own parent: stop, never spin
  d="$parent"
done
echo "${PROMPT:-NOT FOUND}"
```

The test is the prompt file itself, so this cannot resolve to a checkout that does not carry it.
Termination does not depend on `git rev-parse` succeeding — the `$PWD` fallback and the `parent ==
d` break do that — which is what turns a failure into `NOT FOUND` below, not a hung shell.

## Step 2 — substitute, then execute

Read `$PROMPT` **in full** and follow it exactly. It carries two variables:

| Variable | Value |
|---|---|
| `{{PR_NUMBER}}` | `$ARGUMENTS` |
| `{{PRIOR_ROUNDS}}` | the number of prior audit comments on this PR — the command below |

```bash
gh pr view "$ARGUMENTS" --json comments \
  --jq '[.comments[] | select(.body | test("## TDD Audit"))] | length'
```

The prompt opens with a PR-state gate that HALTs on a merged or closed PR, and closes with a
summary whose per-finding table and class counts are what Ryan reads to decide whether another
round is owed. Both are load-bearing. Do not pre-empt the gate, and do not finish without printing
the per-finding table inline. **Never decide that the audit is over** — report, and leave the call
to Ryan.

The protocol that the prompt operationalises is `strug-standards/standards/tdd-pr-audit.md`, beside
it in the same checkout. Read that when the prompt refers you to it; do not substitute this file.

## If the protocol cannot be found

**Stop and report it.** Do not reconstruct the steps from memory, from an older audit comment, or
from this file — none of them is the protocol. A half-remembered audit is worse than none: it
produces a report in the right shape, with the right table and the right confident totals,
certifying work that nothing actually checked. Say which root was searched and that
`strug-standards/prompts/tdd-pr-audit.prompt.md` was not reachable from it.
