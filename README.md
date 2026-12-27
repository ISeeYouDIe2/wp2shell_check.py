```markdown
# wp2shell_check.py

## 🛠️ INSTALLATION MANUAL (READ THIS FIRST)

### Step 1 — Check your environment

Open a terminal and verify Python and Git are installed:

```bash
python3 --version
git --version
```

You need **Python 3.8 or higher**. If Python is missing:
- Ubuntu/Debian: `sudo apt install python3 git`
- macOS: `brew install python3 git`
- Windows: install from python.org and git-scm.com

### Step 2 — Clone the repository

**Recommended (full lab + detector):**
```bash
git clone https://github.com/dinosn/wp2shell-lab.git
cd wp2shell-lab
```

**Lightweight detector only (no lab):**
```bash
git clone https://github.com/yyy123123907/wp2shell.git
cd wp2shell
```

### Step 3 — Verify the script is present

```bash
ls wp2shell_check.py
```

### Step 4 — No dependencies to install

This tool uses **only the Python standard library**. Do **NOT** run `pip install`. There is no requirements file, no virtualenv needed, no external packages.

### Step 5 — First run (local lab)

```bash
python3 wp2shell_check.py http://127.0.0.1:8093
```

If you see `vulnerable`, `not vulnerable`, or `unknown`, the tool is working.

### Step 6 — Remote targets require authorization flag

```bash
python3 wp2shell_check.py https://your-authorized-target.com --authorized
```

Without `--authorized`, the script refuses to run against non-loopback targets.

### Optional — Docker lab setup

If you cloned `wp2shell-lab`, you can spin up a vulnerable WordPress instance:

```bash
make up
# → http://localhost:8093
```

Requirements: Docker, Docker Compose, make, curl. Lab credentials: `admin / wp2shell-lab-admin`.

---

> ⚠️ **Legal notice**: This tool is intended exclusively for **security research, vulnerability analysis, and testing in authorized environments**. Running it against systems without explicit authorization is illegal and unethical.

---

## Table of Contents

- [Installation Manual](#️-installation-manual-read-this-first)
- [About](#-about)
- [Vulnerabilities](#-vulnerabilities)
- [Requirements](#-requirements)
- [Usage](#-usage)
- [Local Lab](#-local-lab)
- [Parameter Reference](#-parameter-reference)
- [Interpreting Results](#-interpreting-results)
- [Important Notes](#-important-notes)
- [Credits](#-credits)

---

## 🔍 About

`wp2shell_check.py` is a Python tool that detects and proves the **wp2shell** vulnerability chain in the WordPress core, allowing an unauthenticated attacker to achieve **remote code execution (RCE)** on default WordPress installations.

The tool operates in three modes:

1. **Detection** (default) — confirms unauthenticated SQL injection without reading or altering data
2. **Proof** (`--proof`) — reads `@@version` and `current_user()` as read-only evidence
3. **Exploitation** (`-c`) — executes commands via RCE (local lab only)

---

## 🐛 Vulnerabilities

| CVE | Component | Type | Impact |
|-----|-----------|------|--------|
| CVE-2026-63030 | REST `/batch/v1` | Route confusion | Unauthenticated access to internal parameters |
| CVE-2026-60137 | `WP_Query::author__not_in` | SQL injection | Database read and row forgery |

**Affected versions:**
- WordPress 6.9.0–6.9.4 and 7.0.0–7.0.1 → full RCE chain
- WordPress 6.8.0–6.8.5 → SQLi only

**Patched versions:** 6.8.6, 6.9.5, 7.0.2

---

## ⚙️ Requirements

- **Python 3.8+**
- **Standard library only** — no `pip install` required
- For the local lab: Docker, Docker Compose, make, curl

---

## 🚀 Usage

### 1. Non-destructive detection (default)

```bash
# Local target (lab)
python3 wp2shell_check.py http://127.0.0.1:8093

# Remote target — authorization declaration required
python3 wp2shell_check.py https://your-authorized-target.com --authorized
```

The default mode confirms unauthenticated SQL injection using multiple fallback axes (boolean oracle → time oracle; JSON delivery → multipart; users slot → posts-item slot). **It does not read data and does not alter anything.**

### 2. Proof with read-only evidence

```bash
python3 wp2shell_check.py http://127.0.0.1:8093 --proof
```

Reads `@@version` and `current_user()` as evidence without modifying the database.

### 3. Batch scanning

```bash
# Create targets.txt (one URL per line, # for comments)
python3 wp2shell_check.py -f targets.txt --authorized -t 20 --json > results.json
```

`-t 20` = 20 concurrent threads; `--json` = JSON output.

### 4. RCE exploitation (local lab only)

```bash
# Create admin + deploy webshell + execute command
python3 wp2shell_check.py http://127.0.0.1:8093 -c "id"

