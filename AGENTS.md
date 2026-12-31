# AGENTS.md

Repository standards and contribution rules for automated agents and contributors working in `andrewbrandt-dev`.

## Branching

- Always create a new branch for changes (e.g., `feat/...`, `fix/...`, `docs/...`, `chore/...`).
- Never commit directly to `main`.

## Commit Messages

- Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
  `<type>[optional scope]: <description>`
- Common types include `feat`, `fix`, `docs`, `style`, `refactor`, `test`, and `chore`.
- Keep the subject line concise and written in the imperative mood.

## Commit Sign-Off and GPG Signing

- Sign off every commit in the commit message using `-s` / `--signoff` to add the `Signed-off-by:` trailer.
- Sign every commit with a GPG key using `-S`.
- Combined command:

  ```bash
  git commit -s -S -m "docs: update README"
  ```

- Verify signatures with:

  ```bash
  git log -1 --show-signature
  ```

## No AI Attribution

- Never add AI attribution (such as `Co-Authored-By` trailers, badges, or comments) to commit messages, pull requests, or repository files.
