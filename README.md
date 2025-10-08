#  WSL + VS Code Setup Guide (Windows 11)

This guide walks you through installing the Windows Subsystem for Linux (WSL) on Windows 11, setting up a Linux distro, integrating it with Visual Studio Code, and resolving common setup issues.

---

##  Prerequisites

- Windows 11 (Build 22000 or later)
- Administrator access
- Internet connection

---

##  Step 1: Enable WSL and Virtual Machine Platform

Open **PowerShell (Admin)** and run:

```powershell
wsl --install
```

If that doesn't work, manually enable the required features:

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

Then restart your computer.

##  Step 2: Install a Linux Distribution

Open the Microsoft Store and search for a Linux distro (e.g., Ubuntu, Debian, Kali Linux). Click Install.

Once installed, open the distro from the Start Menu. It will initialize and prompt you to create a username and password.

##  Step 3: Launch VS Code from WSL

Inside your Linux terminal, run:

```bash
code .
```

This opens Visual Studio Code connected to your WSL environment. You'll see a green indicator in the bottom-left corner: WSL: <Your Distro>.

##  Step 4: Install VS Code Extensions

Install the WSL extension:

```bash
code --install-extension ms-vscode-remote.remote-wsl
```

Or install the full Remote Development pack:

```bash
code --install-extension ms-vscode-remote.vscode-remote-extensionpack
```

This includes:
- Remote - WSL
- Remote - SSH
- Remote - Containers

##  Step 5: Verify Terminal Integration

In VS Code:
1. Press Ctrl + Shift + ~ to open a terminal
2. Click the dropdown arrow next to the + sign
3. You should see your WSL distro listed (e.g., Ubuntu)

If you only see PowerShell or Bash:
- Make sure you launched VS Code from inside WSL (code .)
- Ensure your Linux distro is installed and initialized
- Restart VS Code

##  Troubleshooting

### Error: 0x8007019e
WSL not installed

Fix:
```powershell
wsl --install
```
Or manually enable features (see Step 1).

### VS Code Terminal Doesn't Show WSL
- Launch VS Code from inside WSL using code .
- Install the WSL extension
- Restart VS Code

### sudo wsl inside Linux gives command not found
WSL is a Windows command. Inside Linux, just use:
```bash
sudo <your-command>
```

##  Next Steps

Once WSL is running, you can install development tools like:
- Node.js: `sudo apt install nodejs npm`
- Python: `sudo apt install python3 python3-pip`
- Docker: Install Docker in WSL

##  Resources

- [WSL Official Docs](https://docs.microsoft.com/en-us/windows/wsl/)
- [VS Code Remote Development](https://code.visualstudio.com/docs/remote/remote-overview)

Happy coding! 🚀

---

Let me know if you want this tailored for a specific distro like Ubuntu or if you'd like a version with setup for Node.js, Python, or Docker pre-installed.