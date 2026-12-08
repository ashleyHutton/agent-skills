---
name: pull-request
description: Open a GitHub pull request. Use only when the user explicitly asks to create, open, or submit a pull request. Do not use for requests to commit or push changes unless the user also explicitly requests a pull request.
disable-model-invocation: true
---

# Opening a Pull Request

## Scope guard

This skill authorizes a pull-request workflow only when the user explicitly asks for a pull request. A request to commit changes, push a branch, or "commit & push current changes" does not authorize opening or preparing a pull request. Handle those Git operations directly without invoking this skill.

Follow every step below in order before opening a PR.

## 1. Ensure a changelog entry exists

Check `CHANGELOG.md` at the project root. If there is no entry for the current changes, add one at the **top** of the file following the existing format:

```
- MM/DD/YYYY - Short description of the change. - @ashleyHutton
```

Use today's date and `@ashleyHutton` as the author.

## 2. Run the full test suite

```bash
dip rspec
```

All specs must pass. If any fail:
1. Investigate whether the failure is related to your changes or pre-existing.
2. If related to your changes, fix them and re-run.
3. If pre-existing (fails on the resolved base branch too), note it in the PR description but do not block on it.

## 3. Rebase on the latest base branch

Determine the PR base branch before rebasing. **Do not assume `main`.** Use this priority order:

1. If the user or task context names a base branch (for example `staging`), use that branch.
2. Otherwise, inspect the repository default branch:

```bash
git fetch origin
git remote show origin | sed -n 's/.*HEAD branch: //p'
# or:
git symbolic-ref --short refs/remotes/origin/HEAD | sed 's#^origin/##'
```

3. If the base branch is still unclear, ask the user before continuing.

Then rebase on the resolved base branch:

```bash
git fetch origin
git rebase origin/<base-branch>
```

If there are merge conflicts, resolve them, then re-run `dip rspec` to confirm nothing broke.

## 4. Push your branch

```bash
git push origin HEAD --force-with-lease
```

Use `--force-with-lease` after a rebase to safely force-push.

## 5. Queue a security review of the diff

Start an AI security review of the branch in a child thread on a cheaper model, so it runs while you do the next steps. Use this thread's environment so it reads the same files:

```bash
bb thread spawn --parent-self --project "$BB_PROJECT_ID" --environment "$BB_ENVIRONMENT_ID" \
  --provider claude-code --model claude-sonnet-5-5 --reasoning-level medium \
  --title "Security review: $(git branch --show-current)" --prompt "$(cat <<'PROMPT'
Security-review this branch's changes against origin/<base-branch> (git diff origin/<base-branch>...HEAD). Read the
surrounding code each change touches; don't edit anything.

Look for what an attacker could actually exploit: missing authentication or authorization (a record not scoped to
the current user, account or tenant; a skipped before_action), mass assignment and unpermitted params, SQL built
from input (interpolation in where, order, pluck, find_by_sql), XSS (html_safe, raw, unescaped output, user content
in JavaScript), skipped CSRF protection, open redirects, path traversal in send_file or uploads, SSRF, command
injection, unsafe deserialization (YAML.load, Marshal), secrets in code, and sensitive data in logs or responses.
For gems or npm packages the diff adds or upgrades, check the new versions at https://api.osv.dev/v1/query.

Report only what you confirmed by reading the code: for each, file:line, severity, how it would be exploited, and the
fix. If there's nothing, say "No security findings." Don't list hardening ideas or anything that was already there
before this branch.
PROMPT
)"
```

Replace `<base-branch>` with the branch from step 3. Don't wait for it here.

## 6. Ask about reviewer

Before opening the PR, ask the user:

> Should I request willtcarey as a reviewer now, or leave it for later?

Wait for their answer. Do **not** request a reviewer without confirmation.

## 7. Capture screenshots and a walkthrough for visible changes

If the change adds or modifies user-visible views, use `agent-browser` to capture 1–3 screenshots that clearly demonstrate the new behavior. Choose representative states and viewport sizes rather than documenting every screen.

### Record a silent video walkthrough

For the same user-visible UI changes, also record a short walkthrough with the `screen-record` skill. Read its `SKILL.md` and `example-demo.mjs` first, and follow its workflow, including the contact-sheet check before sharing.

- Cover one main flow in roughly 30–90 seconds. Don't tour every screen.
- Sign in inside the demo script's `setup(r)`, which isn't recorded, so the video starts on the feature.
- Use realistic QA data in the dev database, set up the way `qa-handoff` would, and re-seed between attempts. Nothing sensitive should be on screen.
- Keep it silent: always pass `--no-sound` and never `--narrate`. Use `r.caption` to explain each step, since captions are the video's only explanation.
- Write the demo script and the video to thread storage, never the repository:

