# Changelog

## 2.8.1 MCP server — 2026-12-26

- `get_backup_status` now returns `available` and `points`, just like `list_restore_points`. `get_backup_history` still lists past manual Container VPS restore orders.
- Removed the local `create_backup` tool after the manual Container VPS order endpoint was retired. Use the existing restore tools only for a separately approved restore.

## 2.8.0 MCP server — 2026-11-27

- Plan changes of a Cloud VPS with a Windows licence, or of a server that would record extra IPv4 addresses that were not charged so far, need the new monthly charges confirmed: VPSnet applies such a change only when the confirmation carries the charges it was quoted, and answers HTTP 409 (`windowsLicenseQuoteChanged` / `ipv4QuoteChanged`) without changing or charging anything when they are missing or no longer match. Before, `change_plan` could not send them, so such a change could not be finished through MCP.
- `calculate_plan_change` returns those charges (`windowsLicense`, `ipv4`, euro cents before VAT) and adds a `quote_acceptance` block: the amounts in euros, whether acceptance is needed, and the exact `acceptedWindowsLicense` / `acceptedIpv4` value to send back. Plan changes without such charges are answered as before.
- `change_plan` takes the optional inputs `acceptedWindowsLicense` (`{currentMonthlyCents, newMonthlyCents}`, or `{currentCombinedMonthlyCents, newCombinedMonthlyCents}` when the licence amount alone is not recorded) and `acceptedIpv4` (`{quantity, currentMonthlyCents, newMonthlyCents, renewalPriceVersion}`): the values returned by `calculate_plan_change`, passed after the user has seen and agreed to the new monthly charges. The tool never accepts a price by itself. When VPSnet answers 409 for a missing or stale charge, the tool returns an ordinary result (not an error): `quote_changed: true`, `plan_changed: false`, `charged: false`, the new monthly charges in euros, and `accept_with`. VPSnet names one charge at a time (IPv4 first, then Windows), so `accept_with` is always the complete set for the next call: the new quote(s) plus every value already sent that VPSnet did not contradict. The user is shown every charge listed (and a fresh `calculate_plan_change` preview, because the expiry date can move when a price moved), and `change_plan` is called again with all values of `accept_with` together only after they agree. When VPSnet asks for a confirmation the change does not need, the result carries `confirmation_not_needed: true` with `quote_changed: false`, and the call is repeated without it.

## 2.7.4 MCP server — 2026-11-24

- `install_application`, `install_application_recipe` and `confirm_application_compose_adoption` no longer have `acknowledge_runtime_restart`: installing an application never restarts the server and asks for no consent. `list_application_catalog` says that `target.install_requirements.runtime_restart_consent.required` is always false.
- Server firewall: `set_service_public_firewall` takes `ingress_policy` (`drop` or `accept`, the default for new incoming connections) and an `action` (`accept` or `drop`) on every rule; rules are checked from top to bottom and the first one that matches decides. `get_service_public_firewall` describes `ingress_policy`, the rule actions and `actions.available`. A firewall saved in the panel with the default `accept` or a drop rule can be changed through MCP again (before, the rule schema refused `action`).

## 2.7.3 MCP server — 2026-11-17

- Every router the VPN offers can be used: the router vendor, a WireGuard office's router model and the recipe language are checked by VPSnet against the list `get_network_appliance_capabilities` returns, so Cisco ASA (route-based), VyOS and other IKEv2 routers, and recipes in Latvian and Estonian, are no longer refused by the MCP.
- Domain registration and transfer can answer what the registry asks about the holder (`registrant_extra` on `quote_domain_register`, `confirm_domain_register`, `quote_domain_transfer`, `confirm_domain_transfer`).
- `get_api_key_inference_usage` is removed: no API key can read an AI key's usage (a key may inspect only itself, a management key has no AI usage of its own, and an AI-scoped key is refused on account routes), so the tool could never succeed. The usage is shown in the VPSnet panel (API keys, the AI key, Usage and setup). Local package: 370 tools.
- `quote_account_vpn` no longer says the VPN is based on a Firecracker plan: the VPN has its own price, read from the quote.
- Firecracker snapshots: `create_firecracker_snapshot`, `rollback_firecracker_snapshot` and `delete_firecracker_snapshot` say that while an administrator's move of the server to another node is open they answer 409 `actionInProgress` with `moveInProgress: true` and change nothing; retry after the move.
- The bundled skills say personal VPN devices use WireGuard, or the operating system's built-in IPsec IKEv2 client where the gateway advertises `capabilities.device_ikev2`.

