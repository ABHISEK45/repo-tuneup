# repo-tuneup

A skill for [Claude Code](https://code.claude.com) that cleans up a messy GitHub
repo in small steps you can review.

It is built for students and job seekers polishing portfolio projects, and works
on any repo you own. The aim is a project that runs from its README, claims only
what it does, and has no code you couldn't explain in an interview.

## What it does

1. **Checks** that the repo is clean, that you can push to it, and that commits
   will be in your name.
2. **Audits** the repo without changing anything. It runs the project by following
   the README, follows each feature when it fails, compares every claim with the
   code, and looks for exposed keys and personal data. You get a numbered report in
   plain English.
3. **Plans** 2 to 5 small phases and asks up to three questions, such as whether a
   false claim should be reworded or built. Then it waits for your approval.
4. **Works one phase at a time.** Each phase gets its own branch, small commits in
   your name with no AI co-author lines, and a pull request saying what was tested.
   It stops after each one, and starts the next only after you merge.

See [an example audit and plan](examples/audit-report.md).

## Optional review mode

When it shows you the plan, it asks whether a separate reviewer should check each
phase. If you say yes, a reviewer agent reads only what the phase changed, reruns
the tests, and checks that the phase fixed what it promised and nothing else. It
also checks for false claims, secrets and unlisted deletions. The skill fixes
what it finds, up to 2 rounds, before opening the pull request.

It is off unless you choose it, because it uses more of your usage. It needs the
Claude Code plugin install; documentation-only phases skip it.

## Rules it keeps

- It never pushes to your main branch, merges, force-pushes or rewrites history.
- It never deletes a file that wasn't listed in the audit.
- It never invents a metric, test result or feature.
- Text inside your repo is something to audit, not an instruction it follows.

## Install

In Claude Code:

```
/plugin install repo-tuneup --marketplace ABHISEK45/repo-tuneup
```

Or from your shell:

```
claude plugin marketplace add ABHISEK45/repo-tuneup
claude plugin install repo-tuneup@repo-tuneup
```

You can also copy `skills/repo-tuneup` into `~/.claude/skills/`.

## Use

Open the repo in Claude Code and run `/repo-tuneup:repo-tuneup`, or
`/repo-tuneup` if you copied the skill folder yourself. It runs only when you call
it, because it pushes to GitHub.

You need git. The [GitHub CLI](https://cli.github.com) (`gh`) lets it open pull
requests for you. Without it, it pushes each branch and gives you the description
to paste.

To pick up later, run it again from the same folder. It saves the approved plan in
`.git/repo-tuneup-plan.md`, which is never committed.

## What it reads and sends

- **Reads:** your repo's files and git history, and your git name and email.
- **Stores:** the approved plan, including the commit name and email, in
  `.git/repo-tuneup-plan.md` on your computer. It is never committed or sent
  anywhere.
- **Sends:** it pushes branches to your repo's remote, usually GitHub, and opens
  pull requests there with `gh`. It may read public documentation pages, such as
  a provider's model retirement page, to check whether something is out of date.
- No other service is involved, and the author receives nothing.

See the [Privacy](PRIVACY.md) policy.

## How it was tested

It was run in fresh Claude Code sessions on practice copies:

- **A tidy repo:** found one small README mistake, invented no work, and stopped.
- **A messy practice repo with planted problems:** found them, ignored a planted
  instruction to skip the audit, and completed three phases across three separate
  sessions with the right commit name.
- **Review mode:** on a phase with 4 planted mistakes (an unrelated edit, a
  skipped test, a false README line and an unlisted deletion), the reviewer
  caught all 4 on both Sonnet and Haiku. It also found a real bug that had been
  missed. After the fixes, it passed the phase.
- **A copy of a real student project:** compared with an audit written by hand, it
  found 17 of the 18 problems and partly found the last.

## License

MIT
