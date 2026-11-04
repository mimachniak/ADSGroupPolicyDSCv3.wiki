# Examples: All Resources

This page provides:

- one required-only sample for each resource
- one full sample (required + optional properties)
- one combined document that uses all resources together

## 1. Required-only samples

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:
  - name: GPO required only
    type: ActiveDirectory.GroupPolicy/GPO
    properties:
      name: DSC-Test

  - name: GPLink required only
    type: ActiveDirectory.GroupPolicy/GPLink
    properties:
      gpoName: DSC-Test
      target: ou=Workstations,dc=contoso,dc=com

  - name: GPRegistryValue required only
    type: ActiveDirectory.GroupPolicy/GPRegistryValue
    properties:
      gpoName: DSC-Test
      key: HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop
      valueName: ScreenSaveTimeOut

  - name: GPPrefRegistryValue required only
    type: ActiveDirectory.GroupPolicy/GPPrefRegistryValue
    properties:
      gpoName: DSC-Test
      context: User
      key: HKCU\Software\Policies\Microsoft\Windows\Control Panel
```

## 2. Full property samples (per resource)

### GPO

```yaml
- name: GPO full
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

### GPLink

```yaml
- name: GPLink full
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

### GPRegistryValue

```yaml
- name: GPRegistryValue full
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

### GPPrefRegistryValue

```yaml
- name: GPPrefRegistryValue full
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

## 3. Combined end-to-end sample (all resources)

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
metadata:
  Microsoft.DSC:
    securityContext: elevated
resources:
  - name: Security Baseline GPO
    type: ActiveDirectory.GroupPolicy/GPO
    properties:
      name: Contoso Security Baseline
      comment: Enforces the corporate security baseline
      gpoStatus: AllSettingsEnabled
      ensure: Present

  - name: Link policy to workstations OU
    type: ActiveDirectory.GroupPolicy/GPLink
    dependsOn:
      - "[resourceId('ActiveDirectory.GroupPolicy/GPO', 'Security Baseline GPO')]"
    properties:
      gpoName: Contoso Security Baseline
      target: ou=Workstations,ou=Computers,dc=contoso,dc=com
      linkEnabled: Yes
      enforced: No
      order: 1
      ensure: Present

  - name: Policy registry timeout
    type: ActiveDirectory.GroupPolicy/GPRegistryValue
    dependsOn:
      - "[resourceId('ActiveDirectory.GroupPolicy/GPO', 'Security Baseline GPO')]"
    properties:
      gpoName: Contoso Security Baseline
      key: HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop
      valueName: ScreenSaveTimeOut
      type: String
      value: 600
      ensure: Present

  - name: Preference registry screensaver secure
    type: ActiveDirectory.GroupPolicy/GPPrefRegistryValue
    dependsOn:
      - "[resourceId('ActiveDirectory.GroupPolicy/GPO', 'Security Baseline GPO')]"
    properties:
      gpoName: Contoso Security Baseline
      context: User
      key: HKCU\Software\Policies\Microsoft\Windows\Control Panel
      valueName: ScreenSaveIsSecure
      action: Update
      type: String
      value: '1'
      ensure: Present
```

## What-if and apply

```powershell
# Preview changes only
dsc config set -w -f .\all-resources.dsc.yaml

# Apply changes
dsc config set -f .\all-resources.dsc.yaml
```

## 4. Export samples

Every resource supports `export`. Declaring the identifying property (`name` for GPO, `gpoName`/`target` for GPLink, `gpoName` for GPRegistryValue/GPPrefRegistryValue) scopes the export to that single GPO; omitting properties entirely exports every existing instance.

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
resources:

  - name: DSC-Test GPO state
    type: ActiveDirectory.GroupPolicy/GPO
    properties:
      name: DSC-Test

  - name: DSC-Test GPO links
    type: ActiveDirectory.GroupPolicy/GPLink
    properties:
      gpoName: DSC-Test

  - name: DSC-Test GPO Registry Policy Values
    type: ActiveDirectory.GroupPolicy/GPRegistryValue
    properties:
      gpoName: DSC-Test

  - name: DSC-Test GPO Preference Registry Values
    type: ActiveDirectory.GroupPolicy/GPPrefRegistryValue
    properties:
      gpoName: DSC-Test
```

```powershell
dsc config export -f .\export-gpo.dsc.yaml -o yaml > gpo-current-state.dsc.yaml
```

To export every GPO in the domain instead of a single one, omit the `properties` block entirely for each resource (see `export-all-resources.dsc.yaml` in the `examples` folder).

For local security policy exports using `secedit`, see [Export Local Security Policy](Export-Local-Security-Policy).
