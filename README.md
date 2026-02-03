# spip - Secure Pip Wrapper

A security-focused wrapper for `pip` that performs comprehensive security checks before installing Python packages. Protects against typosquatting, vulnerable packages, suspicious new releases, and other supply chain attacks.

## Features

- **Package Metadata Analysis** - Download stats, age verification, author information
- **Typosquatting Detection** - Identifies packages with names similar to popular libraries
- **Vulnerability Scanning** - Checks for known CVEs using pip-audit
- **Dependency Tree Analysis** - Full dependency resolution with hash verification (`--check`)
- **Fast Mode** - Quick metadata-only checks (`checkfast`)
- **Risk Scoring** - 0-100 risk assessment with LOW/MEDIUM/HIGH severity
- **Audit Mode** - Security audit of installed packages

## Installation


### Setup

```bash
# Clone the repository
git clone <repo-url>
cd spip

# Create and activate virtual environment
source ./myvenv

# Install optional dependencies for vulnerability scanning
pip install pip-audit

# Add spip to PATH or create alias
alias spip='./spip'
```

## Usage

### Commands

#### Install with Security Checks

```bash
spip install requests
spip install chromadb --min-downloads 5000
spip install django --yes  # Auto-confirm if risk ≤ 50
```

#### Deep Security Check (with dependency tree + hashes)

```bash
spip check numpy --progress
```

#### Fast Metadata Check (no dependency analysis)

```bash
spip checkfast chromadb
```

#### Audit Installed Packages

```bash
spip audit
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--skip-checks` | Skip all security checks (not recommended) | - |
| `--min-downloads N` | Minimum download threshold | 1000 |
| `--min-age-days N` | Minimum package age in days | 30 |
| `--yes, -y` | Auto-confirm installation prompts | - |
| `--progress` | Show progress during dependency tree building | - |
| `--debug` | Show debug logs | - |

## Security Checks Performed

### Standard Checks (all modes)

1. **Package Existence** - Verify package exists on PyPI
2. **Download Statistics** - Check monthly download counts
3. **Age Verification** - Ensure package meets minimum age threshold
4. **Release Date Analysis** - Check first release and current version dates
5. **Typosquatting Detection** - Compare against 30+ popular package names
6. **Vulnerability Scanning** - Check known CVEs (requires pip-audit)
7. **Author Information** - Verify package has author metadata

### Enhanced Checks (`check` mode only)
8. **Dependency Tree** - Full recursive dependency resolution
9. **Hash Verification** - SHA256 digest validation for all distribution files
10. **Missing Hash Detection** - Flag files without cryptographic hashes

## Risk Scoring

| Score | Level | Action |
|-------|-------|--------|
| 0-20 | 🟢 LOW | Package appears safe to install |
| 21-50 | 🟡 MEDIUM | Review warnings before proceeding |
| 51-100 | 🔴 HIGH | Significant security concerns |

### Risk Factors

- Low download count: +25 points
- Package too new: +30 points
- Similar to popular package: +20 points
- Known vulnerabilities: +40 points
- Missing author info: +10 points
- Missing file hashes: +10 points

## Examples

### Example: Safe Package

```bash
$ spip checkfast requests
╔═══════════════════════════════════════════════════╗
║       spip - Pip Installer with security features ║
╚═══════════════════════════════════════════════════╝
[1/5] Fetching package info from PyPI...
[2/5] Checking download statistics...
[3/5] Checking for similar package names...
[4/5] Scanning for known vulnerabilities...
[5/5] Calculating risk assessment...

Package: requests
Version: 2.31.0
Downloads (last month): 250,000,000
Package age: 4,380 days
Risk Score: 0/100 (LOW)

✓ Package appears safe to install
```

### Example: Risky Package

```bash
$ spip checkfast newpackage123
[...]
Risk Score: 75/100 (HIGH)

⚠ Warnings:
  • Low download count: 50 (threshold: 1,000)
  • Package is only 5 days old (threshold: 30)
  • No author information available

✗ Package has significant security concerns
```

## Files

- `spip` - Main bash wrapper script
- `spip_checker.py` - Python security analysis module
- `myvenv.sh` - Virtual environment setup helper for Git Bash on Windows

## Performance

| Mode | Typical Duration | Use Case |
|------|------------------|----------|
| `checkfast` | 2-5 seconds | Quick validation before install |
| `check` | 30-120 seconds | Thorough analysis with full dependency tree |
| `install` | 5-15 seconds | Standard checks during installation |

## Compatibility

- **Windows**: Git Bash (no external commands like `sed` or `dirname` required)
- **Linux/macOS**: Standard bash
- **Python**: 3.7+ (tested on 3.8-3.12)

## License

MIT

## Contributing

Contributions welcome! Please ensure:
- Bash scripts remain Git Bash on Windows compatible
- No external command dependencies (sed, awk, dirname, etc.)
- Python code follows PEP 8
- New features include appropriate risk scoring

## Troubleshooting

### "pip-audit not installed"

```bash
pip install pip-audit
```

### "git: command not found" or "sed: command not found" on Windows

**⚠️ CRITICAL**: Your Git Bash environment is missing core utilities PATH. This must be fixed before using spip.

**Quick Fix - Add to your `~/.bashrc`:**

```bash
# Add Git utilities to PATH (add this line to ~/.bashrc)
export PATH="/c/Program Files/Git/cmd:/c/Program Files/Git/usr/bin:/usr/bin:$PATH"
```

**Apply immediately in current session:**
```bash
source ~/.bashrc
```

**Detailed steps:**

1. **Check Git installation**: Ensure Git for Windows is installed from [git-scm.com](https://git-scm.com/)
2. **Edit .bashrc**: Add the PATH export line above to `~/.bashrc` (create if doesn't exist)
3. **Restart Git Bash**: Close and reopen Git Bash to reload PATH
4. **Verify PATH**: Run `echo $PATH` and ensure it includes:
   - `/c/Program Files/Git/cmd`
   - `/c/Program Files/Git/usr/bin`
   - `/usr/bin`

**Note**: If you see "command not found" errors but commands still work (like `rm -rf .venv` succeeds), these errors are likely from your bash initialization scripts trying to use missing commands. The PATH fix above will resolve this.

### Virtual environment corruption (.venv issues)

If you see errors like "corrupted" or activation failures:

```bash
# Remove corrupted environment
rm -rf .venv

# Recreate with explicit Python path
PYTHON_BIN=python source ./myvenv

# Or specify custom directory
source ./myvenv my_custom_env
```

### "Command not found" errors on Windows (general)

Ensure you're using Git Bash, not CMD or PowerShell. The scripts are designed for bash compatibility without external command dependencies.

### Slow dependency tree building

Use `checkfast` for quick checks, or enable `--progress` to monitor progress:
```bash
spip check package-name --progress
```
