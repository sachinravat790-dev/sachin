# Contributing Guide

Thanks for contributing! Follow these steps exactly. This is the same process real open source projects use.

## 1. Before you start

- Read the [README](README.md).
- Have a GitHub account and Git installed and configured:

  ```bash
  git config --global user.name "Your Name"
  git config --global user.email "you@example.com"
  ```

  The email must match your GitHub account (needed for the sign-off below).

## 2. Find and claim an issue

1. Open the **Issues** tab and look for the label `good first issue`.
2. Check that the issue is **open**, **not assigned**, and has **no open PR** linked.
3. Comment on the issue:

   > Hi, I'd like to work on this issue. Could you please assign it to me?

4. Wait until the trainer assigns it to you. **Do not start work on an issue assigned to someone else.**
5. Claim **one issue at a time**.

## 3. Set up your copy

```bash
# one-time
git clone https://github.com/<your-username>/open-source-practice.git
cd open-source-practice
git remote add upstream https://github.com/<trainer-username>/open-source-practice.git
```

Before every new contribution, sync your fork:

```bash
git fetch upstream
git switch main
git rebase upstream/main
git push origin main
```

## 4. Create a branch

Never work on `main`. Use this naming format:

```
<type>/<issue-number>-<short-description>
```

Types: `docs`, `fix`, `feat`, `test`.

Examples:

```bash
git switch -c docs/12-fix-readme-typo
git switch -c feat/15-add-student-profile
```

## 5. Make your change

- Change **only** what the issue asks for.
- Do not reformat or edit unrelated files.
- For the profile task, add exactly one file: `students/<your-github-username>.md`.
- Use plain Markdown and keep lines readable.

## 6. Commit with sign-off (DCO)

Every commit must be signed off using `-s`:

```bash
git add .
git commit -s -m "docs: add student profile for <your-github-username>"
```

This adds a `Signed-off-by: Your Name <email>` line to the commit. It means you confirm you wrote the change and can submit it under the project license (the Developer Certificate of Origin).

Forgot to sign your last commit?

```bash
git commit --amend -s --no-edit
```

### Commit message format

```
<type>: <short summary in present tense>
```

Good: `docs: fix typo in README`
Bad: `changes`, `update`, `final final 2`

## 7. Push your branch

```bash
git push origin <your-branch-name>
```

## 8. Open a pull request

1. Go to your fork on GitHub and click **Compare & pull request**.
2. Check that the **base repository** is the trainer's repo and the **base branch** is `main`.
3. **Title** format: `<type>: <short summary>`, for example `docs: add student profile for aniket`.
4. Fill in the PR template:
   - What you changed and why
   - How you checked it
   - The issue link: write `Fixes #<issue-number>`
5. Click **Create pull request**.

Not finished yet? Choose **Draft pull request**.

## 9. PR checklist

Before submitting, confirm:

- [ ] The issue was assigned to me
- [ ] My branch is up to date with `upstream/main`
- [ ] I changed only what the issue needs
- [ ] All commits are signed off (`-s`)
- [ ] The PR title and description follow the format
- [ ] The issue is linked with `Fixes #<number>`

## 10. Review process

- The trainer will review your PR and may **request changes**. This is normal.
- Reply to every comment (for example "Done" after fixing).
- Fix issues by making new commits on the **same branch** and pushing. The PR updates automatically.
- Do not open a new PR for the same issue.
- Do not force-push unless asked.
- Wait at least 2 days before asking for a review. If there is still no response, leave one polite comment on your PR.

## 11. After your PR is merged

1. Delete your branch (GitHub shows a button).
2. Sync your fork:

   ```bash
   git switch main
   git fetch upstream
   git rebase upstream/main
   git push origin main
   ```

3. Pick your next issue.

## Common mistakes

| Mistake | How to avoid it |
|---|---|
| Working on `main` | Always create a branch first |
| Missing sign-off | Use `git commit -s` |
| PR to the wrong repo or branch | Check base repository and base branch |
| Editing someone else's file | Only touch your own file in `students/` |
| Vague PR description | Use the template and link the issue |
| Starting work without claiming | Comment on the issue and wait for assignment |

## Code of conduct

Be kind and respectful. Give feedback on the work, never the person. Help others when you can.
