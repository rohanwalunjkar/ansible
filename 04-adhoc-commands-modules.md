# 04 — Ad-Hoc Commands & Modules

## What are Ad-Hoc Commands?

**One-off** commands run directly from the CLI (no playbook). Great for quick tasks: checking uptime, restarting a service, copying a file.

### Syntax
```bash
ansible <pattern> -m <module> -a "<arguments>" [options]
```

| Part | Meaning |
|------|---------|
| `<pattern>` | Which hosts (e.g., `all`, `web`) |
| `-m <module>` | Module to run (default `command`) |
| `-a "<args>"` | Module arguments |
| `-b` | Become (sudo) |
| `-i` | Inventory file |
| `-f` | Forks (parallelism) |

```mermaid
flowchart LR
    U[ansible web -m ping] --> ENG[Ansible Engine]
    ENG -- SSH --> H1[web1]
    ENG -- SSH --> H2[web2]
    H1 -- pong --> ENG
    H2 -- pong --> ENG
```

---

## Common Ad-Hoc Examples

```bash
# Ping all hosts (connectivity test)
ansible all -m ping

# Run a shell command
ansible web -m command -a "uptime"
ansible web -a "df -h"                 # command is default module

# Use shell (supports pipes/redirects/vars)
ansible web -m shell -a "cat /var/log/syslog | tail -n 20"

# Install a package (needs sudo)
ansible web -m apt -a "name=nginx state=present" -b

# Start & enable a service
ansible web -m service -a "name=nginx state=started enabled=yes" -b

# Copy a file
ansible web -m copy -a "src=./index.html dest=/var/www/html/index.html" -b

# Create a user
ansible web -m user -a "name=deploy state=present" -b

# Gather facts
ansible web1 -m setup

# Reboot
ansible web -m reboot -b
```

---

## `command` vs `shell` vs `raw`

| Module | Runs through shell? | Pipes/redirects/vars? | Needs Python on target? |
|--------|--------------------|-----------------------|-------------------------|
| `command` | No | No | Yes |
| `shell` | Yes (`/bin/sh`) | Yes | Yes |
| `raw` | Yes (direct SSH) | Yes | **No** (bootstrapping) |

> Prefer **specific modules** (`apt`, `copy`, `service`) over `command`/`shell` because they are **idempotent**. Use `raw` only to bootstrap Python on a bare node.

---

## What is a Module?

A **module** is a small, reusable unit of code that performs one task and is **idempotent**.

```mermaid
flowchart TD
    TASK[Task] --> MOD[Module]
    MOD --> CHECK{Is state already correct?}
    CHECK -- Yes --> OK[Return 'ok' - no change]
    CHECK -- No --> ACT[Make the change]
    ACT --> CHANGED[Return 'changed']
```

- Modules return **JSON**: `ok`, `changed`, `failed`, `skipped`.
- Modules are **idempotent**: they check state first and only act if needed.

---

## Module Categories (with popular examples)

| Category | Modules |
|----------|---------|
| **Packages** | `apt`, `yum`, `dnf`, `package`, `pip`, `npm` |
| **Files** | `copy`, `file`, `template`, `lineinfile`, `blockinfile`, `fetch`, `stat`, `unarchive` |
| **Services** | `service`, `systemd` |
| **Users/Groups** | `user`, `group` |
| **Commands** | `command`, `shell`, `raw`, `script` |
| **Source Control** | `git` |
| **Cloud** | `amazon.aws.ec2_instance`, `azure.azcollection.*`, `google.cloud.*` |
| **Containers** | `docker_container`, `community.docker.*`, `kubernetes.core.k8s` |
| **Networking** | `uri`, `get_url`, `firewalld` |
| **DB** | `mysql_db`, `postgresql_db` |
| **Utility** | `debug`, `set_fact`, `setup`, `wait_for`, `assert`, `cron` |

---

## Frequently Used Modules (quick reference)

```yaml
# file - manage files/dirs/permissions/symlinks
- file:
    path: /opt/app
    state: directory      # directory, file, touch, absent, link
    owner: deploy
    mode: '0755'

# copy - copy a file to target
- copy:
    src: app.conf
    dest: /etc/app/app.conf
    mode: '0644'

# template - copy a Jinja2 template (rendered)
- template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf

# lineinfile - ensure a line exists in a file
- lineinfile:
    path: /etc/hosts
    line: "10.0.0.5 db.internal"

# get_url - download a file
- get_url:
    url: https://example.com/app.tar.gz
    dest: /tmp/app.tar.gz

# service - manage service state
- service:
    name: nginx
    state: restarted      # started, stopped, restarted, reloaded
    enabled: yes
```

---

## Getting Module Help

```bash
ansible-doc apt                 # full docs for the apt module
ansible-doc -l                  # list all modules
ansible-doc -s copy             # show playbook snippet
```

---

## Key Takeaways

- **Ad-hoc** commands = quick, one-off tasks: `ansible <pattern> -m <module> -a "<args>"`.
- Use `-m ping` to test connectivity, `-b` for sudo.
- **Modules** are idempotent building blocks; prefer specific modules over `shell`/`command`.
- `ansible-doc` is your built-in documentation.
