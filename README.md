# Helguard Clients

Official desktop client applications for **Helguard**.

Helguard is a programmable private network platform that allows organizations to securely connect nodes, build private subnets, and manage secure access across distributed infrastructure.

This repository contains **pre-built desktop clients** used to connect to Helguard networks.

---

## Available Clients

Helguard currently provides desktop applications for the following platforms:

| Platform | Architecture | Download |
|----------|--------------|----------|
| macOS | Apple Silicon + Intel (Universal) | `helguard_<version>_macos_universal.dmg` |
| Windows | x64 | `helguard_<version>_windows_amd64.exe` |
| Windows | ARM64 | `helguard_<version>_windows_arm64.exe` |

Download the latest release from the **Releases** section:

https://github.com/helguard/helguard-clients/releases

---

## macOS Installation

1. Download the **`.dmg`** file from the latest release.
2. Open the disk image.
3. Drag **Helguard.app** into the **Applications** folder.
4. Launch Helguard from Applications.

During first launch, macOS will request permission to install a **system extension** required for VPN functionality.

---

## Windows Installation

1. Download the `.exe` installer from the latest release.
2. Run the installer.
3. Follow the setup wizard.

After installation, launch Helguard from the Start Menu.

---

## Connecting to a Network

To connect using the Helguard client:

1. Obtain your **account credentials** or **device configuration** from your organization.
2. Sign in to the Helguard client.
3. Select the subnet or network you want to connect to.
4. Enable the connection.

Once connected, your device will receive a **private IP address** within the Helguard network.

---

## Security Notice

Helguard is currently in an **early release / MVP stage**.

While the software is functional, we **do not recommend deploying Helguard in critical production environments yet**.

The project is under active development and additional security, monitoring, and high-availability features are planned for future releases.

---

## Checksums

Each release includes SHA-256 checksums to verify download integrity.

Example verification:

```bash
shasum -a 256 helguard_0.1.0_macos_universal.dmg