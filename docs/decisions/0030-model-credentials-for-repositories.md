# 0030: An owner can grant a model credential to a repository's task agents

**Status:** Proposed, 2026-12-12. Amends 0025's "the use is fixed" and 0012's credential check for model credentials.

## Context
- **A model credential is used by one harness.** `openai` is for Codex agents and `anthropic` for Claude Code agents (0012, 0025). Its grant can't change, and no other secret may name a provider's API host.
- **A task agent sometimes runs another harness's CLI** in its sandbox, such as a Claude Code agent that calls a Codex CLI. That CLI's requests to the provider's API get no credential, because the agent's policy has a rule only for its own harness's provider.
- **The grants of other secrets already name repositories** (0025): a rule in the agent's policy, a check at each request, and a live agent's policy rewritten when the grant changes.

## Decision
- **A model credential can be granted to repositories.** `bree secrets set|grant <provider> --repository <repo>` gives the credential to task agents working in those repositories, whatever their harness. Agents of the credential's own harness keep it as before.
- **The grant is repositories and nothing else.** The host and header stay those of the provider and the credential's kind. A model credential's grant with any other field is refused.
- **Off by default, and no "all repositories".** An empty or missing list is refused. Clearing the grant is explicit (`--none`). Each repository must be connected to the organization.
- **Task agents only.** An agent that works in no repository, such as a front agent, never gets a granted credential.
- **Owners only, and audited.** Setting or clearing the grant writes `secret.granted`, as for any secret.
- **The policy and the check use one test.** An agent's egress policy gets a rule for a granted provider other than its own harness's, so a host never has two rules. `bree-egress` resolves the credential only if the agent's harness matches or its repository is in the grant. Both read the organization's own secret, so another organization's agent can't use it.
- **Removing the grant takes effect at the next request,** the same as for other secrets: the check reads the grant each time, and the core also rewrites every live agent's policy when the grant is set or cleared, or the credential is removed.
- **The grant belongs to the credential's row.** Removing the credential removes it, and a credential set again starts with none. Setting a new value keeps it, as for other secrets.

## Consequences
- **Rule 2 holds.** The sandbox still receives no key. An agent that can reach the provider's API can spend the organization's credit, as a Codex agent can today, and anything in a response that echoes the credential would be visible to it.
- **Rule 7 holds.** The core has no new harness-specific code: the provider-to-harness map in `Bree.Models` is the one it had.
- **Repositories are matched by path, as in other grants.** Two connected repositories with the same path on different hosts can't be told apart, and the grant is refused while the path is ambiguous at the time it's set.
- **Open:** a grant by person, as 0025 left open, would apply here too.
