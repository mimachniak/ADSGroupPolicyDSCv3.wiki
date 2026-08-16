# Resource: ActiveDirectory.GroupPolicy/GPPrefRegistryValue

Manages Group Policy Preferences registry items in a GPO with:

- `Get-GPPrefRegistryValue`
- `Set-GPPrefRegistryValue`
- `Remove-GPPrefRegistryValue`

Unlike `GPRegistryValue`, preference items support `action` (`Create`, `Replace`, `Update`, `Delete`) and support all major registry hives.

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
dsc config export -f <file>.dsc.yaml -o yaml > gpo-pref-registry-values-current.dsc.yaml
```

Declaring `gpoName` scopes the export to every preference registry item in that single GPO (both `User` and `Computer` context); omitting it exports items for every GPO. Binary values are exported as a compact Base64 string. See `export-gpo-pref-registry-values.dsc.yaml` in the `examples` folder.

## Required properties

| Property | Type | Notes |
|---|---|---|
| `gpoName` | string | GPO display name. |
| `context` | enum | `User` or `Computer`. |
| `key` | string | Registry key path (HKCR/HKCU/HKLM/HKU/HKCC). |

## Optional properties

| Property | Type | Notes |
|---|---|---|
| `valueName` | string/null | Registry value name. Omit for key-only preference item. |
| `action` | enum/null | `Create`, `Replace`, `Update`, `Delete`. Required for `ensure: Present`. |
| `type` | enum/null | `String`, `ExpandString`, `Binary`, `DWord`, `MultiString`, `QWord`. Required when `valueName` is set. |
| `value` | string/integer/number/array/null | Required when `valueName` is set. |
| `order` | integer/null | Processing order, min `1`. |
| `disabled` | boolean/null | Creates the item disabled when `true`. |
| `domain` | string/null | Domain override. |
| `server` | string/null | DC override. |
| `ensure` | enum/null | `Present` (default) or `Absent`. |
| `_exist` | boolean/null | Deprecated alias of ensure semantics. |

## Read-only output properties

- `disabledDirectly`
- `_inDesiredState`

## Required-only example

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
  - name: Query pref item set
    type: ActiveDirectory.GroupPolicy/GPPrefRegistryValue
    properties:
      gpoName: DSC-Test
      context: User
      key: HKCU\Software\Policies\Microsoft\Windows\Control Panel
```

## Full example (required + optional)

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
metadata:
  Microsoft.DSC:
    securityContext: elevated
resources:
  - name: Manage pref item
    type: ActiveDirectory.GroupPolicy/GPPrefRegistryValue
    properties:
      gpoName: DSC-Test
      context: User
      key: HKCU\Software\Policies\Microsoft\Windows\Control Panel
      valueName: ScreenSaveIsSecure
      action: Update
      type: String
      value: '1'
      order: 1
      disabled: false
      domain: contoso.com
      server: dc01.contoso.com
      ensure: Present
```
