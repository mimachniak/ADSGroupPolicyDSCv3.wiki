# Resource: ActiveDirectory.GroupPolicy/GPO

Manages Group Policy Objects (GPOs): create, update, remove, and inspect state.

## Operations

- `get`
- `test`
- `set`
- `export`

What-if is supported via DSC CLI:

```powershell
dsc config set -w -f <file>.dsc.yaml
```

### Export

```powershell
dsc config export -f <file>.dsc.yaml -o yaml > gpo-current-state.dsc.yaml
```

Declaring `name` scopes the export to that single GPO; omitting it exports every GPO in the domain. See `export-inventory.dsc.yaml` and `export-all-resources.dsc.yaml` in the `examples` folder.

## Required properties

| Property | Type | Notes |
|---|---|---|
| `name` | string | GPO display name. |

## Optional properties

| Property | Type | Notes |
|---|---|---|
| `comment` | string/null | GPO comment/description. |
| `domain` | string/null | FQDN domain override. |
| `server` | string/null | Domain controller override. |
| `starterGpoName` | string/null | Starter GPO display name for initial creation. |
| `gpoStatus` | enum/null | `AllSettingsEnabled`, `UserSettingsDisabled`, `ComputerSettingsDisabled`, `AllSettingsDisabled`. |
| `ensure` | enum/null | `Present` (default) or `Absent`. |
| `_exist` | boolean/null | Deprecated alias of ensure semantics. |

## Read-only output properties

- `id`
- `owner`
- `_inDesiredState`

## Required-only example

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
  - name: Create base GPO
    type: ActiveDirectory.GroupPolicy/GPO
    properties:
      name: DSC-Test
```

## Full example (required + optional)

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
metadata:
  Microsoft.DSC:
    securityContext: elevated
resources:
  - name: Manage baseline GPO
    type: ActiveDirectory.GroupPolicy/GPO
    properties:
      name: Contoso Security Baseline
      comment: Security baseline policy
      domain: contoso.com
      server: dc01.contoso.com
      starterGpoName: Windows Baseline Starter
      gpoStatus: AllSettingsEnabled
      ensure: Present
```
