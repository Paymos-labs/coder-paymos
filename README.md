# Paymos CLI — Coder Registry Module (`coder-paymos`)

Official [Coder Registry](https://registry.coder.com) Terraform module (`registry.coder.com/paymos-labs/paymos-cli/coder`) that installs the pinned, SHA-256-verified [Paymos CLI](https://github.com/Paymos-labs/paymos-cli) (`paymos`) inside Linux Coder workspaces.

[Paymos](https://paymos.io/) is a custodial cryptocurrency payment processor with a unified double-entry ledger per asset, supporting 4 stablecoins (`USDT`, `USDC`, `USD1`, `DAI`, 2 decimal places) and gold-backed `XAUT` (6 decimal places) across 13 mainnet deposit networks (`TRC20`, `ERC20`, `BEP20`, `POLYGON`, `ARBITRUM`, `OPTIMISM`, `BASE`, `TON`, `AVAX`, `SOL`, `NEAR`, `SUI`, `PLASMA`) and 11 withdrawal networks (`NEAR` and `SUI` are deposit-only), with invoicing in 45 ISO 4217 fiat currencies or crypto. Standard incoming processing is 1.0% (reduced down to 0.3% on request for high-volume merchants) with 0% Paymos withdrawal commission (disclosed subsidised network fee only).

## Repository Layout

This repository mirrors the exact `coder/registry` directory layout so the module can be consumed standalone or submitted directly to `coder/registry`:

```text
.
├── .icons/
│   └── paymos.svg                                  # Shared Paymos SVG icon
├── registry/
│   └── paymos-labs/
│       ├── .images/
│       │   └── avatar.svg                          # 512x512 square namespace avatar
│       ├── README.md                               # Coder Registry namespace profile
│       └── modules/
│           └── paymos-cli/
│               ├── README.md                       # Coder Registry module documentation
│               ├── main.tf                         # Terraform >= 1.0 / coder >= 2.13 module
│               ├── run.sh                          # POSIX sh installer with fail-closed SHA-256 checks
│               ├── main.tftest.hcl                 # Native OpenTofu / Terraform tests
│               └── main.test.ts                    # Coder Registry Bun container test suite
├── .github/workflows/ci.yml
├── CHANGELOG.md
├── LICENSE
└── SECURITY.md
```

## Quick Start

Add the module to a Coder workspace template:

```tf
module "paymos_cli" {
  count    = data.coder_workspace.me.start_count
  source   = "registry.coder.com/paymos-labs/paymos-cli/coder"
  version  = "1.0.0"
  agent_id = coder_agent.main.id
}
```

See [registry/paymos-labs/modules/paymos-cli/README.md](registry/paymos-labs/modules/paymos-cli/README.md) for all configuration modes, including internal HTTPS mirrors (`download_base_url`), bring-your-own binary mode (`install_paymos = false`, `paymos_bin`), non-hardcoded secret-manager authentication, downstream `coder exp sync` serialization, and network egress documentation.

## Security Highlights

- **Pinned releases & dual SHA-256 verification:** Defaults to `Paymos-labs/paymos-cli` `v1.0.0` (`linux/amd64` and `linux/arm64`) with fail-closed verification against both `SHA256SUMS.txt` and built-in pinned digests.
- **Zero secrets in Terraform state:** Never accepts `PAYMOS_API_KEY`, `PAYMOS_API_SECRET`, or `PAYMOS_WEBHOOK_SECRET` as Terraform variables; credentials are loaded at runtime via environment variables or workspace secret managers.
- **Single canonical API host:** `base_url` defaults to `https://api.paymos.io` (serving both Production and Sandbox via key prefix) and rejects non-HTTPS URLs.
- **Pure POSIX `sh`, zero `sudo`:** Runs unprivileged on Debian, Ubuntu, Alpine Linux, and NixOS without requiring `bash` or root privileges.

## Local Validation

```sh
cd registry/paymos-labs/modules/paymos-cli
tofu init -backend=false
tofu fmt -check
tofu validate
tofu test
```

## Documentation & Resources

- [Paymos](https://paymos.io/)
- [Paymos Overview](https://paymos.io/docs/overview)
- [Official Server SDKs](https://paymos.io/docs/server-sdks)
- [Webhooks Reference](https://paymos.io/docs/webhooks)
- [Webhook Signature Verification](https://paymos.io/docs/webhooks/verify)
- [Supported Currencies & Networks](https://paymos.io/docs/supported-currencies)
- [Sandbox & Testing Guide](https://paymos.io/docs/testing)
- [API Error Codes](https://paymos.io/docs/errors/codes)
- [Pricing](https://paymos.io/pricing)

## Security & Support

- Security reports: **security@paymos.io** (see [SECURITY.md](SECURITY.md))
- Support: **support@paymos.io**
- License: [MIT](LICENSE) — Copyright (c) 2026 Paymos Labs
