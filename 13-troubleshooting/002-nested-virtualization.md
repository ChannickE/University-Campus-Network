# INC-002 — VMware Nested Virtualization Failure

## Incident Information

| Field | Details |
|---|---|
| Date | December 13, 2026 |
| Phase | 1.1 — Environment Setup |
| Category | Virtualization |
| Severity | High |
| Status | Host remediation verified; VMware validation pending |

## Error Message

> Virtualized AMD-V/RVI is not supported on this platform.
>
> Continue without virtualized AMD-V/RVI?

## Description

VMware Workstation was unable to expose hardware-assisted virtualization capabilities to the GNS3 VM.

## Impact

The intended GNS3 environment could not start with nested virtualization enabled, preventing the planned use of KVM hardware acceleration.

## Host Environment

| Component | Specification |
|---|---|
| Operating system | Windows 11 |
| Processor | AMD Ryzen 5 6600H |
| Reported RAM | 7.4 GB |
| Available storage | 120 GB |
| Hypervisor | VMware Workstation Pro |

## Troubleshooting Process

### 1. Inspect Windows virtualization features

```powershell
Get-WindowsOptionalFeature -Online |
Where-Object {$_.FeatureName -match "Hyper-V|VirtualMachinePlatform|HypervisorPlatform|Subsystem-Linux"} |
Format-Table FeatureName, State
```

Results:

| Feature | State |
|---|---|
| VirtualMachinePlatform | Enabled |
| Microsoft-Windows-Subsystem-Linux | Disabled |
| HypervisorPlatform | Disabled |

### 2. Disable hypervisor startup

```powershell
bcdedit /set hypervisorlaunchtype off
```

After restarting, the Windows hypervisor remained active.

### 3. Verify boot configuration

```powershell
bcdedit /enum "{current}"
```

Result: hypervisorlaunchtype Off

### 4. Investigate virtualization-based security

```powershell
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard |
Format-List VirtualizationBasedSecurityStatus, SecurityServicesConfigured, SecurityServicesRunning
```

Findings:

- VirtualizationBasedSecurityStatus: 2
- SecurityServicesRunning: 0
- Memory Integrity: Disabled

### 5. Inspect the VBS registry configuration

```powershell
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard"
```

Result: EnableVirtualizationBasedSecurity was set to 1.

## Root Cause Analysis

Windows Virtualization-Based Security remained active despite the hypervisor boot configuration being disabled.

The active Windows hypervisor was identified as the likely cause of the VMware nested virtualization conflict.

## Corrective Action

The following commands were executed using administrative PowerShell:

```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard" -Name EnableVirtualizationBasedSecurity -Value 0

bcdedit /set hypervisorlaunchtype off

Restart-Computer
```

## Verification

### Verify hypervisor status

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object HypervisorPresent
```

Result: False

### Verify VBS status

```powershell
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard |
Select-Object VirtualizationBasedSecurityStatus
```

Result: 0

## Before and After

| Diagnostic | Before | After |
|---|---|---|
| Windows hypervisor | Active | Inactive |
| VBS status | Running (2) | Disabled (0) |
| VMware nested virtualization | Failed | Pending validation |
| KVM acceleration | Unverified | Pending validation |

## Security Considerations

Disabling VBS reduces Windows security protections. Disabling the Windows hypervisor may also affect Docker Desktop and WSL2.

This configuration change is a lab-specific workaround and is not recommended as a general production security practice.

## Rollback Procedure

```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\DeviceGuard" -Name EnableVirtualizationBasedSecurity -Value 1

bcdedit /set hypervisorlaunchtype auto

Restart-Computer
```

## Lessons Learned

- Understand the difference between hardware virtualization and nested virtualization.
- Identify conflicts between host hypervisors.
- Investigate Windows virtualization-based security.
- Use PowerShell and CIM for system diagnostics.
- Verify corrective actions using measurable results.
- Consider security implications and maintain a rollback procedure.

## Final Status

## Final Verification — December 13, 2026

Following the remediation of the Windows hypervisor conflict, the GNS3 virtual machine successfully started in VMware Workstation.

| Verification | Result |
|---|---|
| Windows hypervisor | Inactive |
| Virtualization-Based Security | Disabled |
| VMware nested virtualization | Operational |
| GNS3 VM startup | Successful |
| KVM hardware acceleration | Available (True) |
| GNS3 server version | 2.2.63 |
| QEMU version | 10.2.1 |

## Final Status

**Resolved**

The nested virtualization conflict was successfully remediated. The GNS3 VM now starts with KVM hardware acceleration available.

GNS3 Desktop integration will be validated separately.

## Evidence

![GNS3 VM verification](../screenshots/phase-01/02-gns3-vm-running.png)