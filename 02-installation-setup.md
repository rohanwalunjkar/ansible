# 02 — Installation, Setup & Configuration

## Requirements

| Node | Requirement |
|------|-------------|
| **Control Node** | Linux/macOS (not Windows natively — use WSL), **Python 3.9+**, Ansible |
| **Managed Node (Linux)** | **SSH** access + **Python** installed |
| **Managed Node (Windows)** | **WinRM** or SSH + PowerShell |

> The control node **cannot** be a Windows host directly. Use **WSL** or a Linux VM.

---

## Installation Methods

### 1. Using `pip` (recommended, latest version)
```bash
python3 -m pip install --user ansible
ansible --version
```

### 2. Ubuntu / Debian
```bash
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
```

### 3. RHEL / CentOS / Fedora
```bash
sudo dnf install ansible          # Fedora
sudo yum install ansible-core     # RHEL 8/9
```

### 4. macOS
```bash
brew install ansible
```

### Verify
```bash
ansible --version
ansible localhost -m ping
```

---

## Ansible Directory Layout (typical)

```
project/
├── ansible.cfg          # configuration
├── inventory/
│   ├── hosts            # inventory file
│   └── group_vars/
│       └── all.yml
├── playbooks/
│   └── site.yml
├── roles/
│   └── webserver/
└── files/ templates/ vars/
```

---

## Configuration File — `ansible.cfg`

Ansible looks for config in this **order** (first found wins):

```mermaid
flowchart TD
    A[ANSIBLE_CONFIG env var] --> B[./ansible.cfg current dir]
    B --> C[~/.ansible.cfg home dir]
    C --> D[/etc/ansible/ansible.cfg global]
```

### Example `ansible.cfg`
```ini
[defaults]
inventory = ./inventory/hosts
remote_user = ubuntu
host_key_checking = False        # skip SSH fingerprint prompt
retry_files_enabled = False
forks = 10                       # parallelism (default 5)
roles_path = ./roles
gathering = smart

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

| Setting | Meaning |
|---------|---------|
| `inventory` | Default inventory path |
| `remote_user` | Default SSH user |
| `host_key_checking` | Disable to avoid SSH prompt (lab only; keep True in prod) |
| `forks` | Number of hosts configured in parallel |
| `become` | Enable privilege escalation (sudo) |

---

## SSH Key Setup (passwordless auth)

```bash
# 1. Generate a key pair on the control node
ssh-keygen -t ed25519

# 2. Copy public key to each managed node
ssh-copy-id ubuntu@192.168.1.10

# 3. Test
ssh ubuntu@192.168.1.10
```

```mermaid
flowchart LR
    CN[Control Node<br/>private key] -- SSH public key auth --> MN[Managed Node<br/>authorized_keys]
```

---

## Privilege Escalation (`become`)

Run tasks as another user (usually **root**) via sudo.

```yaml
- name: Install nginx as root
  hosts: web
  become: true              # like sudo
  become_user: root
  tasks:
    - apt:
        name: nginx
        state: present
```

CLI flags:
```bash
ansible-playbook site.yml --become --ask-become-pass   # -b -K
```

| Directive | Purpose |
|-----------|---------|
| `become: true` | Activate privilege escalation |
| `become_user` | Target user (default root) |
| `become_method` | sudo, su, pbrun, doas, etc. |
| `--ask-become-pass` / `-K` | Prompt for sudo password |

---

## Common CLI Tools

| Command | Purpose |
|---------|---------|
| `ansible` | Run **ad-hoc** commands |
| `ansible-playbook` | Run **playbooks** |
| `ansible-inventory` | Inspect/validate inventory |
| `ansible-galaxy` | Manage roles & collections |
| `ansible-vault` | Encrypt/decrypt secrets |
| `ansible-doc` | Module documentation (`ansible-doc apt`) |
| `ansible-config` | View/dump configuration |
| `ansible-pull` | Pull-mode execution (node pulls from git) |

---

## Key Takeaways

- Install via **pip** for the newest version; verify with `ansible --version`.
- `ansible.cfg` controls behavior; nearest file wins.
- **SSH keys + become (sudo)** are the backbone of connectivity & permissions.
- Learn the CLI family: `ansible`, `ansible-playbook`, `ansible-galaxy`, `ansible-vault`, `ansible-doc`.
