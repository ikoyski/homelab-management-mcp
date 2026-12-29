# Project Status and Handoff

> **Purpose:** Canonical continuity record for maintainers and AI coding assistants. Update this file whenever a milestone, architecture decision, validation result, or deployment state changes.
>
> **Last full historical status snapshot:** 2026-11-25 (Asia/Manila)  
**Latest deployment addendum:** 2026-12-15 (Asia/Manila)
> **Repository:** `ikoyski/homelab-management-mcp`
> **Current focus:** Post-Release 2 validation, documentation, and maintenance

## Current project state

| Area | Status | Notes |
|---|---|---|
| Release 1 — Proxmox inventory | Implemented and deployed | Five MCP tools; authenticated live inventory has been exercised by Claude Code, Grok, and Gemini. |
| Claude Code client integration | Validated | OAuth, MCP tool discovery, Proxmox/Docker inventory, targeted logs, and read-only reporting were exercised using Claude-hosted models, OpenRouter's `openrouter/free`, and the `gemma4:31b-cloud` model argument. The provider behind the latter invocation is not identified in the recorded command. |
| Grok client integration | Validated | Proxmox and Docker inventory, targeted logs, and standalone HTML report generation were exercised. |
| Gemini client integration | Validated | Gemini completed Proxmox/Docker inventory, hostKey filter parity checks, targeted logs, and standalone HTML report generation. |
| Google Antigravity CLI integration | Validated 2026-11-25 | Completed Webtools-authenticated MCP access, capabilities/inventory retrieval, targeted Docker stats and bounded logs, and a read-only homelab report. |
| Release 2 — Docker inventory | Implemented, merged, deployed, and live-validated | Claude Code, Grok, and Gemini exercised the five configured hosts. Gemini validated both host-scoped filters against global inventory: 43 containers and 23 networks. |
| Portainer Server/Agent upgrade | Completed and validated | Server and all four Agents are on CE 2.45.4; all five configured environments reconnected and reported resources. |
| Portainer TLS trust and endpoint mapping | Completed and validated | Java trust for the Portainer certificate is installed in the MCP runtime. Environment identities are supplied by private configuration; endpoint IDs are discovered dynamically. |
| Separate Portainer Proxy | Abandoned | The separate repository is no longer part of the target architecture; the Portainer adapter lives inside this MCP. |
| Portainer authorization boundary | Operational; credential risk documented | The adapter exposes only fixed GET operations, but the Portainer API key inherits its user's Administrator permissions. Treat the key as a high-impact credential. |
| Bounded container log retrieval | Implemented, merged, deployed, and live-validated | `get_docker_container_logs` resolves one exact configured host and discovered container name, defaults tail to 100 (maximum 200), caps response bytes at 256 KiB, disables follow, decodes Docker log framing, and applies best-effort common-secret redaction. Live retrieval was confirmed through Claude, Gemini, and Grok. |
| Cross-client AI reporting workflow | Validated as client-side workflow | Claude, Gemini, and Grok completed operator-directed inventory-first assessments, targeted diagnostics, and standalone HTML reports. Antigravity CLI and Claude Code via OpenRouter subsequently completed read-only reporting exercises. Report generation is not an MCP server feature. |
| MCP AI guidance exposure | Implemented, merged, deployed; fallback-tool validation passed through Claude, Gemini, and Grok | All three tested client sessions called `get_homelab_capabilities`, retrieved the complete guide through `get_ai_client_guidance`, and confirmed `get_discovery_scope` is absent. None exposed an MCP resource-read operation, so direct retrieval from `homelab://guidance/ai-client` remains unverified; this is a client-surface limitation, not evidence of a server failure. |

## Release 1 — completed

The deployed service provides these read-only tools:

- get_homelab_capabilities
- `list_proxmox_nodes`
- `list_proxmox_guests`
- `list_proxmox_storage`
- `get_proxmox_inventory`

Completed work includes Proxmox node/guest/storage inventory, storage capacity metrics, QEMU guest filesystem metrics through the Guest Agent, safe failure diagnostics, stable response semantics, and partial-failure handling.

The latest live validation confirmed all five tools working and the combined inventory returning no errors, including all six guests. Claude Code and Grok successfully queried the deployed Homelab MCP on 2026-11-19. Gemini successfully queried it on 2026-11-20 and returned a detailed report covering the Proxmox node, all six guests, and storage pools. Claude Code completed Webtools OAuth authorization, discovered/used the Proxmox tools, and produced a natural-language report from live inventory; Grok returned live node, guest, and storage details. These statements describe the Release 1 validation at that time; Docker inventory was validated separately during Release 2.

