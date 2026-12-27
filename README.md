# Windows 11 Installation & Setup Guide

A practical guide for installing Windows 11 on a PC that does not meet the standard requirements and for completing Windows setup without a Microsoft account.

## Why I made this

When refurbishing, selling or repairing PCs, customers may ask for Windows 11 to be installed on their machine.

Sometimes a PC has perfectly capable hardware but is still blocked by Windows 11's hardware requirements. In other situations, when preparing a PC for sale, I need to complete Windows setup without linking my own Microsoft account to the machine, so the new owner can set up their own.

I wrote this guide to record the methods I use when preparing PCs for customers or for my own projects.

## What's in this guide

1. [Bypass the Microsoft account requirement](#1-bypass-the-microsoft-account-requirement)
2. [Bypass the Windows 11 hardware check](#2-bypass-the-windows-11-hardware-check)
3. [Example use case](#example-use-case)
4. [What this project demonstrates](#what-this-project-demonstrates)

You need Windows 11 installation media (a USB drive made with the Media Creation Tool or similar) to start either method.

---

# 1. Bypass the Microsoft account requirement

This lets Windows 11 setup continue with a local account. It is the one I use when preparing a PC for someone else.

### Step 1 — Boot into Windows 11 setup

Start the PC from the Windows 11 installation media.

### Step 2 — Open Command Prompt

At the Windows 11 setup screen, press **Shift + F10**.

This opens Command Prompt.

> On laptops where the function keys are shared, this may need **Fn + Shift + F10**.

### Step 3 — Run the bypass command

Type:

```text
OOBE\BYPASSNRO
```

![Command Prompt with OOBE\BYPASSNRO typed](screenshots/bypass-nro.png)

Then press **Enter**.

> **Note:** Microsoft has been phasing this shortcut out on newer builds (it is removed in Windows 11 26H2). If it does not work, open Command Prompt (**Shift + F10**) and run this instead, then restart:
>
> ```text
> reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE /v BypassNRO /t REG_DWORD /d 1 /f
> ```

### Step 4 — Restart setup

The system reboots and returns to Windows setup.

### Step 5 — Choose a local account

At the sign-in screen choose **I don't have internet**, then **Continue with limited setup**, and create a local account instead of a Microsoft account.

---

# 2. Bypass the Windows 11 hardware check

Use this when setup shows **"This PC can't run Windows 11"**:

![Windows Setup: This PC can't run Windows 11](screenshots/pc-cannot-run-windows.png)

It writes values to the setup registry key that tell Windows setup to skip the TPM, Secure Boot, RAM and CPU checks.

### Step 1 — Open Command Prompt

When the Windows 11 setup says **"Choose operating system type"** (or on the warning screen), press **Shift + F10**.

### Step 2 — Open Registry Editor

Type:

```text
regedit
```

Then press **Enter**.

### Step 3 — Create the LabConfig key

Go to:

```text
HKEY_LOCAL_MACHINE\SYSTEM\Setup
```

Right-click **Setup**, choose **New → Key**, and call it:

```text
LabConfig
```

Then press **Enter**.

### Step 4 — Create the DWORD values

In the `LabConfig` key, right-click in the blank area and choose **New → DWORD (32-bit) Value**. Create **four** of them and rename them to exactly:

| Value name | What it bypasses |
|---|---|
| `BypassTPMCheck` | TPM 2.0 requirement |
| `BypassCPUCheck` | Supported CPU list |
| `BypassRAMCheck` | 4 GB RAM requirement |
| `BypassSecureBootCheck` | Secure Boot requirement |

> The names must match exactly. `BypassCPU` on its own is ignored by Windows — it must be `BypassCPUCheck`.

### Step 5 — Set each value to 1

Double-click each value, set **Value data** to `1` and select **OK**. Repeat for all four values.

![LabConfig values set to 1](screenshots/labconfig-values.png)

The finished key should look like this:

![Registry Editor showing the LabConfig key and its four values](screenshots/windows-11-setup.png)

### Step 6 — Continue with setup

Close Registry Editor, go back to the setup window and continue (choose **Back**, then step forward again) so the checks run with the new values in place.

---

# Example use case

**Customer → PC repair/refurbishment → Windows 11 requested → hardware/setup restriction → troubleshoot installation → prepare PC for handover**

For a PC being sold, the aim is to leave the machine ready for the customer to complete their own setup, rather than connecting it to my Microsoft account.

For older hardware, I also check the machine's specifications and compatibility before deciding whether an unsupported Windows 11 installation is appropriate.

---

## What this project demonstrates

This project documents practical Windows installation and troubleshooting techniques, including:

* Windows 11 deployment
* Windows installation media
* Command Prompt
* Registry Editor
* Windows setup and OOBE
* Registry configuration
* Hardware compatibility troubleshooting
* Local account configuration
* PC refurbishment
* Preparing PCs for customers
* Troubleshooting installation restrictions

## Licence

MIT — see [LICENSE](LICENSE).
