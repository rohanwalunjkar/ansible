# 08 — Vault, Tags, Error Handling & Galaxy

## Part A — Ansible Vault (secrets management)

**Ansible Vault** encrypts sensitive data (passwords, API keys, certs) so it can be safely stored in Git.

```mermaid
flowchart LR
    PLAIN[secrets.yml plaintext] -- ansible-vault encrypt --> ENC[secrets.yml encrypted]
    ENC -- --ask-vault-pass at runtime --> DEC[decrypted in memory only]
```

### Common Commands
```bash
# Create a new encrypted file
ansible-vault create secrets.yml

# Encrypt an existing file
ansible-vault encrypt vars/secrets.yml

# Edit an encrypted file
ansible-vault edit secrets.yml

# View without editing
ansible-vault view secrets.yml

# Decrypt (back to plaintext)
ansible-vault decrypt secrets.yml

# Change the vault password
ansible-vault rekey secrets.yml

# Encrypt a single string (inline)
ansible-vault encrypt_string 'S3cret!' --name 'db_password'
```

### Running playbooks with Vault
```bash
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --vault-password-file ~/.vault_pass.txt
```

### Encrypted variable example
```yaml
# secrets.yml (encrypted on disk)
db_password: SuperSecret123
api_key: abc-123-xyz
```

```yaml
# Using it in a play
- hosts: db
  vars_files:
    - secrets.yml
  tasks:
    - name: Configure DB password
      mysql_user:
        name: app
        password: "{{ db_password }}"
```

> **Best practice:** encrypt only the secret values (e.g., `group_vars/all/vault.yml`) and keep non-secret vars in plain files.

---

## Part B — Tags (selective execution)

**Tags** let you run or skip specific tasks/roles.

```yaml
tasks:
  - name: Install packages
    apt:
      name: nginx
      state: present
    tags:
      - install
      - nginx

  - name: Deploy config
    template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    tags:
      - config
```

### Running with tags
```bash
ansible-playbook site.yml --tags "install"          # only install tasks
ansible-playbook site.yml --tags "install,config"   # multiple
ansible-playbook site.yml --skip-tags "config"      # everything except config
ansible-playbook site.yml --list-tags               # show all tags
```

### Special Tags
| Tag | Behavior |
|-----|----------|
| `always` | Runs unless explicitly skipped |
| `never` | Only runs if explicitly requested |
| `tagged` | Run only tasks that have any tag |
| `untagged` | Run only tasks with no tags |
| `all` | Run everything (default) |

```yaml
- name: Always run this
  debug: msg="setup"
  tags: [always]

- name: Debug helper (opt-in)
  debug: var=result
  tags: [never, debug]     # only runs with --tags debug
```

---

## Part C — Error Handling

### `ignore_errors`
```yaml
- name: This may fail but continue
  command: /bin/false
  ignore_errors: true
```

### `failed_when` (custom failure condition)
```yaml
- name: Check disk
  command: df -h
  register: df_out
  failed_when: "'100%' in df_out.stdout"
```

### `changed_when` (custom changed condition)
```yaml
- name: Run script
  command: /opt/check.sh
  register: out
  changed_when: "'MODIFIED' in out.stdout"
  # e.g., a read-only command should never report changed
  # changed_when: false
```

### Blocks — `block` / `rescue` / `always` (try/catch/finally)

```mermaid
flowchart TD
    B[block: main tasks] --> OK{Error?}
    OK -- No --> A[always: cleanup]
    OK -- Yes --> R[rescue: recovery tasks]
    R --> A
```

```yaml
- name: Safe deployment
  block:
    - name: Deploy app
      command: /opt/deploy.sh

    - name: Run smoke test
      uri:
        url: http://localhost:8080/health

  rescue:
    - name: Roll back on failure
      command: /opt/rollback.sh

    - debug:
        msg: "Deployment failed, rolled back"

  always:
    - name: Always clean temp files
      file:
        path: /tmp/deploy
        state: absent
```

### `any_errors_fatal` & `max_fail_percentage`
```yaml
- hosts: web
  any_errors_fatal: true        # stop ALL hosts if any host fails
  max_fail_percentage: 30       # abort if >30% of hosts fail
```

---

## Part D — Execution Strategies & Delegation

### Strategies
| Strategy | Behavior |
|----------|----------|
| `linear` (default) | All hosts finish a task before the next starts |
| `free` | Each host runs as fast as it can, independently |
| `serial` | Rolling updates in batches |

```yaml
- hosts: web
  serial: 2          # update 2 hosts at a time (rolling)
  strategy: linear
```

```mermaid
flowchart LR
    subgraph Rolling["serial: 2 - rolling update"]
        B1[Batch 1: web1, web2] --> B2[Batch 2: web3, web4]
    end
```

### Delegation & `run_once`
```yaml
- name: Add host to load balancer (run on LB, not the web host)
  command: /opt/add_to_lb.sh {{ inventory_hostname }}
  delegate_to: loadbalancer01

- name: Run a migration only once
  command: /opt/migrate.sh
  run_once: true
```

---

## Part E — Ansible Galaxy, Collections & Modules

**Ansible Galaxy** is the public hub for sharing **roles** and **collections**.

```bash
# Install a role
ansible-galaxy install geerlingguy.nginx

# Install a collection
ansible-galaxy collection install community.docker
ansible-galaxy collection install amazon.aws

# From a requirements file
ansible-galaxy install -r requirements.yml
```

```yaml
# requirements.yml
roles:
  - name: geerlingguy.nginx
    version: "3.1.0"
collections:
  - name: community.docker
  - name: amazon.aws
```

### Collections (modern packaging)
A **collection** bundles modules, roles, plugins, and docs under a namespace: `namespace.collection.module`.

```yaml
- name: Use fully-qualified collection name (FQCN)
  amazon.aws.ec2_instance:
    name: web-server
    instance_type: t2.micro
```

```mermaid
flowchart TD
    GALAXY[Ansible Galaxy Hub] --> ROLES[Roles]
    GALAXY --> COLL[Collections]
    COLL --> MODS[Modules]
    COLL --> PLUGINS[Plugins]
    COLL --> RROLES[Roles]
```

---

## Key Takeaways

- **Vault** encrypts secrets so they're safe in Git; unlock with `--ask-vault-pass`.
- **Tags** run/skip selected tasks; `always` & `never` are special.
- Error handling: **`ignore_errors`**, **`failed_when`**, **`changed_when`**, and **`block/rescue/always`** (try/catch/finally).
- **`serial`** enables rolling updates; **`delegate_to`** & **`run_once`** control where/how often tasks run.
- **Galaxy** shares **roles** & **collections**; use **FQCN** (`namespace.collection.module`).
