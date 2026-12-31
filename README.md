## terraform-azurerm-fencer-scanner

Terraform module that gives [Fencer](https://www.fencer.dev) the read-only Azure access its configuration
scanning needs, and no more.

The module creates an Entra ID app registration and a service principal, and makes a client secret. It
assigns the built-in **Reader** role and a custom role with the few extra actions Fencer needs. It can
also assign the roles for container scanning.

The module replaces the manual portal steps in the Fencer Azure connection wizard. Apply it instead of
clicking through them.

### Usage

```hcl
module "fencer_scanner" {
  source  = "Fencer-Security/fencer-scanner/azurerm"
  version = "~> 1.0"

  subscription_id = "00000000-0000-0000-0000-000000000000"
}

output "tenant_id"     { value = module.fencer_scanner.tenant_id }
output "client_id"     { value = module.fencer_scanner.client_id }
output "client_secret" {
  value     = module.fencer_scanner.client_secret
  sensitive = true
}
```

After `terraform apply`, copy the `tenant_id`, `client_id`, and `client_secret` into the Azure connection
form in Fencer. To read the secret, run `terraform output -raw client_secret`.

### Use from Pulumi

Pulumi uses this module directly. You do not rewrite it. Add the module to your project. Then create the
generated `Module` component. This works in TypeScript, Python, Go, and YAML.

```bash
pulumi package add terraform-module Fencer-Security/fencer-scanner/azurerm 1.0.0 fencerscanner
```

```ts
import * as fencerscanner from "@pulumi/fencerscanner";

const scanner = new fencerscanner.Module("fencer-scanner", {
  subscription_id: "00000000-0000-0000-0000-000000000000",
});

export const tenantId = scanner.tenant_id;
export const clientId = scanner.client_id;
export const clientSecret = scanner.client_secret;
```

The inputs and outputs are the same as the module variables and outputs below.

### What gets created

- An Entra ID app registration and service principal (`Fencer Scanner`), with a client secret.
- A **Reader** role assignment at the subscription scope.
- A custom role (`Fencer Scanner Role`) and its assignment. The role has the extra actions Fencer needs
  ([`role_actions.txt`](./role_actions.txt)). It also has the data actions that read the agents in your
  Microsoft Foundry projects ([`role_data_actions.txt`](./role_data_actions.txt)).
- Optional, for container scanning: `AcrPull` on the listed container registries, and
  `Azure Kubernetes Service Cluster Admin Role` on the listed AKS clusters.

Fencer generates `role_actions.txt` and `role_data_actions.txt` from one source of truth. The console
instructions, this module, and Fencer's connection validation all come from that source. So they stay
the same. Do not edit these files by hand.

> **Security note:** Terraform writes the client secret into the state. Use a secure, encrypted remote
> backend. Treat the state as sensitive.

### Container scanning (optional)

```hcl
module "fencer_scanner" {
  source  = "Fencer-Security/fencer-scanner/azurerm"
  version = "~> 1.0"

  subscription_id = "00000000-0000-0000-0000-000000000000"

  enable_container_scanning = true
  acr_ids                   = ["/subscriptions/.../registries/myregistry"]
  aks_cluster_ids           = ["/subscriptions/.../managedClusters/mycluster"]
}
```

AKS scanning needs local accounts on the cluster. Local accounts are on by default.

### Custom permissions

By default, the custom role uses Fencer's action list (`role_actions.txt`) and data action list
(`role_data_actions.txt`). Set `override_actions` or `override_data_actions` to replace a full list with
a list you own. You get the default list or your list, never a mix. If `override_data_actions` is an
empty list, Fencer's AI agent inventory does not show your Microsoft Foundry agents. Fencer still scans
everything else.

```hcl
module "fencer_scanner" {
  source  = "Fencer-Security/fencer-scanner/azurerm"
  version = "~> 1.0"

  subscription_id = "00000000-0000-0000-0000-000000000000"

  override_actions = ["Microsoft.Compute/virtualMachines/read"]
}
```

> **Notes:** when you override a list, you must keep it aligned with what Fencer needs. If you remove
> actions, scans can have gaps. An override changes only the *custom* role. The module always assigns the
> built-in **Reader** role, and Reader still grants broad `*/read` across the subscription.
> `enable_container_scanning` controls container *scanning* (image pull and cluster admin) on its own. It
> is off by default.

### Inputs

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | :---: |
| `subscription_id` | Azure subscription to grant scanning access to. | `string` | n/a | yes |
| `application_name` | Display name of the app registration. | `string` | `"Fencer Scanner"` | no |
| `custom_role_name` | Name of the custom role for additional actions. | `string` | `"Fencer Scanner Role"` | no |
| `client_secret_validity` | Client secret lifetime as a Go duration. | `string` | `"17520h"` | no |
| `override_actions` | Full action list to use instead of Fencer's default custom-role actions. | `list(string)` | `null` | no |
| `override_data_actions` | Full data action list to use instead of Fencer's default (reading Microsoft Foundry agents). | `list(string)` | `null` | no |
| `enable_container_scanning` | Assign the ACR/AKS roles for container scanning. | `bool` | `false` | no |
| `acr_ids` | Container registry resource IDs to grant AcrPull on. | `list(string)` | `[]` | no |
| `aks_cluster_ids` | AKS cluster resource IDs to grant Cluster Admin on. | `list(string)` | `[]` | no |

### Outputs

| Name | Description |
| --- | --- |
| `tenant_id` | Directory (tenant) ID. Paste it into Fencer. |
| `client_id` | Application (client) ID. Paste it into Fencer. |
| `client_secret` | Client secret value (sensitive). Paste it into Fencer. |
| `subscription_id` | The subscription access was granted to. |

### Requirements

- Terraform `>= 1.5`
- azuread provider `>= 3.0`, azurerm provider `>= 3.0`

### License

[MIT](./LICENSE)