## 2.7.2 MCP server — 2026-11-13

- The package starts when run through npx or a global install (`npx -y vpsnet-mcp`, `vpsnet-mcp`).

## 1.0.1 connector / 2.7.1 MCP server — 2026-11-12

- No new tools. Every tool states its read-only, destructive, idempotent and open-world hints as explicit true or false values that match what the tool does, with the reason beside each tool in `src/tool-annotations.ts`.
- The connector package for OpenAI's plugin portal is built by `scripts/package-openai-plugin.py` (asset `vpsnet-plugin-openai-1.0.1.zip`).

## 2.7.0 MCP server — 2026-11-12

New tools. Every function below is live in production.

- Server firewall (VPS and Cloud VPS): `get_service_public_firewall`, `set_service_public_firewall`, `apply_service_public_firewall`.
- Outgoing address of a server: `set_public_address_outgoing_source`, `recheck_public_address_outgoing_source`.
- Reverse DNS of additional, floating, VPN and load-balancer addresses: `get_public_ip_rdns`, `set_public_ip_rdns`, `reset_public_ip_rdns`.
- An additional address on a server that has its own IP: `list_public_address_server_targets`, `attach_public_address_to_server_interface`, `check_network_public_address_reach`.
- Port forwarding from a network's NAT address, also to servers with their own IP: `get_network_port_forwards`, `set_network_port_forwards`.
- Load balancer rebuild: `rebuild_network_load_balancer`.
- Network default policy `ingress_rules` (outgoing allowed, incoming by rules) on `create_private_network` and `set_network_default_security_policy`; `move=true` on the address attach tools moves an attached address.
- VPN: `rename_network_vpn_gateway`, `restart_network_vpn_gateway`, `rebuild_network_vpn_gateway`, `update_network_vpn_gateway_image`, `check_network_vpn_public_access`, `set_network_vpn_public_access`, `set_network_vpn_internet_exit`, `take_network_vpn_site_line_config`, `rotate_network_vpn_ipsec_key`, `list_network_vpn_site_health_webhooks`, `create_network_vpn_site_health_webhook`, `delete_network_vpn_site_health_webhook`, `save_network_vpn_router_setup`, `set_network_vpn_site_bgp`, `add_network_vpn_site_line`, `set_network_vpn_site_main_line`, `remove_network_vpn_site_second_line`, `set_network_vpn_ipsec_tuning`, `start_network_vpn_tunnel_test`, `get_network_vpn_tunnel_test`, `set_network_vpn_site_reach`, `quote_network_vpn_traffic_pack` (local package only).
- SSH keys on a server: `list_service_ssh_keys`, `remove_service_ssh_key` (local package only).
- Removed: `configure_network_public_forwarding` (no customer object can use its route).

Tool counts: local package 371, hosted connector 289 (296 with order permissions).

## 0.6.16 connector / 2.6.0 MCP server — 2026-10-30

Contract reconciliation against backend `c506653d..779254fe25961acd2f3360770756647f5d689def` uses routes and implementations as well as changelogs; the backend root changelog did not record this interval's changes.

