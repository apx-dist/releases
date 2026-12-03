# apx releases

Signatures for apx's dedicated installation releases. Each release here holds release notes and one file,
`apx-installation-<version>.sigstore.json`: the Sigstore signature of the private package `@apx-dist/installer` at
that version. No code is published here.

An installation's `scripts/verify-release.sh` downloads the signature and checks, before anything of the package runs,
that it was made by apx's release workflow on main (certificate identity
`https://github.com/MarsX-Private/apx/.github/workflows/release.yml@refs/heads/main`, issuer
`https://token.actions.githubusercontent.com`). The signing is keyless and recorded in Sigstore's public log.