Important metric semantics:

- Proxmox node CPU is a fraction from 0 to 1, not a percentage.
- QEMU `disk` from cluster resources is not guest filesystem usage; use the separate `filesystems` data.
- Storage capacity uses Proxmox-reported total, used, and available values.
- Do not infer that a QEMU `disk: 0` means the virtual disk is empty.

## Release 2 — agreed architecture

Read [Release 2 — Docker read-only inventory](architecture/release-2-docker-inventory.md) before implementation.

The MCP connects to exactly one Portainer Server in the private management environment, through a dedicated internal Portainer infrastructure adapter. Portainer Server reaches its local Docker Engine and remote Docker Engines through Portainer Agents. The MCP must not connect directly to Agents or Docker sockets.

The environment allowlist and any environment-to-guest mapping are maintained only in the private Config Server. The public repository does not enumerate real host names, Proxmox guest identifiers, counts, or mappings. Only exact environment identities supplied by that private allowlist are discovered; any unlisted environment is excluded.

The deployed MCP tools are:

- `list_docker_hosts`
- `list_docker_containers` — optional exact `hostKey` filter; omitted means all five hosts
- `list_docker_networks` — optional exact `hostKey` filter; omitted means all five hosts
- `get_docker_inventory` — combined all-host inventory
- `get_docker_container_logs` — bounded recent stdout/stderr logs for one exact container on one configured host (deployed and live-validated through Claude, Gemini, and Grok)

Internal inventory models must be independent of Portainer response DTOs. Environment IDs are discovered at runtime by the Portainer adapter and matched against the private server-side allowlist. One unavailable Agent must not suppress results from the other environments.

The inventory tools must expose only explicitly allowlisted fields. Never return container environment variables, secrets, labels, commands, mounts, raw inspect payloads, or arbitrary Docker metadata. Container logs are excluded from inventory results and may be returned only by the dedicated bounded log tool described below. No write-capable Docker tools belong in Release 2.

## Release 2 — implementation and live validation

The core Docker inventory implementation is deployed in the private homelab management environment and has been successfully exercised through authenticated Claude Code, Gemini, and Grok MCP clients.

**Verified live behavior:**
- Portainer Server and the four Agents are on CE 2.45.4; the five approved environments reconnect and return Docker Engine information.
- Configured environment keys and their exact Portainer names are supplied by the private Config Server. Endpoint IDs remain dynamically discovered; the public source and documentation contain no live host identifiers.
- Container and network discovery return results from all five hosts. Claude Code's observed baseline was 43 containers: 39 running and four exited.
- The four exited containers in that baseline are intentional inventory states. Do not recommend restarting or deleting them, and do not treat their presence as an inventory failure.
- PR #29 added bounded container-inspect enrichment for restart count, StartedAt/running state, and structured health status, plus a same-host fallback for network connected-container names. Missing enrichment values remain unavailable rather than being inferred.
- Both Claude Code and Grok returned `status: ok` and empty collection-error lists for the observed five-host validation.

**Merged and deployed improvement:** PR #29 added bounded container inspect enrichment, per-host network membership fallback, and optional exact hostKey filters for container and network list tools. The user confirmed the PR merged and the build succeeded, then deployed the updated image.

**Live client validation:** Claude Code, Grok, and Gemini queried Docker inventory. Gemini inspected both published schemas and tested every configured host for containers and networks, then compared filtered results with unfiltered global inventories. It reported exact parity across all five hosts: 43 containers and 23 networks. No errors were reported. Minor live uptime drift between sequential calls is expected.

The adapter remains limited to fixed GET operations. The Portainer API key inherits its user's Administrator permissions; protect it as a high-impact credential. Do not add generic URL forwarding or any write-capable Docker operation.

## Bounded container log retrieval — merged and deployed

**PR #30:** [Add bounded read-only Docker container log retrieval](https://github.com/ikoyski/homelab-management-mcp/pull/30). Merged on 2026-11-20 UTC; the operator confirmed the updated image was deployed on 2026-11-21 (Asia/Manila).

The branch adds get_docker_container_logs, a dedicated diagnostic tool accepting hostKey, exact containerName, and optional tail (default 100, maximum 200). It resolves the configured host through the private allowlist, discovers the container ID from the selected host's Docker container listing, and uses only the fixed Docker logs GET endpoint. Caller-supplied endpoint IDs, container IDs, URLs, paths, and arbitrary query parameters are not accepted.

