# GitHub Cloud Agents - Setup & Best Practices

This PR is additive: it adds Copilot coding-agent instructions and
environment setup only. The existing CLAUDE.md is left untouched.

## Files added here
- `.github/copilot-instructions.md` - steers GitHub Copilot (coding agent, review, chat)
- `.github/workflows/copilot-setup-steps.yml` - pre-installs deps for Copilot's agent env

## To also add the interactive @claude agent + auto review
Copy `claude.yml` / `claude-code-review.yml` from the dobeu-devop-enforcer
pilot, add the `ANTHROPIC_API_KEY` secret, and install the Claude GitHub App.

## Activate Copilot coding agent (owner-only)
Requires a qualifying Copilot plan; enable in Settings > Copilot > Coding agent.
Then fill the bracketed placeholders in copilot-instructions.md / copilot-setup-steps.yml.
