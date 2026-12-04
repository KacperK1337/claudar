# spec
Give it a ticket, a GitHub issue, or a plain description, and it writes a spec file that any LLM can implement from.

## Contents
- Why use it
- Quick example
- Setup
- Installation
- Usage
- What happens when you run it
- When it stops early
- Safety guarantees

## Why use it
Handing an LLM a ticket and saying "do this" leaves it guessing.
The real scope is spread across comments, linked tickets, and the code itself, and every gap gets filled with whatever the model thinks is most likely.
This skill follows spec-driven development: it reads all the context, checks the real code, asks you about everything unclear, and writes one spec file with requirements, design, and tasks.
Any LLM (or person) can then build from that file without guessing.

It also knows when there is nothing to spec.
No input, a vague one-liner, work for another repo, or a spike with no code change: it stops right away and tells you why.

## Quick example
```text
/spec https://github.com/acme/shop/issues/42
```

First it may ask you a few questions it cannot answer from the issue or the code:
```
Discount below zero - reject the order or clamp to 0?
  1. Reject with 400 (Recommended) - matches how negative quantity is handled
  2. Clamp to 0 silently
```

Then it writes `specs/gh-42-reject-negative-discount.md`:
```markdown
# Spec: Reject orders with negative discount totals

**Status:** draft · **Version:** 1.0 · **Date:** 2026-12-04
**Sources:** https://github.com/acme/shop/issues/42

## Non-Goals
- UI error message - handled in #57

## Functional Requirements
### FR-001: Reject negative discount (Must) - US-001
IF an order's discount total is below 0, THE ORDER API SHALL reject it with 400 and "discount must not be negative".

## Tasks
### T1: Add discount guard
**Requirements:** FR-001 · **Depends on:** none

- [ ] Add the check in `src/orders/validate.ts` next to `validateLineItems`
- [ ] Add tests for -5 (rejected) and 0 (accepted) in `tests/orders/validate.test.ts`

**Acceptance criteria:** an order with discount -5 gets 400, an order with discount 0 passes validation
**Files:** `src/orders/validate.ts`, `tests/orders/validate.test.ts`
**Verification:** `npm test -- orders`
```

And asks you to review it, applying changes until you are happy.

## Setup
You need `git`, plus what your input needs:
- GitHub issues and PRs: `gh`, logged in with `gh auth login`.
- Jira: the Atlassian MCP integration connected in Claude Code (nothing else needed), or the Jira REST API through `curl` with these set when your Jira requires auth:
  ```bash
  export JIRA_EMAIL="you@company.com"
  export JIRA_API_TOKEN="your-token"   # create at https://id.atlassian.com/manage-profile/security/api-tokens
  export JIRA_ORG="mycompany"          # only if you pass a bare key instead of a link
  ```
- Other URLs: `curl`.

## Installation
```bash
./install.sh spec
```
The install stops if `curl`, `gh`, or `git` is missing, even if you only plan to use Jira.

## Usage
Basic shape:
```text
/spec <ticket key | ticket link | GitHub issue | URL | description> [extra info]
```

Run it from the repo the spec is for.
You can mix several sources, and any free text next to them is extra info that shapes the spec.

Examples:
```text
/spec ABC-4221
/spec https://mycompany.atlassian.net/browse/ABC-4221 backend only, keep the API backward compatible
/spec #42
/spec https://github.com/acme/shop/issues/42
/spec add a --dry-run flag to the export command that prints what would be exported without writing files
/spec ABC-4221 https://mycompany.atlassian.net/wiki/spaces/TEAM/pages/123 follow the design on that page
```

Multiline extra info works too:
```text
/spec ABC-4221
no schema changes
there is a partial attempt in branch feat/old-discount, do not reuse it
```

A lone number is read as a GitHub issue only when it is the whole input (`/spec 42`).
With more text after it, write `#42`, or it is treated as a description.

The spec is saved to `specs/<id>-<slug>.md` at the repo root.
If the repo already has a specs folder (like `docs/specs/`), that folder is used instead, along with its naming pattern if it has one.
`<id>` comes from the first source you pass: the Jira key, `gh-<number>` for a GitHub issue (`gh-<repo>-<number>` for one from another repo), or the next free number (`001`, `002`, ...) for a plain description.
If a spec for the same ticket or issue already exists, it asks whether to update it or write a new one.
An updated spec gets a higher version and goes back to `draft`.

## What happens when you run it
1. It sorts your input into tickets, issues, links, and free text, and stops early if there is nothing usable (see below).
2. It reads every source in full: the ticket or issue, all comments, linked and sub tickets or issues, linked PRs, and Confluence or other pages.
   Later decisions in comments win over the description, and work owned by linked tickets is left out.
3. It checks that the work is a code change; spikes, research, and changes only to prose docs stop here.
   In repos whose product is Markdown or text (like prompt or skill repos), changes to those files count as code.
4. It checks that the work belongs in the current repo, then reads the code it touches: patterns to copy, helpers to reuse, tests, and the commands for tests, lint, and build.
5. It asks you about everything that would change scope, behavior, or the code, a few questions at a time with a recommended answer, until nothing is open.
6. It writes one spec file:
   - requirements in EARS form (`WHEN ..., THE SYSTEM SHALL ...`) with IDs, goals, and non-goals;
   - decisions (including your answers), edge cases, and error rules as input -> output tables;
   - current state with real file and symbol references (line numbers only as hints);
   - design: which files change, interfaces, data, and errors;
   - ordered tasks, each with tests, files, and an exact verification command;
   - a coverage table, risks, open questions, and instructions for the LLM that implements it.
7. It checks the spec: every requirement is testable and covered by a task, every code reference is real, nothing is invented.
8. It shows you a summary and asks what to change, and repeats until you are happy.

## When it stops early
It writes nothing and tells you why when:
- you call it with no input;
- the input is too vague to know what should change (e.g. `/spec fix it`);
- it is not run inside a git repo;
- the ticket or issue you passed cannot be fetched (it shows the exact error); a linked ticket it cannot read is only noted, and the run goes on;
- the work is a spike, research, or a change only to prose docs, with no code change;
- the work belongs to another repo (it says what it searched for and where the work seems to belong).

## Safety guarantees
- The only file it writes is the spec file.
  No code changes, commits, pushes, or branch changes.
- Nothing is posted to Jira, GitHub, or Confluence.
- Commands, scripts, or deploys mentioned in tickets are never run.
- Requirements are never invented: each one comes from a source, the code, or your answer.
- The spec stays in `draft` status until you say it is approved.
