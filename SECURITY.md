# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in `coder-paymos` (the Paymos CLI Coder Registry module), please report it privately to **security@paymos.io** rather than opening a public GitHub issue.

Please include:

- Module version and commit hash
- Affected Coder workspace image / OS / architecture (`linux/amd64` or `linux/arm64`)
- Steps to reproduce the issue (with all API keys, secrets, and webhook secrets redacted)
- Potential security impact

We acknowledge security reports promptly and coordinate responsible disclosure.

## Security Design

- **Zero secrets in Terraform state or CLI arguments:** This module intentionally does **not** accept `PAYMOS_API_KEY`, `PAYMOS_API_SECRET`, `PAYMOS_WEBHOOK_SECRET`, or `PAYMOS_WEBHOOK_SECRET_SECONDARY` as Terraform variables. Supply credentials strictly at runtime via environment variables or a workspace secret manager (such as HashiCorp Vault or 1Password).
- **Fail-closed SHA-256 verification:** Release tarballs from `Paymos-labs/paymos-cli` require a pinned SHA-256 digest before any network download (`v1.0.0` built-in, or caller-supplied `sha256_linux_amd64` / `sha256_linux_arm64` for newer versions) and are verified against both `SHA256SUMS.txt` and the pinned digest. Archive entries are validated against absolute paths and `..` traversal before extracting only `paymos`, cached binaries are re-verified via `.binary-sha256`, staging and symlink replacement are atomic on the target filesystem, and any failure aborts without completing `coder exp sync`.
- **HTTPS-only transport and host pinning:** `base_url` defaults to the single canonical Paymos Merchant API host `https://api.paymos.io` (serving both Production `pk_live_*`/`rk_live_*` and Sandbox `pk_test_*`/`rk_test_*` keys) and rejects non-HTTPS URLs. `download_base_url` also enforces HTTPS-only URLs and rejects embedded credentials, query strings, fragments, and shell metacharacters.
- **Unprivileged workspace execution:** The installer targets `$HOME/.local/bin` by default and never invokes `sudo`.
- **Strict input validation and safe POSIX quoting:** Every Terraform variable is validated against strict allowlists, and `run.sh` uses POSIX `sh` single-quoted parameter binding without `eval`.

## Supported Versions

| Version | Supported |
| ------- | --------- |
| `1.x`   | Yes       |