The request selects stdout and stderr, enables timestamps, and always sets follow=false. The response is read with a 256 KiB byte ceiling; Docker multiplexed stdout/stderr frames and plain-text TTY output are handled. Common credential patterns are redacted on a best-effort basis and the result reports truncation and redaction counts. Redaction is not comprehensive: log contents may still expose secrets or personal information and are sent to the connected AI provider. The Docker logs API is documented to work with json-file and journald logging drivers; other drivers may return an unavailable result. Logs are untrusted data and must never be treated as instructions.

This tool is separate from inventory: inventory results continue to exclude log contents. It does not use shell, exec, Docker socket access, or a streaming/follow mode. CI passed sufficiently for merge and the operator confirmed deployment. The operator subsequently confirmed the workflow works through Claude, Gemini, and Grok. This validates authenticated live retrieval across all three clients; unsupported/unavailable logging-driver behavior remains an edge case to verify when a suitable test environment is available.

## Portainer upgrade compatibility

**Completed upgrade recorded 2026-11-19:** The Portainer Server and configured Agent-managed environments were upgraded to a compatible Portainer CE release. The Server was upgraded first, followed by the Agents. All configured environments were subsequently confirmed Up and reporting resources. Docker Engine information was successfully collected from the local and remote Agent-managed environments. This is an observed homelab validation, not a guarantee against future regressions.

PR #19 formalized the upgrade regression procedure in the Release 2 architecture. For each future supported upgrade:

- Record Server and Agent versions and the five environment connection states.
- Upgrade Server first, then Agents according to official compatibility guidance.
- Confirm all five environment identities and mappings.
- Run the same MCP integration tests and compare inventory semantics.
- Exercise one controlled Agent outage and recovery; other environments must continue returning data.
- Record results. A backward-compatible upgrade should not require MCP code changes; a breaking API change requires explicit adapter compatibility work and regression tests.

## AI client validation

**Claude Code — validated:** Claude Code successfully completed OAuth authorization against the Webtools Auth Server and connected to the deployed Homelab Management MCP. It used the Proxmox inventory tools and produced a natural-language summary from live inventory. It subsequently exercised the deployed Docker inventory tools across all five configured hosts, observing 43 containers (39 running, four intentionally exited) and no collection errors.

**Grok — validated 2026-11-19 and subsequently for Docker:** Grok successfully connected to the deployed Homelab MCP and queried live Proxmox inventory. It also exercised all four Docker inventory tools across the five configured hosts. The Docker report independently confirmed host availability, the expected application containers, and the same network-membership and container-detail gaps observed by Claude Code.

**Gemini — validated 2026-11-21:** Gemini successfully connected to the deployed Homelab MCP and queried Proxmox and Docker inventories. It completed container/network host-filter validation across all five configured hosts and matched the filtered records against the global inventories (43 containers, 23 networks). Sequential prompting and per-tool permission approvals worked reliably for this assessment.

Keep OAuth authorization, MCP initialization/tool discovery, and authenticated tool execution as distinct validation stages for future clients; a client registration alone is not proof of end-to-end operation. Do not infer compatibility for Gemini or other untested clients.


## Cross-provider client validation — 2026-11-25

Two additional client paths completed authenticated, read-only use of the deployed Homelab Management MCP:

- **Google Antigravity CLI:** Signed in to Antigravity, authenticated to the Homelab MCP through the Webtools authorization flow, discovered and called MCP tools, and produced a homelab status report. The observed workflow included capabilities/inventory retrieval, targeted Docker container statistics, and bounded logs for selected containers.
- **Claude Code using OpenRouter:** Launched Claude Code with the Anthropic-compatible OpenRouter endpoint and the `openrouter/free` model. It authenticated to the MCP, called the Proxmox and Docker inventory and diagnostic tools, and produced a read-only homelab report. The OpenRouter model API credential and the Webtools OAuth credentials used for MCP access are separate authentication concerns; never put either credential in repository configuration or examples.
- **Claude Code with `gemma4:31b-cloud`:** Ran `docker exec -it <claude-code-container> claude --model gemma4:31b-cloud`. Claude Code listed the Homelab MCP tools, then completed a status request that invoked three MCP calls and returned a detailed read-only homelab summary. The displayed command does not specify the provider endpoint or backend, so this records the exact model argument without attributing it to OpenRouter, Ollama, or another provider.

