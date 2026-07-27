# 09 — Best Practices, Real-World Patterns & Cheat Sheet

## Best Practices

### Project Structure (recommended layout)
```
production-project/
├── ansible.cfg
├── inventory/
│   ├── production
│   ├── staging
│   ├── group_vars/
│   │   ├── all.yml
│   │   └── web.yml
│   └── host_vars/
├── roles/
│   ├── common/
│   ├── webserver/
│   └── database/
├── playbooks/
│   ├── site.yml           # master playbook
│   ├── web.yml
│   └── db.yml
├── files/
├── templates/
└── requirements.yml
```

```mermaid
flowchart TD
    SITE[site.yml master] --> WEB[web.yml]
    SITE --> DB[db.yml]
    WEB --> RW[role: webserver]
    DB --> RD[role: database]
    WEB --> RC[role: common]
    DB --> RC
```

### Do's
- ✅ Use **roles** for anything reused; keep playbooks thin.
- ✅ Always **name** your tasks — improves readability & output.
- ✅ Keep playbooks **idempotent** (prefer modules over `shell`/`command`).
- ✅ Use **`--check`** (dry run) + **`--diff`** before applying to prod.
- ✅ Store secrets in **Vault**; never commit plaintext credentials.
- ✅ Separate inventories per environment (`production`, `staging`).
- ✅ Use **`group_vars`/`host_vars`** instead of hardcoding.
- ✅ Pin role/collection **versions** in `requirements.yml`.
- ✅ Use **handlers** for restarts (only restart when config changes).
- ✅ Lint with **`ansible-lint`** and validate with **`--syntax-check`**.

### Don'ts
- ❌ Don't use `shell`/`command` when a real module exists.
- ❌ Don't ignore idempotency (avoid `changed` on every run).
- ❌ Don't disable `host_key_checking` in production.
- ❌ Don't store secrets in plaintext or in Git.
- ❌ Don't put everything in one giant playbook.

---

## Idempotency Tips
| Problem | Fix |
|---------|-----|
| `command`/`shell` always shows changed | add `changed_when: false` or use `creates:`/`removes:` |
| Re-running edits a file repeatedly | use `lineinfile`/`template` instead of `echo >>` |
| Downloads every run | `get_url` checks checksum; add `creates:` |

```yaml
- name: Run only if marker file missing
  command: /opt/setup.sh
  args:
    creates: /opt/.setup_done      # skip if this file exists
```

---

## Performance Tuning
```ini
# ansible.cfg
[defaults]
forks = 20                # more parallelism
gathering = smart         # cache facts
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 3600

[ssh_connection]
pipelining = True         # fewer SSH ops, big speedup
control_path = /tmp/ansible-%%h-%%p-%%r
```

| Technique | Benefit |
|-----------|---------|
| `pipelining = True` | Reduces SSH connections per task |
| `forks` increase | More hosts in parallel |
| `gather_facts: false` | Skip fact-gathering when unneeded |
| Fact caching | Reuse facts across runs |
| `async` / `poll` | Long-running tasks in background |

```yaml
- name: Long backup (async, fire-and-forget)
  command: /opt/backup.sh
  async: 3600        # max runtime seconds
  poll: 0            # don't wait
```

---

## Real-World Pattern 1 — Rolling Web Deployment (zero-downtime)
```yaml
---
- name: Rolling deploy
  hosts: web
  become: true
  serial: 1                        # one host at a time
  max_fail_percentage: 0
  tasks:
    - name: Remove host from load balancer
      command: /opt/lb_remove.sh {{ inventory_hostname }}
      delegate_to: loadbalancer

    - name: Deploy new code
      git:
        repo: https://github.com/example/app.git
        dest: /var/www/app
        version: "{{ release_tag }}"
      notify: Restart app

    - name: Health check
      uri:
        url: http://localhost:8080/health
        status_code: 200
      retries: 5
      delay: 3
      register: health
      until: health.status == 200

    - name: Add host back to load balancer
      command: /opt/lb_add.sh {{ inventory_hostname }}
      delegate_to: loadbalancer

  handlers:
    - name: Restart app
      service:
        name: app
        state: restarted
```

---

## Real-World Pattern 2 — LAMP Stack (multi-play)
```yaml
---
- name: Database tier
  hosts: db
  become: true
  roles:
    - mysql

- name: Web tier
  hosts: web
  become: true
  roles:
    - common
    - apache
    - php
    - { role: app_deploy, app_version: "2.0" }
```

---

## Real-World Pattern 3 — Wait / Retry
```yaml
- name: Wait for port 8080 to be open
  wait_for:
    port: 8080
    host: localhost
    timeout: 60

- name: Retry until service healthy
  uri:
    url: http://localhost/health
  register: r
  until: r.status == 200
  retries: 10
  delay: 5
```

---

## Testing & Quality Tools
| Tool | Purpose |
|------|---------|
| `ansible-lint` | Catch bad practices/style issues |
| `--syntax-check` | Validate YAML/syntax |
| `--check` + `--diff` | Dry run + show changes |
| **Molecule** | Test roles in containers/VMs |
| `yamllint` | YAML formatting |

```bash
ansible-lint site.yml
ansible-playbook site.yml --syntax-check
molecule test          # inside a role
```

---

## Integration in CI/CD
```mermaid
flowchart LR
    DEV[Git push] --> CI[CI Pipeline]
    CI --> LINT[ansible-lint + syntax-check]
    LINT --> DRY[ansible-playbook --check]
    DRY --> DEPLOY[ansible-playbook to staging]
    DEPLOY --> PROD[Approve to production]
```

---

## Command Cheat Sheet

```bash
# Connectivity & facts
ansible all -m ping
ansible web1 -m setup

# Ad-hoc
ansible web -m apt -a "name=nginx state=present" -b
ansible web -m service -a "name=nginx state=restarted" -b

# Playbooks
ansible-playbook site.yml
ansible-playbook site.yml --check --diff
ansible-playbook site.yml --limit web1
ansible-playbook site.yml --tags install
ansible-playbook site.yml -e "version=2.0"
ansible-playbook site.yml --start-at-task "Deploy config"
ansible-playbook site.yml --list-tasks
ansible-playbook site.yml -vvv

# Inventory
ansible-inventory --graph
ansible-inventory --list

# Vault
ansible-vault create secrets.yml
ansible-vault edit secrets.yml
ansible-playbook site.yml --ask-vault-pass

# Galaxy
ansible-galaxy init myrole
ansible-galaxy install -r requirements.yml
ansible-galaxy collection install community.docker

# Docs
ansible-doc apt
ansible-doc -l
```

---

## Key Takeaways

- Structure projects with **roles + per-environment inventories**.
- Prioritize **idempotency, naming, Vault for secrets, and dry runs**.
- Tune performance with **pipelining, forks, fact caching, async**.
- Use **rolling deployments** (`serial` + `delegate_to`) for zero downtime.
- Validate with **ansible-lint, syntax-check, Molecule** and wire into **CI/CD**.
