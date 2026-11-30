# Security policy

## Reporting a vulnerability

Report vulnerabilities in this module privately, through [GitHub's private vulnerability reporting](https://github.com/libre-devops/puppet-azure-key-vault/security/advisories/new). Do not open a public issue.

Vulnerabilities in Azure Key Vault or the identity endpoints go to the [Microsoft Security Response Center](https://msrc.microsoft.com/report).

## What the module handles that is sensitive

- **Secrets.** Each is returned as `Sensitive`, so Puppet never shows it in reports or logs, and as a `Deferred` function it is fetched on the machine when Puppet applies, so it is never in a catalogue or on a Puppet server.
- **Tokens.** Access tokens stay in memory for one apply and are never logged or written to disk.
- **The Azure Arc challenge file.** Only root can read it, so only Puppet running as root can get the server's token, as Microsoft designed.
- **Identity.** Give the machine's identity the Key Vault Secrets User role on the vaults it needs, and nothing more.
- **Releases.** Tags are signed, and the Forge archive is built and published by CI from the tagged commit.