- `create_dns_zone` discloses ownership-based restoration/publication and stale-candidate deletion. Its destructive hint is true in every profile; backend creation behavior is unchanged.
- Hosted directory **and orders** profiles accept native zones only, with strict rejection of secondary/TSIG fields before API dispatch. Existing secondary calls never silently become native creates. Configure secondary credentials in the authenticated VPSnet panel; local stdio keeps its existing secondary API. See [DNS review correction](docs/DNS_ZONE_REVIEW.md).
- VPN peer creation supports WireGuard or IPsec IKEv2 **site-to-site** profiles, subject to the selected gateway's advertised capabilities and profile/vendor support. Personal devices remain WireGuard. `get_network_vpn_peer_recipe` reads public router instructions containing a PSK placeholder; actual configuration remains sealed for external decryption. No raw PSK/private-key input is added.
- Device grants explicitly support selected servers or the entire eligible current/future private network. Replacing grants must preserve the intended `grant_scope`; omission selects individual servers. Neither mode bypasses security policy.
- Existing local stdio network purchase/renewal quotes accept `period_months` from the live catalog. Approval binds the exact quoted term and total; hosted connectors still expose no checkout/purchase tools.
- Correct outdated site-to-site, protocol-health, DNSSEC-transition and application-route guidance. Tool names, existing OAuth scope names and the MCP endpoint stay stable; one read-only router recipe tool is added. Prepared contract counts: stdio 334, directory 255, orders 262.
- npm 2.6.0 also includes the earlier 2.4.x/2.5.0 source changes below, which were not published to npm after 2.3.16: service files and transfer fixes, reinstall credentials, DNS delete consent and Managed Applications server routes. GitHub plugin releases and the hosted gateway have independent version histories.
- The supplied OpenAI finding names no specific rule. These corrections follow verified behavior and published requirements; neither a source release nor passing local checks implies OpenAI approval.

## 0.6.15 connector / 2.5.0 MCP server — 2026-10-26

