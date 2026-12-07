# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities **privately** using GitHub Security Advisories on the affected repository (or on [`beichenmc/beichenmc`](https://github.com/beichenmc/beichenmc/security/advisories) for core server, proxy, or plugin-sandbox issues).

**Do not** open public GitHub issues, discussions, or pull requests for undisclosed vulnerabilities.

Please include:
1. Affected repository, version/commit SHA, and binary or `.wasm` target.
2. Minimal reproduction steps or proof-of-concept.
3. Expected versus observed behavior and security impact (for example: privilege escalation, permission bypass, crash/DoS, SSRF, or sandbox escape).

## Architecture Reminder

- `beichenmc` is a backend server (`online_mode = false`) with no built-in Mojang session authentication or wire encryption. Always bind `beichenmc` to `127.0.0.1` or a private network behind `beichenmc-proxy` or Velocity with modern forwarding enabled.
- WASM plugins execute inside Wasmtime with capability-gated manifests (`<plugin>.toml`). Never grant `[db]`, `[egress]`, or `[world-nbt]` permissions to untrusted plugins.
