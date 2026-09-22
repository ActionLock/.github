## Lock down your GitHub Actions supply chain

ActionLock automatically pins every GitHub Action in your workflows to a full commit SHA — and keeps it that way — so a compromised tag can never silently run in your CI again.

**71%** of organizations never pin a single Action to a SHA. **3+** major supply-chain incidents in the last 18 months entered through unpinned Actions. Free scanners already tell you what's unpinned — ActionLock is the part that actually fixes it, on every repo, on every push, without anyone maintaining YAML by hand.

- **Scans on every push** — finds every Action pinned to a mutable tag instead of a SHA.
- **Opens a PR automatically** — rewrites `uses:` lines to a full commit SHA, with the tag preserved in a comment so tools like Dependabot can still track updates.
- **Keeps checking after the first fix** — re-verifies pinned SHAs over time and re-pins when a tracked tag moves.

Public repos are always free. Billed entirely through GitHub Marketplace — no separate invoices, no custom billing to manage.

**[Install ActionLock](https://github.com/apps/actionlock)** · **[actionlock.dev](https://actionlock.dev)** · **[Support](https://github.com/ActionLock/support/issues)**
