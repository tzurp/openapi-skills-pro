# Install and Activate OpenAPI Skills Pro

Thank you for purchasing **OpenAPI Skills Pro** and supporting the project.

> ## 📦 Download the Latest Release
>
> **[⬇️ Download OpenAPI Skills Pro](https://github.com/tzurp/openapi-skills-pro/releases/latest)**

## How to Install

1. Download the package for your operating system.
2. Extract the package.
3. Open the extracted folder.
4. Follow the instructions in **`INSTALL.txt`** to complete the installation.

---

## How to Extract

### Linux (x64)

Extract the package and enter the extracted directory:

```bash
tar -xzf openapi-skills-pro-linux-x64.tar.gz
cd openapi-skills-pro-linux-release
```

Then open:

```text
INSTALL.txt
```

and follow the installation instructions.

---

### macOS (Apple Silicon arm64)

Extract the package and enter the extracted directory:

```bash
tar -xzf openapi-skills-pro-macos-arm64.tar.gz
cd openapi-skills-pro-macos-release
```

Then open:

```text
INSTALL.txt
```

and follow the installation instructions.

---

### Windows (x64)

#### Option 1: File Explorer

1. Right-click `openapi-skills-pro-win-x64.zip`.
2. Select **Extract All...**
3. Open the extracted `openapi-skills-pro-windows-release` folder.

#### Option 2: PowerShell

```powershell
Expand-Archive -LiteralPath .\openapi-skills-pro-win-x64.zip -DestinationPath .
Set-Location .\openapi-skills-pro-windows-release
```

Then open:

```text
INSTALL.txt
```

and follow the installation instructions.

---

## License Activation

Your transaction ID serves as your license key.

The installer prompts for your license key during installation.

If you prefer to activate later, you can activate the installed CLI manually.

### Activate with a License Key

```bash
openapi-skills activate --key YOUR_LICENSE_KEY
```

### Activate from a File

```bash
openapi-skills activate --license-file ./license-key.txt
```

### Activate Using an Environment Variable

**Windows PowerShell:**

```powershell
$env:OPENAPISKILLSPRO__TRANSACTION_ID = "your-transactionId-key"
openapi-skills activate
```

**Linux / macOS:**

```bash
export OPENAPISKILLSPRO__TRANSACTION_ID="your-transactionId-key"
openapi-skills activate
```

These activation options apply to the installed CLI, not to the platform installer.

## Need Help?

If you encounter any issues during installation, please visit the GitHub releases page above to download the latest version or contact support at [support@bedekbyte.com](mailto:support@bedekbyte.com).

---

Thank you again for supporting **OpenAPI Skills Pro**.

We hope it helps you build, automate, and manage OpenAPI-powered workflows more efficiently.
