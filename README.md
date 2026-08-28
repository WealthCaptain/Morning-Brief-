# Morning Brief — Archived / Dormant

This repository is no longer active and should not be run or scheduled.

What was done to decommission it:
- Removed all GitHub Actions workflows (`.github/workflows/brief.yml`,
  `claude.yml`, `claude-code-review.yml`) that read API keys or credentials
  (`ANTHROPIC_API_KEY`, `SMTP_USER`, `SMTP_PASS`, `EMAIL_TO`,
  `CLAUDE_CODE_OAUTH_TOKEN`) from repository secrets, so nothing in this repo
  can trigger or automate access to those credentials anymore.
- No API keys or credentials were ever committed to source in this repo; they
  were only ever supplied at runtime via a local `.env` file (untracked) or
  GitHub Actions secrets.

Still required from the repository owner (outside of git, no tool here can
do this on your behalf):
1. Delete the Actions secrets from **Settings → Secrets and variables →
   Actions** (`ANTHROPIC_API_KEY`, `SMTP_USER`, `SMTP_PASS`, `EMAIL_TO`,
   `CLAUDE_CODE_OAUTH_TOKEN`).
2. Revoke/rotate the underlying credentials at their source: the Anthropic
   API key at [console.anthropic.com](https://console.anthropic.com), and the
   SMTP app password at your email provider.
3. If you have a local copy of this project with a `.env` file or a
   `launchd`/cron job (see `com.user.morningbrief.plist`) still running,
   stop/unload it and delete the `.env` file.
4. Optionally archive this repository via **Settings → Danger Zone →
   Archive this repository** to prevent any future changes.