Managed Applications server routes (PR #6, contract checked against vpsnet_backend R74 `c506653d`, `ApplicationsController::serverRoutes()` / `configureServerRoutes()` and `ApplicationServerRouteContract`):

- Add `get_application_server_routes` (`applications:read`) and `configure_application_server_routes` (`applications:manage`, idempotent, confirmed) for Managed Applications server routes: customer-owned hostnames routed to the customer's own local services (127.0.0.1:port) with automatic certificates, plus an optional fallback web server. Configure replaces the complete route set under an `expected_revision`. Tool-contract snapshots, scope catalog, remote policy and README updated.
- The backend routes `GET`/`PUT /account/services/{orderNo}/applications/server-routes` are live in production since backend R74. Applying a change needs the in-guest runner contract `2026.10.26.1` or newer; an older runner is refused by the backend with 409 `applicationServerRoutesRunnerUpdateRequired`. Tool counts: stdio 331 → 333, directory 252 → 254, orders 259 → 261; no tool is removed or renamed. After the hosted gateway runs 2.5.0, request a publisher rescan where supported.

## 0.6.14 connector / 2.4.1 MCP server — 2026-10-26

Reinstall credentials (PR #2, contract checked against vpsnet_backend master `OsController::store()` / `dedicatedStore()`):

- `reinstall_os` credentials follow the backend's reinstall contract. Over the remote directory profile (used by Claude and OpenAI directory connectors) the tool never collects a password: `rootPassword` is removed from discovery, the input schema is strict so a cached call that still sends `rootPassword` fails before any service read, and the description asks for an account public `sshKey` ID only (a dedicated server otherwise reuses its installed key, else VPSnet generates and delivers a password through its existing customer access flow). Over stdio and the explicitly authorized orders profile, `sshKey` and `rootPassword` are accepted for both VPS and dedicated reinstall and are mutually exclusive; the dedicated-only restriction on `sshKey` and the dedicated refusal of `rootPassword` are removed. Disk-loss and snapshot-deletion consent rules are unchanged. Reviewed snapshots updated (`stdio`, `directory`, `orders`); no tool is added, renamed or removed. After deployment, request a publisher rescan where supported; cached directory definitions that still list `rootPassword` will be refused rather than silently ignored.

MCP server 2.4.1 carries this tool-contract change on top of 2.4.0 (the npm registry still serves 2.3.16; 2.4.1 is the next npm candidate and includes every 2.4.0 change). No tool is added, renamed or removed; tool counts stay stdio 331, directory 252, orders 259.

Release tooling:

- `scripts/release.py prepare --component mcp` changes only the root `version` and `packages[""].version` of `package-lock.json`; a dependency that shares the current version string (for example `2.4.1`) is left untouched instead of refusing the bump. Regression test in `scripts/tests/test_release_updates.py`.

## 0.6.13 connector / 2.4.0 MCP server (stdio fixes) — 2026-10-22

Service-file audit fixes (PR #4, audit 2026-10-19):

- `download_service_file` (AI-MCP-02): the finished partial file is published with an exclusive create unless `overwrite=true` was passed, so a destination that appears after the preflight check (a concurrent download, another process) is never replaced; the call is refused with `destinationExists` and nothing is left behind. `overwrite=true` keeps replace semantics. A destination that cannot be published with an atomic hard link is refused instead of exposing a partial final file.
- `upload_service_file` (AI-MCP-03): a Firecracker data-plane chunk has a bounded deadline (30 s plus the chunk at 64 KiB/s, at most 10 minutes); a chunk that makes no progress is abandoned, the received offset is read back from the API before the retry, and an initial stalled attempt plus three retries abort the upload with its id and sent bytes. The MCP request's cancellation reaches the chunk transfer, the download fetch and operation polling; a cancelled upload aborts its open upload, including cancellation before final publication or creation of an empty upload. Download cancellation is checked after token creation and before local publication. Upload cleanup reports whether abortion was attempted and confirmed; a failed or pending cleanup keeps its upload id for follow-up. No tool, schema, annotation or scope changes.

DNS (PR #5):

- `delete_dns_zone` passes `confirm_outage` to the backend and explains the 409 refusal: when the zone is published and its domain is delegated to VPSnet (deleting it stops the domain resolving worldwide) the API answers 409 `deleteRequiresConfirmation` (`zone_serves_domain`, `confirm_field=confirm_outage`) and the tool description tells the agent to relay the refusal and and repeat the call with the new optional `confirm_outage=true` only after the user explicitly confirmed the outage. Records of a deleted zone are kept for 7 days, so a re-create within that window restores them. Tool-contract snapshot updated; new `test/dns-zone-delete-confirm.test.mjs`.

Connector bundle:

- Clarify that Functions execution follows the connection's granted daily and any reported monthly spending limits; legacy missing or null monthly values never authorize unlimited usage. Update shared skills and review expectations without changing MCP tools, schemas, annotations, scopes or handlers.
- Correct the tool-contract publication reference and distinguish a provider's further-review hold from a specific technical rejection. The MCP server stays 2.4.0; this bundle does not claim a provider approval or backend rollout.

## 0.6.12 connector / 2.4.0 MCP server — 2026-10-18

- Add the service file manager (backend `/account/services/{orderNo}/files/*`): `get_service_file_capabilities`, `list_service_files`, `stat_service_file`, `read_service_file`, `search_service_files`, `get_service_file_operation`, `create_service_directory`, `move_service_file`, `delete_service_files`, `write_service_file` (compare-and-swap), `list_service_file_uploads`, `abort_service_file_upload` and `extract_service_file_archive` (Firecracker). API keys need the explicit `files:read` / `files:manage` grants; the hosted connector maps them to `vm:files:read` / `vm:files:write`.
- Add three stdio-only transfer tools: `upload_service_file` (local path or base64; create, chunked transfer to the API chunk route or the Firecracker data plane, commit, SHA-256 check), `download_service_file` (mint, fetch without the API key, atomic local write) and `get_service_file_download_url`. They are never registered on the hosted connector, whose downloads would be bound to the gateway's address.
- Slow-guest 202 answers are polled inside the file tools; a still-running operation returns its `operationId` and the `get_service_file_operation` follow-up. Unavailable answers carry the API's reason verbatim (Firecracker `agent_update_required` / `node_update_required`, Cloud VPS `feature_disabled` while the VDS file-manager switch is off).
- VPN site-to-site: `create_network_vpn_peer` accepts `kind=site_to_site` with `site.remote_prefixes`, optional `endpoint` / keepalive and `site_down_alert`; new `set_network_vpn_site_options` (hub-and-spoke), `set_network_vpn_site_alert` (office-down e-mail), `set_network_site_route_mode` (DHCP routes or internal router) and `get_network_vpn_peer_history` (24 h raw, 7 d, 30 d, 13 months). `get_network_vpn_gateway` documents live peer statistics including `current_endpoint`. An ordinary device request is unchanged.
- Skills, resources and server instructions describe the file manager and the VPN additions. Tool counts: stdio 311 → 331, directory 235 → 252, orders 242 → 259; no tool is removed or renamed.

## 0.6.11 connector / 2.3.16 MCP server — 2026-10-14

- Add static MCP guidance resources, a canonical catalog of 28 nonlegacy OAuth scopes, and four user-invoked diagnostic prompts without expanding account access.
- Include an explicit empty Smithery URL-publishing configuration schema; OAuth remains required and catalog approval is a separate step.
- Add structured continuation guidance to service and server-purchase results: retain the original order/key, distinguish financial outcome from provisioning, and report pending progress after bounded polling without another purchase or a promised callback.
- Separate running-VM evidence from guest-agent availability and application health, including Firecracker, KVM and Windows cases; polling intervals are not completion estimates.
- Accept a reported monthly Functions limit in connected-account results, including legacy null/omitted values, without inventing a default or changing grants. Backend activation remains a separate release.
- Correct hosted impact hints for snapshot/hostname reconciliation, Functions billing-anchor repair and default-contact replacement. No names, schemas, scopes or handlers change. After deployment, request a publisher rescan where supported and inspect live versus held metadata; this source change does not establish a new approval or client refresh.
- Complete legacy stdio tool titles and missing impact hints with reviewed explicit classifications. Persisted quote/session jobs and side-effecting reads are labelled as writes; pure plan-price calculation remains read-only. This stdio-only completion preserves authored annotations and hosted descriptors; the separate hosted correction above is intentional. Tool names, handlers and permissions are unchanged.
- Pin emitted tool contracts and an independently reviewed impact policy in CI. Intentional snapshot updates require an explicit review reason and cannot run in CI.

## 0.6.10 connector / 2.3.15 MCP server

- Declare the connected-account result schema and expose matching OAuth security metadata without changing granted permissions.
- Add native OpenAI marketplace setup and explicit refresh/update guidance across clients.
- Include canonical skills in Gemini Git installs and four self-contained single-skill exports.
- Add independent release preparation, explicit read-only update checks and a verified published-artifact feed.
- Offer one advisory update check on first use in clients that load the tool and skill instructions, using the installed skill's bundled version reference.
- Document dated distribution routes and review requirements separately from live deployments and catalog approval.

## 0.6.9 connector

- Include requested-scope consent and permission-effect guidance in packaged skills and the plugin README.
- Clarify that Functions execution uses the VPSnet balance, separately from the AI subscription, and that live metadata never grants access.

## 2.3.14 MCP server

- Describe the permissions, included access and billing effects of each advertised OAuth scope using the shared backend catalog.
- Add the optional VPSnet `scope_descriptions` metadata extension, filtered to the active gateway profile; authorization enforcement is unchanged.

## 2.3.13 MCP server

- Poll network and appliance operations using `in_progress` and `next_check_seconds`; treat waiting reasons as progress.
- Include explicit progress hints in networking tool results and preserve port activation follow-up identifiers.

## 0.6.8 connector

- Explain OAuth reconnect after expired or revoked authorization, including local and remote CLI callbacks.
- Clarify that consent presets can grant only requested permissions and additional scopes need a new authorization request.
- Include the reconnect guidance in shared client skills.

## 2.3.12 MCP server

- Provide human-readable annotation titles for every tool across hosted and local connections.
- Expand local input-schema references so guest DNS resolvers and other shared parameters expose their types directly without changing validation.
- Preserve complete networking parameter schemas and their strict validation in hosted connections.
- Link VM file tools to the public API reference.

## 0.6.7 connector / 2.3.11 MCP server

- Mark `browse_restore_files` as non-read-only because it starts asynchronous browse work, while retaining `services:read`; functionality and authorization scopes are unchanged.

## 0.6.6 connector / 2.3.10 MCP server

- Correct native private-network setup for existing servers and polling of network changes.
- Preserve application action retries and expose rollback, inspection and recipe-validation follow-up tools.
- Preserve SSL processing states, certificate failure explanations and DNS record identity.
- Expose guest DNS resolver settings and retrying failed DNS zone publication.
- Add Firecracker backup and Functions history reads, pagination, and partial Function updates.
- Require stable backup request keys and explicit dedicated-server reinstall consent.
- Quote API-key server orders before charging and require approval of the exact total and billing period.

## 2.3.9 MCP server

- Describe VM inspection and file reading as persisted operations with non-destructive write annotations.
- Preserve diagnostic and file-read permissions and read-only result polling.

## 2.3.8 MCP server

- Mark private network DNS replacement as destructive because resolver changes can interrupt guest name resolution.

## 2.3.7 MCP server

- Describe public DNS and registrar effects with accurate tool annotations.
- Clarify nameserver glue creation and replacement while preserving its write permissions.
- Align external-effect hints for application access, notifications, container adoption and Function deletion.

## 2.3.6 MCP server

- Expose individual application and certificate lifecycle actions with dedicated schemas and permissions.
- Correct destructive and external-effect annotations for network, application, Function and DNS tools.
- Preserve existing client calls and the hosted domain-verification endpoint across deployments.

## 0.6.5 connector

- Clarify directory descriptions and Functions permission requirements.
- Keep existing execution safeguards and MCP server behavior.

## 0.6.4 connector / 2.3.5 MCP server

- Use illustrative service identifiers in tool descriptions and examples.
- Simplify public documentation and local configuration exclusions.
- Omit the proxy version from response headers.

## 0.6.3 connector / 2.3.4 MCP server

- Show purchase tools only when both the connected application policy and granted order permissions allow them.
- Preserve management capability discovery and explain the exact permission needed for a requested action.
- Request additional consent through the existing VPSnet connection.

## 0.6.2 connector / 2.3.3 MCP server

- SSH key installation requires VM execution permission.

## 0.6.1 connector / 2.3.2 MCP server

- Add native Gemini CLI and Cursor packaging, alongside the portable plugin and Claude connector.
- Share task skills and one OAuth endpoint across distribution formats.
- Add scoped Kiro setup and registry submission metadata for broader discovery.
- Make release artifacts reproducible and validate their metadata, referenced files and credential boundaries.
- Route managed SSH key deployment through the delegated runtime session.
- Keep directory instructions focused on existing services and reject purchase workflows in bundled client guidance.
- Configure non-production runtime pairing explicitly without bundling internal deployment addresses.

Package preparation does not imply publication or approval in a provider directory.

## 0.5.1 connector / 2.3.1 MCP server

- Manage services and approve purchases through one VPSnet connection.
- Change purchase permissions in the VPSnet panel without reconnecting the AI.
- Purchase tools follow the connected application’s capabilities and the customer’s explicit spending approval.

## 0.5.0 connector / 2.3.0 MCP server

- Optional custom OAuth connection for server and domain orders paid from account balance.
- Separate purchase consent, daily and monthly spending limits, exact-price confirmation and persistent purchase receipts.
- The directory connector continues to manage existing services without purchase tools.

## 0.4.0 connector / 2.2.0 MCP server

- Separate diagnostic, file reading, file editing and administrator permissions.
- Fixed VM inventory, exclusive file creation, bounded log reads and recovery copies.
- Clearer authorization challenges and permissions for recovery operations.
- Directory profile excludes pricing, upgrade and purchasing discovery tools.
- Consistent plugin, marketplace and registry versions; updated Windows provisioning guidance.

The npm CLI version is independent of the connector package version.