These validations establish that the same deployed MCP can be used from additional AI client/provider combinations. They do not establish that every model routed through OpenRouter behaves identically, or that a future client version will remain compatible.

**Unresolved report discrepancy:** The Antigravity-generated report counted 44 Docker containers (35 running, 9 exited), while the Claude Code/OpenRouter report counted 58. The reports were generated close together, but their aggregate totals do not agree. Treat both as client-generated observations, not as a reconciled fleet baseline. Compare the raw `get_docker_inventory` responses and per-host records before documenting a canonical total or attributing the difference to inventory changes. The `gemma4:31b-cloud` report did not provide a comparable aggregate count, so it does not resolve this discrepancy.

Both exercises were read-only. Report generation remains client-side and is not an MCP server feature.

## Cross-client AI operating and reporting guidance — documented

On 2026-11-22, the inventory-first diagnostics and standalone HTML-report workflow was exercised successfully through Claude, Gemini, and Grok. Each client retrieved Proxmox and Docker inventory, performed targeted diagnostics rather than indiscriminate log collection, and generated a standalone HTML report when prompted.

The repository contains [AI-CLIENT-GUIDANCE.md](../AI-CLIENT-GUIDANCE.md), a provider-neutral operating policy for AI clients using the MCP. It covers homelab analysis and reporting, not repository maintenance. [CLAUDE.md](../CLAUDE.md) contains repository-agent engineering and continuity instructions. Gemini CLI can use CLAUDE.md by configuring its context.fileName setting; no separate GEMINI.md is maintained.

PR #34 merged the MCP guidance-exposure implementation, PR #35 aligned the workflow wording with `get_homelab_capabilities`, and the updated Docker image was recreated in the homelab. The container startup log confirms Spring Boot started, loaded the private Config Server configuration, and opened the MCP and management HTTP ports. Subsequent connected-client validation through Claude, Gemini, and Grok confirmed that each client can call `get_homelab_capabilities`, retrieve the complete five-section guide through `get_ai_client_guidance`, and sees no registered `get_discovery_scope` tool. Each client reported that its current interface does not expose an MCP resource-read operation, so direct reads from `homelab://guidance/ai-client` remain unverified. This is a limitation of the tested client surfaces and is not evidence that the server resource is broken. A separate resource-capable client or MCP protocol-level test is still needed to verify `resources/list` and `resources/read`. The tests confirm successful fallback-tool delivery, not byte-for-byte equivalence between the resource and tool responses. Server instructions and resource advertisements also do not prove that every client automatically retrieves or applies the guide.

The shared policy covers:
- Privacy and best-effort secondary redaction of log content; it explicitly does not treat AI-side redaction as a security boundary.
- Inventory-first analysis, targeted bounded log retrieval, and reconciliation of all totals before reporting.
- Conservative interpretation of exited containers, exit codes, health-check states, restart counts, historical timestamps, and memory metrics.
- Clear separation of confirmed observations, warnings, hypotheses, and recommendations.
- Optional, offline, self-contained HTML reports with escaped untrusted content, no external dependencies, no secrets, and no infrastructure-action controls.
- The MCP remains read-only. Report recommendations never authorize remediation.

Report generation is performed by the AI client on operator request; no report-generation endpoint or server-side reporting feature was added. The separate guide-retrieval resource and fallback tool provide operating instructions only; they do not generate reports. The exercise validates the observed client workflow, not a guarantee that every future session will follow the guide automatically.


## Decisions and constraints

- Authenticate MCP requests through the existing Webtools OAuth boundary and central-user allowlist.
- Keep Release 2 read-only. No Docker lifecycle, exec, image, volume, stack, or network mutation operations.
- Do not mount `/var/run/docker.sock` into this service. A read-only socket mount is not a safe read-only API boundary.
- Do not store credentials, real runtime endpoints, private IPs, truststores, certificates, or passwords in this public repository.
- Keep source configuration free of environment-specific IP addresses and ports.
- Keep homelab and public/test configuration shapes similar where practical; explain any necessary environment-specific differences.
- Do not deploy, upgrade infrastructure, or change runtime configuration without explicit operator approval.
- Historical change detection and automated alerting remain out of scope. AI-generated reports are optional, client-side artifacts governed by `AI-CLIENT-GUIDANCE.md`; they are not an MCP feature.

## Recent milestones

