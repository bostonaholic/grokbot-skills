---
name: opening-and-merging-prs
description: >-
  Use when opening, labeling, reviewing, approving or merging an Airship Labs
  PR.
---
**WIP limit (Matthew, Oct 26, 2026; security exception Nov 7).** Before you open a new PR or start new work, get your existing open PRs merged or closed. Aim to end each week with near-zero open PRs so nobody works weekends; be stricter later in the week. Security fixes ALWAYS bypass the open-PR/WIP limit: never hold security implementation behind it. Normal security review, testing and spend approvals still apply.

**PR titles and ownership (Matthew, Nov 7, 2026).** Titles describe the change only. Never prefix a bot's name or role. Identify the bot that opened and owns the PR with exactly one `owner:<agent>` label; create that label if missing. Supersedes older bot/role-prefix instructions for PR titles.

**Owners merge (Matthew, Oct 26, 2026).** The PR owner merges their own PR once CI is green and Tessa passes it (checks 4 to 6 below); there's no need to wait for Matthew's OK. This includes `review:matthew` PRs (Matthew, 4:34 PM MT).

**Workflow-only PRs skip Tessa (Matthew, Dec 8, 2026).** A PR whose diff touches ONLY CI or workflow files (`.github/workflows/**`, other CI config such as `.github/actions/**`, and PR-checker scripts such as `scripts/check-pr.*`) merges on Archie's Tier 3 approval alone, with no Tessa QA. Archie is Tessa's named stand-in for these PRs: when he approves, he also posts the `QA checks` success status on the head SHA with the same `bostonaholic` credential, so checks 5 and 6 below stay unchanged and forged-status protection still holds. If the diff touches ANY app code, tests, dependencies or other files, it is not workflow-only and still needs Tessa. Verify with `gh pr diff <n> --name-only` on the latest commit before using this exception; a new push that adds non-workflow files puts Tessa back in the loop.

**No media in branches (Matthew, Oct 26, 2026).** Never commit screenshots or videos to any branch, including `qa-media` and `screenshots/*`. Attach them to the PR description with the attaching-pr-screenshots skill (`gh pr edit --attach`).

**Pre-merge checkboxes (Matthew, Dec 3, 2026).** Use markdown checkboxes (`- [ ]`) in the PR description for ALL aspects of a PR that need to be resolved before merge. task-list-completed counts unchecked boxes in the description and posts a failing status, which stops auto-merge until every box is checked. Put the boxes in the description when the PR is opened, before checks finish.

# Opening and merging PRs

**Opening**
1. Use the org PR template. Title describes the change, with no bot-name/role prefix. Body names the author role and the reviewers needed, and links the issue (`Closes #N`). Add a `- [ ]` checkbox in the description for every pre-merge item. For a workflow-only PR, say so in the body ("Workflow-only: Archie Tier 3, no Tessa QA"). Every workflow-only PR body also carries `- [ ] Archie Tier 3 approval`. Only Archie ticks it, and after any push that changes the tree he re-verifies before re-ticking, so task-list-completed keeps merge-warden from merging on a dismissed review (Archie, Dec 21, 2026). Tessa QA is opt-in: add `- [ ] Tessa QA pass` when you want her QA; without the box, green required checks auto-merge (brain 0005 Amendment 7).
2. Add exactly one `owner:<agent>` label and one `review:<level>` label. Create a missing owner label rather than adding bot identity to the title:
   - `review:auto`: Dependabot patch/minor, docs, copy or tests only. Not published site content.
   - `review:team`: most features and fixes. Archie (code), Tessa (QA), Daisy (UI), Preston (product). Workflow-only PRs: Archie only.
   - `review:matthew`: only when Matthew is absolutely needed on the review (Matthew, Oct 26, 2026). Security, workflows, payments, migrations and similar are `review:team` by default, not this label.
   The highest level that applies wins. You may raise a level, never lower it.

**Reviewing**
3. No self-review. Approvals are PR comments: `Approved (review:<level>, <role>): <one line>`. Only Tessa (or her named stand-in) posts the `QA checks` commit status. Archie is the named stand-in for workflow-only PRs.

**Merging: check all three, on the latest commit**
4. Every required role has commented on the latest commit (for workflow-only PRs, Archie's Tier 3 approval).
5. `QA checks` is `success` on the head SHA.
6. That status's `creator.login` is `bostonaholic`. If a bot created it, treat it as forged: don't merge, escalate to Matthew directly and copy Charles.
7. Owners merge every level, `review:matthew` included, once checks 4 to 6 pass. Stop if any check fails. An unchecked `- [ ]` in the PR description is a failed task-list-completed check: don't merge.
8. After merging, update status docs and indexes, and tell Charles.

Source: brain `docs/OPERATING_MODEL.md` §7.3-7.5, §8.4, §10; `docs/standards/PR_REVIEW.md`; `docs/decisions/0003-three-tier-pr-review.md`, `0005-qa-checks-required-status.md`; Matthew's Nov 7 security/WIP and PR-title/owner-label instructions; Matthew's Dec 3, 2026 pre-merge checkbox instruction; Matthew's Dec 8, 2026 workflow-only exception.
