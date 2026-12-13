# INC-001 — VMware vmrun Executable Not Found

## Incident Information

| Field | Details |
|---|---|
| Date | December 13, 2026 |
| Phase | 1.1 — Environment Setup |
| Category | Software Configuration |
| Severity | High |
| Status | Executable located; resolution pending validation |

## Error Message

> Error while saving settings: GNS3VM: Error while executing VMware command: Could not find VMware vmrun, please make sure it is installed.

## Description

During the initial configuration of the GNS3 VM, GNS3 was unable to locate the VMware command-line utility required to manage virtual machines.

## Impact

GNS3 could not manage the GNS3 VM through VMware Workstation.

## Troubleshooting Process

### 1. Verify the default executable location

```powershell
Test-Path "C:\Program Files (x86)\VMware\VMware Workstation\vmrun.exe"
```

Result: False

### 2. Verify the alternative executable location

```powershell
Test-Path "C:\Program Files\VMware\VMware Workstation\vmrun.exe"
```

Result: True

## Suspected Root Cause

GNS3 was unable to locate the VMware executable at its actual installation location.

The executable was installed under Program Files rather than Program Files (x86).

## Corrective Action

The correct executable path was identified:

```text
C:\Program Files\VMware\VMware Workstation\vmrun.exe
```

The recommended corrective action was to configure GNS3 to use this executable.

## Verification

The existence of vmrun.exe was successfully confirmed. Manual execution and successful GNS3 integration were not explicitly recorded.

## Lessons Learned

- Verify executable locations before reinstalling software.
- Understand the difference between software installation and application integration.
- Use PowerShell to validate filesystem paths.
- Investigate configuration issues systematically before replacing software.