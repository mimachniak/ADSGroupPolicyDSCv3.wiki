# ADSGroupPolicyDSCv3 Wiki

PowerShell DSC v3 resources for Active Directory Group Policy management.

## Resources

- [Resource Index](Resource-Index)
- [Resource: ActiveDirectory.GroupPolicy/GPO](Resource-GPO)
- [Resource: ActiveDirectory.GroupPolicy/GPLink](Resource-GPLink)
- [Resource: ActiveDirectory.GroupPolicy/GPRegistryValue](Resource-GPRegistryValue)
- [Resource: ActiveDirectory.GroupPolicy/GPPrefRegistryValue](Resource-GPPrefRegistryValue)

## Examples

- [Examples: All Resources](Examples-All-Resources)

This examples page includes:

- required-only sample for every resource
- full sample for every resource with required and optional properties
- one combined end-to-end sample using all resources
- `export` samples, scoped to a single GPO or unscoped for every GPO

The repository's `examples` folder also has ready-to-run `export-*.dsc.yaml` files (e.g. `export-all-resources.dsc.yaml`, `export-gpo-registry-values.dsc.yaml`).

## Guides

- [Export Local Security Policy](Export-Local-Security-Policy) - export security settings to an INF template using `secedit`.

## Prerequisites

These resources require:

- Windows with Active Directory access to a domain
- PowerShell 5.1 or PowerShell 7
- DSC v3 CLI (`dsc`)
- GroupPolicy PowerShell module (GPMC/RSAT components)

### Install DSC v3

If `dsc` is not already installed:

```powershell
winget install Microsoft.DesiredStateConfiguration
```

Verify:

```powershell
dsc --version
```

### Install Group Policy prerequisites

Windows 11 client:

```powershell
Add-WindowsCapability -Online -Name "Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0"
```

Windows Server:

```powershell
Install-WindowsFeature -Name GPMC -IncludeManagementTools
```

Verify GroupPolicy module:

```powershell
Get-Module -ListAvailable GroupPolicy
```

## Add Resources To DSC Root Folder

DSC discovers resources from folders in `PATH`. The simplest approach is to copy all resource files to one root folder and add that folder to `PATH`.

### 1. Create a root folder

```powershell
$dscRoot = 'C:\DSC\Resources\ADSGroupPolicyDSCv3'
New-Item -ItemType Directory -Path $dscRoot -Force | Out-Null
```

### 2. Copy resource files from this repo

Run in the repository root (`ADSGroupPolicyDSCv3`):

```powershell
$dscRoot = 'C:\DSC\Resources\ADSGroupPolicyDSCv3'

Copy-Item .\resources\GPO\ActiveDirectory.GroupPolicy.GPO.dsc.resource.json $dscRoot -Force
Copy-Item .\resources\GPO\ActiveDirectory.GroupPolicy.GPO.ps1 $dscRoot -Force

Copy-Item .\resources\GPLink\ActiveDirectory.GroupPolicy.GPLink.dsc.resource.json $dscRoot -Force
Copy-Item .\resources\GPLink\ActiveDirectory.GroupPolicy.GPLink.ps1 $dscRoot -Force

Copy-Item .\resources\GPRegistryValue\ActiveDirectory.GroupPolicy.GPRegistryValue.dsc.resource.json $dscRoot -Force
Copy-Item .\resources\GPRegistryValue\ActiveDirectory.GroupPolicy.GPRegistryValue.ps1 $dscRoot -Force

Copy-Item .\resources\GPPrefRegistryValue\ActiveDirectory.GroupPolicy.GPPrefRegistryValue.dsc.resource.json $dscRoot -Force
Copy-Item .\resources\GPPrefRegistryValue\ActiveDirectory.GroupPolicy.GPPrefRegistryValue.ps1 $dscRoot -Force
```

### 3. Add root folder to user PATH

```powershell
$dscRoot = 'C:\DSC\Resources\ADSGroupPolicyDSCv3'
[Environment]::SetEnvironmentVariable('PATH', "$env:PATH;$dscRoot", 'User')
```

Open a new terminal session after updating `PATH`.

### 4. Verify discovery

```powershell
dsc resource list | Select-String 'ActiveDirectory.GroupPolicy/'
```

Expected resource types include:

- `ActiveDirectory.GroupPolicy/GPO`
- `ActiveDirectory.GroupPolicy/GPLink`
- `ActiveDirectory.GroupPolicy/GPRegistryValue`
- `ActiveDirectory.GroupPolicy/GPPrefRegistryValue`

## CLI usage

```powershell
# Preview only (what-if)
dsc config set -w -f .\all-resources.dsc.yaml

# Apply
dsc config set -f .\all-resources.dsc.yaml

# Inspect current state
dsc config get -f .\all-resources.dsc.yaml

# Export existing state into a reusable configuration document
dsc config export -f .\export-all-resources.dsc.yaml -o yaml > gpo-current-state.dsc.yaml
```
