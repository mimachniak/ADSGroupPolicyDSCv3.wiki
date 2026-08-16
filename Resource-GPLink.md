# Resource: ActiveDirectory.GroupPolicy/GPLink

Manages links between a GPO and AD targets (OU, domain, site).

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
dsc config export -f <file>.dsc.yaml -o yaml > gpo-links-current.dsc.yaml
```

Declaring `gpoName` filters the export to links for that GPO; declaring `target` scopes it to a single OU/domain/site instead. Omit both to export every link in the domain (requires the ActiveDirectory module to enumerate targets). See `export-linked-to-ou-.dsc.yaml` in the `examples` folder.

## Required properties

| Property | Type | Notes |
|---|---|---|
| `gpoName` | string | GPO display name to link. |
| `target` | string | LDAP DN of OU/domain/site. |

## Optional properties

| Property | Type | Notes |
|---|---|---|
| `linkEnabled` | enum/null | `Yes`, `No`, `Unspecified`. |
| `enforced` | enum/null | `Yes`, `No`, `Unspecified`. |
| `order` | integer/null | Link order, min `1`. |
| `domain` | string/null | Domain override. |
| `server` | string/null | DC override. |
| `ensure` | enum/null | `Present` (default) or `Absent`. |
| `_exist` | boolean/null | Deprecated alias of ensure semantics. |

## Read-only output properties

- `gpoId`
- `_inDesiredState`

## Required-only example

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
  - name: Link policy to workstation OU
    type: ActiveDirectory.GroupPolicy/GPLink
    properties:
      gpoName: DSC-Test
      target: ou=Workstations,dc=contoso,dc=com
```

## Full example (required + optional)

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
metadata:
  Microsoft.DSC:
    securityContext: elevated
resources:
  - name: Manage workstation link
    type: ActiveDirectory.GroupPolicy/GPLink
    properties:
      gpoName: Contoso Security Baseline
      target: ou=Workstations,ou=Computers,dc=contoso,dc=com
      linkEnabled: Yes
      enforced: No
      order: 1
      domain: contoso.com
      server: dc01.contoso.com
      ensure: Present
```