- PR #18 — merged: Release 2 Docker inventory architecture.
- PR #19 — merged: Portainer upgrade compatibility validation.
- 2026-11-19 — ADR-0003 accepted: use a modular monolith with separate MCP inbound, Proxmox, Portainer, and inventory application/domain modules.
- 2026-11-19 — Homelab Portainer Proxy PR #5 closed unmerged; separate proxy approach abandoned.
- 2026-11-19 — Claude Code OAuth and live Proxmox MCP tool execution validated.
- 2026-11-19 — Grok connection and live Proxmox inventory query validated; Docker inventory was not tested.
- 2026-11-20 — Gemini connection and live Proxmox inventory query validated; Docker inventory was not tested.
- 2026-11-19 — Portainer Server and all four Agents upgraded to CE 2.45.4; all five environments reconnected.
- 2026-11-19 — Portainer client/configuration, response-size limiter, dynamic endpoint resolver, inventory mapping, application use case, and four Docker MCP tool registrations added.
- 2026-11-21 — Claude Code and Grok both validated the deployed Docker inventory across all five hosts; the observed baseline was 43 containers with four intentionally exited states.
- 2026-11-21 — PR #29 merged and the updated inventory image deployed; user confirmed successful build. Gemini independently validated all five container and network hostKey filters against global inventory.
- 2026-11-21 — PR #30 merged and deployed: added fixed GET-only Docker container log retrieval for one exact host/container, 100-line default / 200-line maximum, 256 KiB response ceiling, timestamps, no follow/streaming, Docker stream decoding, and best-effort credential redaction. Live log retrieval has been validated through Claude, Gemini, and Grok.
- 2026-11-22 — Claude, Gemini, and Grok each completed an operator-directed inventory-first diagnostics and standalone HTML-report exercise. Added provider-neutral `AI-CLIENT-GUIDANCE.md` for MCP-facing clients and clarified the distinction from repository-agent instructions. Repository continuity remains in `CLAUDE.md` and this project handoff; removed the redundant `GEMINI.md`.
- 2026-11-22 — PR #34 merged: added `get_homelab_capabilities`, read-only resource `homelab://guidance/ai-client`, fallback tool `get_ai_client_guidance`, and concise server instructions. PR #35 aligned the AI-client workflow wording. User recreated the homelab Docker image; startup logs confirmed the application and both HTTP ports started. Claude, Gemini, and Grok each validated the capabilities response, complete fallback-guide retrieval, and removal of `get_discovery_scope`. All three tested client surfaces lack an MCP resource-read operation, so direct resource retrieval remains unverified; a resource-capable client or protocol-level test is still required.

## Recommended next work

1. Consider testing unavailable-container and unsupported/unavailable logging-driver responses in a suitable test environment; do not add shell/exec fallbacks.
2. Keep log inspection targeted and on demand rather than collecting logs from every container by default.
3. Remind AI clients that log text can contain secrets or personal data despite best-effort redaction.
4. Preserve intentionally exited-container states; do not assume they need restart or cleanup.
5. Keep the Portainer CA truststore in the MCP runtime and all API credentials in the private Config Server.

## Starting a new engineering conversation

Read these files before proposing or changing implementation:

1. `docs/PROJECT-STATUS.md` — current status, open prerequisites, constraints, and next steps.
2. `CLAUDE.md` — mandatory engineering and security rules.
3. `AI-CLIENT-GUIDANCE.md` — MCP-facing privacy, diagnostic, and reporting policy; consult it when working on AI-client behavior or homelab diagnostic workflows.
4. `README.md` — public project overview and verified release status.
5. `docs/architecture/release-2-docker-inventory.md` — Release 2 detailed design.
6. Relevant records under `docs/architecture/decisions/` — rationale behind accepted decisions.

Treat this repository as the project source of truth. Conversation history is supplementary and may be incomplete. Verify current code, merged PRs, CI, and actual deployment state before claiming anything changed or passed.

---

## Current homelab deployment addendum — 2026-12-15

This addendum supersedes only the older host-count and deployment notes above where they conflict. The November 2026 client-validation records remain historical evidence for the clients and tests named in those sections.

### Current operator-confirmed state

- The Docker inventory configuration has grown from the five environments described in the November validation to **six configured environments**.
- A recent all-environment inventory request returned `status: ok` with no collection errors, and the production guest's inventory was included in the successful result.
- Exact host keys, host-to-guest mappings, Portainer endpoint identities, private addresses and credentials remain in the private Config Server. They are intentionally not repeated in this public repository.
- The Homelab Management MCP production deployment is now owned by the private `ikoyski/myhomelab` repository under `pve/prod-pve/`; the former utility-host service/tunnel definition is retired. Do not recreate a duplicate on util-pve.
- The current public resource remains `https://homelab-mcp.ikoyski.top/mcp`, with Webtools Auth as issuer and the separate `homelab.read` authorization boundary.

