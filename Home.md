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

## CLI usage

```powershell
# Preview only (what-if)
dsc config set -w -f .\all-resources.dsc.yaml

# Apply
dsc config set -f .\all-resources.dsc.yaml

# Inspect current state
dsc config get -f .\all-resources.dsc.yaml
```