# Reuse cached shell (single request)
python3 wp2shell_check.py http://127.0.0.1:8093 -c "whoami"

# Remove webshell and state
python3 wp2shell_check.py http://127.0.0.1:8093 --cleanup
```

The created admin and webshell are cached per target (`~/.wp2shell/state.json`), so repeated `-c` runs skip the entire chain.

### 5. Using a proxy (Burp, ZAP, etc.)

```bash
python3 wp2shell_check.py http://127.0.0.1:8093 --proxy http://127.0.0.1:8080
```

---

## 🧪 Local Lab

The `wp2shell-lab` repository includes a full Docker environment for safe testing:

```bash
# Start vulnerable WordPress 6.9.4 + MySQL 8.0
make up
# → http://localhost:8093

# Non-destructive detection
make check

# Detection + read-only proof
make proof

# Full exploitation (RCE)
make exploit

# Verify patch (restarts with WordPress 7.0.2)
make patched
```

Default lab credentials: `admin / wp2shell-lab-admin`

---

## 📖 Parameter Reference

### `dinosn/wp2shell-lab` version (full detector + PoC)

| Parameter | Description |
|-----------|-------------|
| `-u, --url` | Single target URL |
| `-f, --file` | File with URLs (one per line, supports `#`) |
| `--authorized` | **Required** for remote targets (non-loopback) |
| `--proof` | Reads `@@version` and `current_user()` as evidence |
| `--json` | JSON output |
| `-t, --threads` | Concurrent threads (default: 10) |
| `--proxy` | HTTP proxy (e.g. `http://127.0.0.1:8080` for Burp) |
| `--method` | Force oracle: `boolean` or `time` |
| `--delivery` | Force delivery: `json` or `multipart` |
| `--slot` | Force slot: `users` or `posts-item` |
| `-c, --command` | Execute command via RCE (local lab) |
| `--cleanup` | Remove webshell and clear cache |
| `--fresh` | Start over with a new admin and new plugin |

### `yyy123123907/wp2shell` version (lightweight detector)

| Parameter | Description |
|-----------|-------------|
| `-u, --url` | Single target URL |
| `-f, --file` | File with URLs |
| `--confirm-sqli` | Confirm SQLi with multiple methods |
| `-t, --threads` | Concurrent threads (default: 10) |
| `--timeout` | Per-request timeout (default: 20s) |
| `--proxy` | HTTP/HTTPS proxy |
| `-o, --output` | Output file for vulnerable targets (default: `vulnerable.txt`) |
| `-v, --verbose` | Verbose mode |
| `-q, --quiet` | Only output vulnerable targets |

---

## 📊 Interpreting Results

| Status | Meaning |
|--------|---------|
| `vulnerable` | Target has the wp2shell vulnerability chain |
| `not vulnerable` | Patched or not affected |
| `unknown` / error | Version undetermined or blocked by WAF |

**Exit codes** (lightweight detector):

| Code | Meaning |
|------|---------|
| `2` | Vulnerable target found |
| `1` | At least one target with undetermined version |
| `0` | All patched |

---

## ⚠️ Important Notes

1. **Authorized testing only.** Remote targets require `--authorized`.
2. **WAF can cause false negatives.** A `404` on the batch route may indicate WAF/CDN blocking, not a real patch.
3. **No `pip install` required.** The script depends only on the Python standard library.
4. **The local lab does not require `--authorized`** (loopback is exempt).
5. **Only run against systems you own or have written permission to test.**

---

## 🙏 Credits

- **Discovery**: Adam Kues (Assetnote / Searchlight Cyber)
- **SQLi**: TF1T, dtro, haongo
- **Default RCE chain**: Mustafa Can İPEKÇİ (nukedx)
- **Lab and detector**: dinosn/wp2shell-lab

---

## 📄 License

This project is distributed for educational and security research purposes. See the `LICENSE` file in the repository for details.
```
