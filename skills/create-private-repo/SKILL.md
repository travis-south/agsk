---
name: create-private-repo
description: Create a private, locked-down GitHub repository from a two-word abbreviation of its description, then clone it to a specified folder.
---

# Create private repo

1. Get the repository description and the exact local destination folder. If either is missing, ask for it. Take the first two letters of each of the first two words in the description, lowercase them, and concatenate them (`movie downloader` → `modo`). If either word has fewer than two letters, ask for a different description.
2. Check `gh auth status`, identify the authenticated user with `gh api user --jq .login`, and check the destination folder and whether `<login>/<name>` already exists. Stop before creating anything if authentication fails, the folder contains files, or the name is taken. Ask for a different description when the name is taken; keep the naming rule.
3. Run `gh repo create <login>/<name> --private --description <description> --add-readme`. The README carries the description and creates the default branch the rulesets need.
4. Lock the repository down, in this order:
   - Squash-only merges: `gh repo edit <login>/<name> --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false --delete-branch-on-merge`.
   - Dependabot: `gh api -X PUT repos/<login>/<name>/vulnerability-alerts`, then `gh api -X PUT repos/<login>/<name>/automated-security-fixes`.
   - Read-only Actions token: `gh api -X PUT repos/<login>/<name>/actions/permissions/workflow -f default_workflow_permissions=read -F can_approve_pull_request_reviews=false`.
   - Rulesets: create both [rulesets](#rulesets) with `gh api -X POST repos/<login>/<name>/rulesets --input -`.
5. Run `gh repo clone <login>/<name> <destination-folder>`. If any step after creation fails, keep the repository and report its URL, what was applied, and the error, so the user can retry without creating another repository.
6. Verify, with each check passing:
   - `gh repo view <login>/<name> --json visibility,squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed,deleteBranchOnMerge` shows `PRIVATE`, squash only, and branch deletion on merge.
   - `README.md` in the clone contains the description.
   - `gh api repos/<login>/<name>/rulesets` lists both rulesets, or the free-plan fallback is in place.
   - The destination has its `origin` remote.

   Return the repository URL, the absolute local path, and every setting GitHub refused.

## Rulesets

`signed-commits` makes every branch accept only signed commits. GitHub signs its own squash merges, so they pass:

```json
{"name":"signed-commits","target":"branch","enforcement":"active",
 "conditions":{"ref_name":{"include":["~ALL"],"exclude":[]}},
 "rules":[{"type":"required_signatures"}]}
```

`protect-default` lets changes reach the default branch only through a squash-merged pull request, and blocks force pushes and deletion. It requires zero approvals because a solo owner cannot approve their own pull request. The repository admin role (`actor_id` 5, the owner) may bypass it on pull requests only, so the owner can merge a pull request past unmet rules but still cannot push straight to the default branch:

```json
{"name":"protect-default","target":"branch","enforcement":"active",
 "bypass_actors":[{"actor_id":5,"actor_type":"RepositoryRole","bypass_mode":"pull_request"}],
 "conditions":{"ref_name":{"include":["~DEFAULT_BRANCH"],"exclude":[]}},
 "rules":[{"type":"deletion"},{"type":"non_fast_forward"},{"type":"required_linear_history"},
  {"type":"pull_request","parameters":{"allowed_merge_methods":["squash"],"required_approving_review_count":0,
   "dismiss_stale_reviews_on_push":true,"require_code_owner_review":false,
   "require_last_push_approval":false,"required_review_thread_resolution":true}}]}
```

**Free-plan fallback.** On GitHub Free, private repositories reject rulesets with HTTP 403. When that happens, run `git -C <destination-folder> config commit.gpgsign true` after cloning. Then report that signed commits, pull-request-only changes, and force-push protection apply locally only, and that GitHub enforces them only once the account upgrades to Pro.
