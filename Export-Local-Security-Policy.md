# Export Local Security Policy

Use the built-in Windows `secedit` tool to export the local computer's security policy to an INF security template. This operation does not require DSC or the GroupPolicy PowerShell module.

## Prerequisites

- Run on the Windows computer whose security policy you want to export.
- Open PowerShell as administrator.
- Ensure the output directory exists and is writable.

## Export local security policy

```powershell
secedit /export /cfg C:\SecurityPolicy.inf
if ($LASTEXITCODE -ne 0) {
    throw "Security policy export failed with exit code $LASTEXITCODE."
}
```

The output file, `C:\SecurityPolicy.inf`, contains security settings such as account policies, basic audit policies, and user rights assignments. Without `/db`, `secedit` uses the system security database.

## Export merged domain and local security settings

Add `/mergedpolicy` to include merged domain and local security settings. Use a separate filename to retain both exports:

```powershell
secedit /export /mergedpolicy /cfg C:\SecurityPolicy-Merged.inf
if ($LASTEXITCODE -ne 0) {
    throw "Merged security policy export failed with exit code $LASTEXITCODE."
}
```

## Limitations

- These commands export security policy; they do not apply or change it.
- The INF file is not a DSC configuration or a complete GPO backup.
- The Group Policy DSC resources in this repository do not import security template INF files.
- Advanced audit policy requires a separate export using `auditpol /backup`; it is not covered by this security template.
- Choose a different output filename when you need to preserve a previous export.

For domain GPO exports using DSC, see [Examples: All Resources](Examples-All-Resources#4-export-samples).
