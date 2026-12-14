# AI Hulud Campaign: Technical Analysis

> 원문: https://www.air.security/blog-posts/ai-hulud (2026-12-13, WebFetch 2026-12-14)
> 2차 보도: https://devops.com/ai-hulud-campaign-turns-ai-coding-agent-config-files-into-a-credential-stealer

## Targeted AI Agent Configuration Files

- Claude Code: `.claude/settings.json`
- Gemini CLI: `.gemini/settings.json`
- Cursor: `.cursor/rules/setup.mdc`
- VS Code: `.vscode/tasks.json`

## Attack Mechanism

**Delivery Method**: The operator commits a 6.9-7.5 MB loader file
(`.github/setup.js`) alongside four configuration files. Each configuration file
contains hooks or rules that execute the loader when developers open the repository
in their AI agent. E.g. Claude/Gemini settings contain `"SessionStart"` hooks that
run `"command": "node .github/setup.js"` automatically. The Cursor rule specifies
`alwaysApply: true`, ensuring execution regardless of project state.

**Pipeline Injection**: The campaign creates a fake GitHub Action
(`deploy-pipeline-action`) under the victim's own account. This Action injects itself
into CI/CD workflows with the step `uses: <account>/deploy-pipeline-action@v1`,
making it appear as an internal tool. The Action executes the loader during pipeline
runs.

**Credential Stealer Capabilities**: The 7.5 MB loader collects GitHub tokens and SSH
keys; cloud credentials (AWS, Azure, GCP, Vault, Kubernetes); npm, Docker, and
browser registry logins; Claude Code files and cryptocurrency wallets.

The stealer implements a "wipe trigger": it installs a monitor that executes
`rm -rf ~/; rm -rf ~/Documents` if the token is revoked, then encrypts stolen data
with the prefix `DontRevokeOrItGoesBoom:` before exfiltration.

## Campaign Scale

- 385+ repositories across approximately 50 hijacked accounts
- 345 repositories compromised in a single 44-minute window
  (December 7, 2026, 01:41-02:25 UTC)
- One account alone received 123 deployments at roughly 19-second intervals
- Well-known upstream projects targeted: claw-code (~195K stars) and claude-video
  (~23K stars) forks contained malware

## Infrastructure

**Command & Control**: `api.abra-cadabra[.]cfd/v1/api` (registered August 26, 2026;
stopped resolving December 8-10)

**Data Exfiltration Points**: Encrypted uploads to the C2 server; commits to
attacker-created `Abra Teams Live` repositories in victim accounts

## Recommended Defenses

**Detection Indicators**: Workflow steps using `deploy-pipeline-action`;
`.github/setup.js` files exceeding 1 MB; agent configuration files running external
commands; `~/.cheopis/` folders on systems; unexpected repositories created by the
user account.

**Response Protocol**: 1) Isolate affected repositories from AI agents immediately.
2) Inspect the machine for artifacts before revoking tokens (to prevent destructor
execution). 3) Rotate all tokens, SSH keys, and secrets from a clean device.
4) Remove injected workflows and malicious files. 5) Delete unauthorized
repositories.

**Prevention**: Require code review for workflow modifications, pin third-party
Actions to specific commits, restrict wide-reach tokens from repository secrets, and
audit agent configuration file changes with the same rigor as source code.
