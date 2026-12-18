# Instructions for Claude

## Git rules

### Commits

- Author and commit every commit as `Mohammad Alsmadi <alsmadi.work@gmail.com>`, never as Claude. Before the first commit in a session, run:

  ```bash
  git config user.name "Mohammad Alsmadi"
  git config user.email "alsmadi.work@gmail.com"
  git config commit.gpgsign false
  ```

  A commit authored by anyone else makes GitHub add a `Co-authored-by:` line when the pull request is squash-merged.
- Never add a `Co-Authored-By:` trailer to commit messages.
- Never add `Claude-Session:` or any other Claude/AI attribution lines to commit messages.
- Write commit messages in the Conventional Commits style already used in this repo, e.g. `feat: add Open Innovation AI as current role`.

### Branches

- Name branches `<type>/<short-kebab-case-description>`, using the same types as commit messages (`feat`, `fix`, `chore`, `refactor`, `docs`, `build`, `ci`). Example: `feat/open-innovation-ai-experience`.
- Never use random or auto-generated branch names such as `feature/affectionate-ride-3lq2ej`. If a session starts on a branch like that, create a properly named branch from `main` and do the work there.
