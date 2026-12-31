# GhostCorp Vault

A personal vault for people who run AI-agent workflows.

**The idea:** sophisticated workflows shouldn't ask you to paste your account
details into a file, and they shouldn't fall apart when you don't remember
them. A workflow that needs an account *creates* it (free signup, generated
password), and the credentials go straight into **your own vault** — a vault
that lives with you, under your key, and nowhere else.

## How it works

1. **You run your own vault.** One vault per person. It is never shared,
   never synced to anyone else's copy, and never published with real values.
2. **Workflows reference the vault, never secrets.** A workflow's config names
   entries — `vault://business-email`, `vault://gumroad-login` — and resolves
   them at run time. Workflow files can be shared publicly precisely because
   they contain no credentials.
3. **Workflows create accounts.** On first run, a workflow provisions what it
   needs: signs up, generates a strong password, and writes the result to the
   vault before doing anything else. It stops and flags the owner if a signup
   demands a phone number, a payment card, or an ID.
4. **The vault is the single source of truth.** One store wins. If a value is
   not in the vault, the workflow creates or asks — it never guesses and never
   reads credentials out of chat logs, files, or git history.

## Two editions

- **Public edition (this repo):** the vault design, entry conventions, and
  reference material. Free for anyone to use and build on.
- **Private instance:** each owner keeps their own configured instance —
  entry layout, recovery setup, and which workflows draw which entries — in
  their own private repository. GhostCorp's private instance lives in a
  separate locked-down repo and is not published.

## Layout

- `VAULT-SPEC.md` — the design: entry model, naming conventions, creation
  flows, recovery, and the security rules a vault implementation must keep.

## Non-negotiables

- No credential value ever appears in a workflow file, a README, or a commit.
- Generated passwords are strong, unique per service, and stored once — in
  the vault — at the moment of creation.
- A lost vault is recoverable only by its owner, through the recovery path
  the owner set up. There is no back door, by design.