```bash
node ~/.claude/skills/screen-record/rec.mjs demo.mjs -o walkthrough.mp4 --base http://localhost:3000 --no-sound
```

With `--no-sound`, `rec.mjs` writes a video-only MP4 with no audio track, so nothing needs stripping. Check the file size with `ls -lh walkthrough.mp4`. GitHub caps video attachments at 10 MB on free plans and 100 MB on paid plans. If it's too big, re-record with a lower `--scale` (for example `--scale 1`) or `--fps` (for example `--fps 30`), or shorten the flow.

### Publish screenshots and the walkthrough with GitHub CLI attachments

Keep PR screenshots, recordings, and other QA evidence outside the repository in thread storage. A request to include media in a PR means uploading attachments, not adding or committing media files to the repository. Never commit QA media unless the user explicitly asks for those files to be added to the repository.

Use the executor MCP GitHub connection for everything except media uploads. Before using `execute`, read executor's `skills({ name: "execute" })` documentation. Discover tools with `tools.search({ query: "github <intent>" })` or saved connections with `tools.executor.coreTools.connections.list({})`. Inspect the selected schema with `tools.describe.tool({ path })`, then call the full discovered connection path. Check the result for errors and follow pagination when needed. Report connection or capability blockers instead of substituting GitHub CLI. Use read-only tools for investigation; remote writes require authorization for the specific task. Authorization for a complete workflow covers its necessary remote writes; do not ask again for each step.

Executor cannot upload images or videos, so upload screenshots and the walkthrough with GitHub CLI. From the thread-storage directory that holds the media, run:

```bash
gh pr edit <number> --repo <owner>/<repo> --body-file <body.md> --attach './<file>.png#<alt text>' --attach './walkthrough.mp4'
```

Repeat `--attach` for each screenshot. Leave the `#<alt text>` suffix off the video: gh doesn't accept alt text for video. In the body file's `Screenshots` section, reference each image with a relative path that exactly matches its `--attach` path, e.g. `![alt](./shot.png)`. In a `Video walkthrough` section, reference the video the same way on its own line, e.g. `![Walkthrough](./walkthrough.mp4)`. gh rewrites each reference in place with the uploaded `github.com/user-attachments` URL, and GitHub renders the video URL as an inline player.

After uploading, read the PR back through executor and confirm the body contains `github.com/user-attachments` URLs for every screenshot and the video, and no local paths.

If the gh upload fails, or the video is over GitHub's size limit, keep the original screenshots and video in thread storage, list their paths in the PR body, and report the failure. An upload failure is not authorization to add or commit media to the repository.

Skip screenshots and the walkthrough when they are not applicable, such as API-only, background-job, or documentation changes.

## 8. Act on the security review

Wait for the review from step 5 (`bb thread wait <id>`, then `bb thread output <id>`). Check each finding against the code. Fix the real ones, re-run `dip rspec`, and push again. Note in the PR description what the review found and what you fixed, or that it found nothing. If a finding needs a decision from the user, ask before opening the PR.

## 9. Open the PR

Discover and describe the executor GitHub PR-creation tool. Submit the resolved owner/repository, base branch from step 3, current pushed head branch, concise title, and complete Markdown body as structured arguments matching its schema. Verify the returned PR URL. Opening a PR is authorized only by the user's explicit PR request under this skill's scope guard.

If the user approved a reviewer in step 6, discover and describe the review-request tool and request that reviewer after creation. Do not request a reviewer otherwise. Do not merge or make unrelated remote changes.

Executor can't upload media, so attach screenshots and the walkthrough after creating the PR with `gh pr edit ... --attach` as described in step 7.

### Base branch
Always set the base to the resolved branch from step 3. Use `main` only when step 3 resolves it to `main`.

### Title
Use a clear, concise title. Include the issue number if there is one, e.g.:
`Fix Request Assistance page accessibility issues (#1802)`

### Description
Include:
- A summary of what changed and why
- `Fixes #<issue-number>` (or `Closes #<issue-number>`) to auto-close the GitHub issue when merged — ask the user for the issue number if you don't know it
- A `Screenshots` section with 1–3 embedded images that have descriptive alt text and a one-line caption each, when the change adds or modifies visible views
- A `Video walkthrough` section with the embedded silent walkthrough and a one-line caption of the flow it shows, for the same visible changes
- What the security review found and fixed, or that it found nothing
- Any notes about pre-existing test failures or known limitations
