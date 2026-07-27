# 05 — Playbooks

## What is a Playbook?

A **playbook** is a **YAML** file describing the desired state of your systems. It contains one or more **plays**; each play maps a group of **hosts** to an ordered list of **tasks**.

```mermaid
flowchart TD
    PB[Playbook] --> P1[Play 1: hosts=web]
    PB --> P2[Play 2: hosts=db]
    P1 --> T1[Task: install nginx]
    P1 --> T2[Task: copy config]
    P1 --> T3[Task: start service]
    P2 --> T4[Task: install mysql]
```

**Hierarchy:** `Playbook → Plays → Tasks → Modules`

---

## YAML Essentials (playbooks are YAML)

```yaml
---                        # document start
key: value                 # key-value
list:                      # a list
  - item1
  - item2
nested:
  child: value             # indentation = 2 spaces, NO tabs
boolean: true              # true/false, yes/no
string: "hello"
```

> **Rules:** indentation with **spaces only**, consistent nesting, `---` at the top, `:` after keys.

---

## Basic Playbook Structure

```yaml
---
- name: Configure web servers          # play name
  hosts: web                            # target hosts
  become: true                          # run as sudo
  vars:                                 # play variables
    http_port: 80
  tasks:                                # list of tasks
    - name: Install nginx
      apt:
        name: nginx
        state: present

    - name: Copy config file
      copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf

    - name: Start and enable nginx
      service:
        name: nginx
        state: started
        enabled: true
```

---

## Anatomy of a Play

| Key | Purpose |
|-----|---------|
| `name` | Human-readable description |
| `hosts` | Target host/group pattern |
| `become` | Privilege escalation (sudo) |
| `vars` / `vars_files` | Variables for the play |
| `gather_facts` | Collect system facts (default: true) |
| `tasks` | Ordered list of actions |
| `handlers` | Tasks triggered by `notify` |
| `roles` | Reusable role bundles |
| `pre_tasks` / `post_tasks` | Run before/after roles |
| `tags` | Selective execution labels |

---

## Multi-Play Playbook

```yaml
---
- name: Set up database tier
  hosts: db
  become: true
  tasks:
    - name: Install MySQL
      apt:
        name: mysql-server
        state: present

- name: Set up web tier
  hosts: web
  become: true
  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present
```

```mermaid
sequenceDiagram
    participant A as Ansible
    participant DB as db hosts
    participant WEB as web hosts
    A->>DB: Play 1 - install MySQL
    DB-->>A: done
    A->>WEB: Play 2 - install nginx
    WEB-->>A: done
```

Plays run **top to bottom, in order**.

---

## Running Playbooks

```bash
ansible-playbook site.yml                       # run
ansible-playbook -i inventory/hosts site.yml    # with inventory
ansible-playbook site.yml --check               # DRY RUN (no changes)
ansible-playbook site.yml --diff                # show file diffs
ansible-playbook site.yml --limit web1          # only one host
ansible-playbook site.yml --tags "install"      # only tagged tasks
ansible-playbook site.yml --skip-tags "debug"   # skip tags
ansible-playbook site.yml -e "http_port=8080"   # extra vars
ansible-playbook site.yml --start-at-task "Copy config file"
ansible-playbook site.yml -vvv                  # verbose debug
ansible-playbook site.yml --syntax-check        # validate syntax
ansible-playbook site.yml --list-tasks          # preview tasks
ansible-playbook site.yml --list-hosts          # preview hosts
```

### Check Mode (Dry Run)
```mermaid
flowchart LR
    A[--check] --> B{Would this change something?}
    B -- Yes --> C[Report 'changed' but DON'T apply]
    B -- No --> D[Report 'ok']
```

---

## Understanding the Output / PLAY RECAP

```
PLAY [Configure web servers] ***********************

TASK [Gathering Facts] *****************************
ok: [web1]

TASK [Install nginx] *******************************
changed: [web1]

TASK [Start and enable nginx] **********************
ok: [web1]

PLAY RECAP *****************************************
web1 : ok=3  changed=1  unreachable=0  failed=0  skipped=0
```

| Status | Meaning |
|--------|---------|
| **ok** | Task ran; state already correct (or gathered info) |
| **changed** | Task made a change |
| **unreachable** | Could not connect (SSH failure) |
| **failed** | Task errored |
| **skipped** | Condition (`when`) was false |
| **rescued/ignored** | From block error handling |

---

## Idempotency in Action

```mermaid
flowchart TD
    R1[1st run] --> C1[changed=1 - nginx installed]
    R2[2nd run] --> C2[changed=0 - already present]
    R3[3rd run] --> C3[changed=0 - stable state]
```

Good playbooks report **changed=0** on repeated runs — proof they are idempotent.

---

## Full Real-World Example

```yaml
---
- name: Deploy web application
  hosts: web
  become: true
  vars:
    app_dir: /var/www/myapp
    app_port: 8080
  tasks:
    - name: Install required packages
      apt:
        name:
          - nginx
          - git
        state: present
        update_cache: true

    - name: Create app directory
      file:
        path: "{{ app_dir }}"
        state: directory
        owner: www-data
        mode: '0755'

    - name: Clone application repo
      git:
        repo: https://github.com/example/myapp.git
        dest: "{{ app_dir }}"
        version: main

    - name: Deploy nginx config from template
      template:
        src: myapp.conf.j2
        dest: /etc/nginx/sites-available/myapp
      notify: Restart nginx

    - name: Enable site
      file:
        src: /etc/nginx/sites-available/myapp
        dest: /etc/nginx/sites-enabled/myapp
        state: link
      notify: Restart nginx

  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
```

---

## Key Takeaways

- Playbooks are **YAML**; hierarchy is **Playbook → Plays → Tasks → Modules**.
- Tasks run **in order**, top to bottom.
- Use `--check` (dry run) and `--diff` before applying to production.
- Read the **PLAY RECAP** to understand `ok/changed/failed/unreachable`.
- Well-written playbooks are **idempotent** (`changed=0` on re-runs).