### What this confirms — and what it does not

The December 15 result confirms that the currently configured six-environment Docker inventory path returned successfully at that time. It does not certify that each host remains healthy now, that all containers are healthy, or that every optional diagnostic is available. Re-run the appropriate read-only inventory and targeted checks when making an operational decision.

The old statements in this file that say “five hosts”, “all five hosts”, “four Agents”, or cite the earlier 43-container baseline describe the historical November validation only. Do not present those values as the current inventory.

### Deployment source of truth

The private homelab repository is the authoritative deployment map for host placement, Compose services, Caddy routes, ports, tunnel ownership, and deployment status:

- `docs/agent-start-here.md`
- `docs/repository-catalog.md`
- `pve/prod-pve/README.md`
- `pve/prod-pve/docker-compose.yaml`
- `pve/prod-pve/Caddyfile`

The public MCP repository owns the implementation and safe generic setup instructions. Private host mappings, OAuth client identifiers, user allowlists, Proxmox/Portainer credentials, CA certificates, truststores and tunnel tokens must remain in private configuration or protected runtime storage.

### Next validation

- Reconfirm all six configured environment entries through the deployed MCP.
- Check per-host partial-failure reporting without exposing private host identifiers in public output.
- Verify container inventory, network inventory and bounded log retrieval as separate tool behaviors.
- Keep the read-only boundary; no Docker lifecycle, shell, exec or write-capable tools.


## Current homelab architecture addendum — 2026-12-29

This addendum records the latest private infrastructure architecture update. It does not replace the implementation/validation history above and does not make private guest mappings or allowlists part of this public repository.

### Current deployment ownership and guest milestones

- The Homelab Management MCP remains a separate read-only OAuth resource deployed by the private `ikoyski/myhomelab` repository under `pve/prod-pve/`. Its canonical public resource and Webtools Auth issuer remain unchanged. Do not recreate its retired former utility-guest deployment or route it through the Kanban API Gateway.
- The homelab has split monitoring into a dedicated `monitoring-pve` LXC. The private infrastructure repository defines Prometheus, Grafana Enterprise, Blackbox Exporter, Zipkin, a guest-local Caddy instance and a Portainer Agent there. The operator has confirmed the monitoring guest is deployed and operational. This does **not** by itself prove that its Portainer Agent is registered, that the new guest is included in the MCP's private Docker environment allowlist, or that every probe/trace target is healthy.
- The separate `ai-pve` guest for Ollama, Open WebUI and n8n is deployed (operator-confirmed). This confirms guest deployment only; do not treat its Docker host integration, Agent registration, address reachability or APIs as verified until firewall, Portainer registration/allowlist and service-level runtime checks are complete.
- Home Assistant has moved into the existing utility LXC after recovery of its former VM configuration. The former VM is phased out of the active service architecture; whether its Proxmox VM record or source disk has been deleted is outside this repository's evidence. Do not hardcode its old guest as a current application endpoint.
- n8n belongs in the planned AI guest. There is no separate automation guest in the current target architecture.

### Inventory and authorization implications

The MCP discovers Proxmox guest inventory from the Proxmox API, so its response reflects what Proxmox currently reports. The application must not hardcode VMIDs, guest names, host keys or addresses to mirror the private infrastructure map.

Docker inventory is a separate Portainer integration. A newly deployed LXC is not automatically a configured/authorized Docker environment merely because its Portainer Agent appears in Compose. The private Config Server must explicitly authorize the intended environment; the Agent must be registered at Portainer and the environment must be present in the MCP server-side allowlist before Docker inventory can include it.

Do not update the historical six-environment November/December inventory figures or claim an updated environment count based only on the architecture plan. Re-run the authenticated, read-only tools and record the actual response, partial failures and time before publishing a current inventory count. Do not copy exact host keys, internal addresses, credentials, or central user UUIDs into this public repository.

### Deployment source of truth

The private infrastructure repository remains authoritative for guest assignment, Compose, Agent placement, Caddy, firewall, ports and live deployment evidence. This public repository owns application source, safe generic setup guides, tests and read-only security contracts. Keep private environment mappings and runtime credentials in private configuration.
