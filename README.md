<div align="center">
  <a href="https://libredevops.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://libredevops.org/assets/libre-devops-white.png">
      <img alt="Libre DevOps" src="https://libredevops.org/assets/libre-devops-black.png" width="300">
    </picture>
  </a>
</div>

# Puppet module: Azure Key Vault

Fetches secrets from Azure Key Vault on the machine itself when Puppet applies, with the machine's own identity: a managed identity on an Azure VM, or the identity Azure Arc gives a server outside Azure. For OpenVox and Puppet. No secret goes in the image, the catalogue, the Puppet server or the deployment's user data: only the name of the vault and the secret.

[![CI](https://github.com/libre-devops/puppet-azure-key-vault/actions/workflows/ci.yml/badge.svg)](https://github.com/libre-devops/puppet-azure-key-vault/actions/workflows/ci.yml)
[![Licence](https://img.shields.io/github/license/libre-devops/puppet-azure-key-vault)](./LICENSE)

---

> **Being written.** This page sets out the design. Nothing is released yet.

## What it will do

| Part | What it is |
|---|---|
| `azure_key_vault::secret` | A function to use as `Deferred`, so the agent resolves it when it applies the catalogue: returns the secret's value as `Sensitive`. |
| `azure_key_vault::lookup` | A Hiera backend (`lookup_key`), for a hierarchy level whose keys come from Key Vault. |

```puppet
class { 'mde_linux':
  onboarding_content => Deferred('azure_key_vault::secret', ['kv-ldo-uks-prd', 'mde-onboarding-package']),
}
```

### Signing in

| Where the machine runs | How it gets a token |
|---|---|
| An Azure VM or scale set | Its managed identity, from the Instance Metadata Service (`169.254.169.254`). A user-assigned identity is chosen by client ID. |
| A server connected to Azure Arc | The Arc agent's identity endpoint on the server, with the challenge file only root can read, as Microsoft documents. Connect the server with [`libredevops-azure_arc`](https://github.com/libre-devops/puppet-azure-arc). |

The identity needs the **Key Vault Secrets User** role on the vault, or a `get` access policy on secrets.

### Behaviour

- Every call retries on network errors, throttling (429) and server errors (5xx), waiting longer each time.
- A token is fetched once per apply and reused.
- The Azure public cloud, Azure US Government and Azure China.
- A secret's version can be pinned; otherwise the current one is used.
- The Hiera backend only asks Key Vault for keys that match a pattern, so ordinary lookups never leave the machine, and maps Hiera's `::` to the dashes Key Vault names allow.

## Tests

Unit tests stub every call to Azure. Acceptance tests will run against a small stand-in for the identity endpoints and Key Vault in the test container, so CI needs no Azure subscription.

## Prior art

[TraGicCode's `tragiccode-azure_key_vault`](https://github.com/TraGicCode/tragiccode-azure_key_vault) did this first, and showed the way. This module is written from scratch, from Microsoft's documentation of the Instance Metadata Service, the Azure Arc identity endpoint and the Key Vault REST API, and is not a fork: it shares none of that module's code, and is under the MIT licence.

## Sources

| Topic | Page |
|---|---|
| Managed identity tokens on Azure VMs | [Microsoft Learn: How to use managed identities for Azure resources on an Azure VM to acquire an access token](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-to-use-vm-token) |
| Managed identity on Azure Arc-enabled servers | [Microsoft Learn: Authenticate against Azure resources with Azure Arc-enabled servers](https://learn.microsoft.com/en-us/azure/azure-arc/servers/managed-identity-authentication) |
| Reading a secret | [Microsoft Learn: Key Vault REST API, Get Secret](https://learn.microsoft.com/en-us/rest/api/keyvault/secrets/get-secret/get-secret) |

## Licence

[MIT](./LICENSE).
