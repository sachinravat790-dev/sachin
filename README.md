# Open Source Practice Repo

A safe place to practice your first open source contribution: fork, branch, commit, pull request, review, merge.

Nothing you do here can break anything. Mistakes are part of the exercise.

## What this repo is for

- Learn the real open source workflow used on projects hosted via LFX.
- Practice Git, GitHub, issues, and pull requests.
- Get your first merged PR.

## Quick start

1. **Fork** this repo (button at the top right).
2. **Clone** your fork:

   ```bash
   git clone https://github.com/<your-username>/open-source-practice.git
   cd open-source-practice
   ```

3. **Add the upstream remote:**

   ```bash
   git remote add upstream https://github.com/<trainer-username>/open-source-practice.git
   git remote -v
   ```

4. Read [CONTRIBUTING.md](CONTRIBUTING.md) fully before changing anything.
5. Pick an issue from the **Issues** tab (label: `good first issue`) and comment to claim it.
6. Create a branch, make your change, commit with sign-off, push, and open a PR.

## Repo structure

```
open-source-practice/
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── students/
│   └── <your-github-username>.md   <- your file goes here
└── .github/
    └── pull_request_template.md
```

## Your first task

Add a profile file at `students/<your-github-username>.md` with:

```markdown
# <Your Name>

- GitHub: @<your-github-username>
- College / batch: <your batch>
- Skills: <3 to 5 skills>
- Why I want to contribute to open source: <1 to 2 lines>
```

Then open a PR following [CONTRIBUTING.md](CONTRIBUTING.md).

## Other tasks

Check the **Issues** tab for tasks such as fixing typos, improving docs, or adding steps. Claim **one issue at a time**.

## Getting help

- Open an issue with the label `question`.
- Comment on your PR. Reviewers will reply.
- Ask in the class group.

When you ask for help, include: what you tried, the exact command, the full error text, and your OS.

## Code of conduct

Be respectful, patient, and helpful. Review comments are feedback on the work, not on you.

## License

This repo is licensed under the MIT License. See [LICENSE](LICENSE).
