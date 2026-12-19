# Changelog

All notable changes to `coder-paymos` (`registry/paymos-labs/modules/paymos-cli`) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-19

### Added

- Initial Coder Registry module `registry/paymos-labs/modules/paymos-cli` targeting `registry.coder.com/paymos-labs/paymos-cli/coder`.
- Namespace profile `registry/paymos-labs/README.md`, namespace avatar `registry/paymos-labs/.images/avatar.svg`, and shared module icon `.icons/paymos.svg`.
- Pinned installation of `Paymos-labs/paymos-cli` `v1.0.0` for Linux `amd64` and `arm64` with fail-closed SHA-256 verification against both `SHA256SUMS.txt` and built-in release digests (`1884d2839e55fa5ca98319ebc7335200bb54670014ac850d32a086328f92323e` for `linux_amd64`, `b4f6819ef548f2664a3a5b6a626920ab4fa223be0cb3afdc5fb63a039c22594f` for `linux_arm64`).
- Pure POSIX `sh` (`#!/usr/bin/env sh`) installer (`run.sh`) compatible with Debian, Ubuntu, Alpine Linux, and NixOS workspaces without `sudo`.
- Restart-safe release cache and install logs under `$HOME/.coder-modules/paymos-labs/paymos-cli/`.
- Restricted and air-gapped environment support via `download_base_url` (internal HTTPS mirror), `install_paymos = false`, `paymos_bin` (bring-your-own binary), and optional `sha256_linux_amd64` / `sha256_linux_arm64` overrides.
- Optional `PAYMOS_BASE_URL` `coder_env` export defaulting to `https://api.paymos.io` (HTTPS-only validation) with zero secret inputs in Terraform state.
- Fail-closed `coder exp sync` integration exposed through the `scripts` output.
- Native OpenTofu/Terraform test suite (`main.tftest.hcl`) and Coder Registry Bun container test suite (`main.test.ts`).
