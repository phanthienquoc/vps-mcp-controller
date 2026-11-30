# Implementation status

Updated: 2026-11-30

## Merged into master

- [x] MCP Gateway and Root Agent architecture, immutable deployment workflow and read-only VPS preflight.
- [x] Self-hosted OAuth authorization server; no Keycloak or external identity service.
- [x] Authorization Code + PKCE S256, OAuth authorization-server metadata and RFC 9728 path-specific protected-resource metadata discovery.
- [x] DCR for public clients with exact HTTPS redirect URI matching and per-client grant enforcement.
- [x] Bootstrap administrator with scrypt password hashing and persistent OAuth state.
- [x] RS256 access tokens, five-minute expiry, resource audience, scope and JWKS.
- [x] Refresh-token rotation, family revocation on reuse and revocation endpoint.
- [x] Callback-ID-specific redirect URI support and hardened session/CSRF handling.
- [x] SQLite WAL-safe online backup instructions.
- [x] Restricted OAuth-only bootstrap: Root Agent tools fail closed, the Gateway Pod has no Root Agent socket mount, and a separate bootstrap approval gate is required.
- [x] Trusted deployment checkout and root deploy entrypoint enforce root ownership, a non-root SSH deploy caller, immutable commit reachability from `origin/master`, and manifest extraction only from the verified commit.
- [x] GHCR read credentials are streamed over SSH stdin; the image-pull Secret is created from a temporary mode-0600 Docker config in a mode-0700 directory, with cleanup on success and failure.
- [x] Deploy workflow verifies the exact `GITHUB_SHA`, successful CI for that exact master commit, target `tce-k3s-01`, SSH port 22, a non-root user, strict pinned host-key checking and read-only preflight before image publication.
- [x] Root deploy entrypoint checks each deployment manifest is root-owned, non-symlinked, not group/world-writable and not writable by the invoking SSH deploy user.
- [x] Contract tests cover immutable SHA provenance, trusted checkout ownership, manifest permissions, GHCR credential handling and deployment gates.

## Production bootstrap readiness

- [x] Let's Encrypt Certificate `mcp-mrcute-space` and TLS Secret `mcp-mrcute-space-tls` were reported Ready in user-provided VPS output on 2026-11-28.
- [ ] Review fresh user-run output from the read-only VPS preflight command below.
- [ ] Confirm the GitHub Environment `tce-k3s-01` deployment gates and required secrets through the approved workflow execution; never expose their values.
- [ ] Dispatch `deploy-vps.yml` only after the preflight passes and the exact master SHA has successful CI.
- [ ] Verify Gateway rollout, HTTPS health, OAuth metadata, login, DCR, PKCE, token audience/scope and the exact ChatGPT callback end-to-end.
- [ ] Keep Root Agent tools disabled until independent security review, trusted-proxy review, backup/restore rehearsal and signing-key rotation rehearsal pass.

## Required read-only preflight

```bash
sudo bash /opt/vps-mcp-controller/scripts/preflight-vps.sh
```

The command is read-only. Do not run installers or the production deployment workflow until its complete output has been reviewed.

## Safety boundaries

The restricted bootstrap Gateway does not mount the Root Agent socket and registers no VPS administration tools. Merging code does not deploy it. Production deployment remains a separate gated workflow; no privileged installation or production deployment is authorized by this status update.
