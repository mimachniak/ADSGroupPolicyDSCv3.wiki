# Resource: ActiveDirectory.GroupPolicy/GPRegistryValue

Manages Administrative Template-style registry policy values in a GPO with:

- `Get-GPRegistryValue`
- `Set-GPRegistryValue`
- `Remove-GPRegistryValue`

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
dsc config export -f <file>.dsc.yaml -o yaml > gpo-registry-values-current.dsc.yaml
```

Declaring `gpoName` scopes the export to every registry policy value in that single GPO; omitting it exports registry values for every GPO. Binary values are exported as a compact Base64 string. See `export-gpo-registry-values.dsc.yaml` in the `examples` folder.

## Required properties

| Property | Type | Notes |
|---|---|---|
| `gpoName` | string | GPO display name. |
| `key` | string | Must be under HKLM/HKEY_LOCAL_MACHINE or HKCU/HKEY_CURRENT_USER. |
| `valueName` | string | Registry value name. |

## Optional properties

| Property | Type | Notes |
|---|---|---|
| `type` | enum/null | `String`, `ExpandString`, `Binary`, `DWord`, `MultiString`, `QWord`. Required for `ensure: Present`. |
| `value` | string/integer/number/array/null | Required for `ensure: Present`. |
| `domain` | string/null | Domain override. |
| `server` | string/null | DC override. |
| `ensure` | enum/null | `Present` (default) or `Absent`. |
| `_exist` | boolean/null | Deprecated alias of ensure semantics. |

## Read-only output properties

- `policyState`
- `_inDesiredState`

## Required-only example

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
  - name: Query one GP registry policy value
    type: ActiveDirectory.GroupPolicy/GPRegistryValue
    properties:
      gpoName: DSC-Test
      key: HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop
      valueName: ScreenSaveTimeOut
```

## Full example (required + optional)

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
metadata:
  Microsoft.DSC:
    securityContext: elevated
resources:
  - name: Enforce screen saver timeout policy
    type: ActiveDirectory.GroupPolicy/GPRegistryValue
    properties:
      gpoName: DSC-Test
      key: HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop
      valueName: ScreenSaveTimeOut
      type: String
      value: 60
      domain: contoso.com
      server: dc01.contoso.com
      ensure: Present
```
