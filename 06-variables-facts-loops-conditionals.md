# 06 — Variables, Facts, Loops & Conditionals

## Variables

Variables let you reuse values and make playbooks flexible.

```yaml
vars:
  http_port: 80
  app_name: myapp
  packages:
    - nginx
    - git
  db:
    host: 10.0.0.5
    port: 3306
```

### Using variables (Jinja2 `{{ }}`)
```yaml
- name: Open firewall port
  firewalld:
    port: "{{ http_port }}/tcp"
    state: enabled

- debug:
    msg: "App {{ app_name }} connects to {{ db.host }}:{{ db.port }}"
```

> Quote when a value **starts** with `{{ }}`: `port: "{{ http_port }}"`.

---

## Where Variables Can Be Defined

| Location | Example |
|----------|---------|
| Inventory | `web1 http_port=80` |
| `group_vars/` | `group_vars/web.yml` |
| `host_vars/` | `host_vars/web1.yml` |
| Playbook `vars:` | inline in a play |
| `vars_files:` | external YAML file |
| Role `defaults/` & `vars/` | role variables |
| `set_fact` | created at runtime |
| Registered vars | from task output |
| Extra vars (`-e`) | CLI, highest priority |

---

## Variable Precedence (low → high)

```mermaid
flowchart TD
    A[role defaults - lowest] --> B[inventory vars]
    B --> C[group_vars/all]
    C --> D[group_vars/group]
    D --> E[host_vars/host]
    E --> F[play vars]
    F --> G[task vars]
    G --> H[registered / set_fact]
    H --> I[extra vars -e - HIGHEST]
```

> **Rule of thumb:** `-e` (extra vars) always wins; **role defaults** are the weakest (meant to be overridden).

---

## `vars_files` and External Vars

```yaml
- hosts: web
  vars_files:
    - vars/app.yml
    - vars/secrets.yml
  tasks:
    - debug:
        var: app_version
```

```yaml
# vars/app.yml
app_version: "2.1.0"
app_env: production
```

---

## Registered Variables (capture task output)

```yaml
- name: Check nginx status
  command: systemctl is-active nginx
  register: nginx_status
  ignore_errors: true

- name: Show result
  debug:
    msg: "Nginx is {{ nginx_status.stdout }}"
```

Common fields on registered vars: `stdout`, `stderr`, `rc` (return code), `changed`, `failed`.

---

## `set_fact` (create variables at runtime)

```yaml
- name: Build a full name
  set_fact:
    full_hostname: "{{ app_name }}-{{ ansible_hostname }}"
```

---

## Facts (auto-gathered system info)

At the start of a play, Ansible runs the **setup** module to gather **facts** about each node.

```bash
ansible web1 -m setup                      # all facts
ansible web1 -m setup -a "filter=ansible_os_family"
```

### Common Facts
| Fact | Example value |
|------|---------------|
| `ansible_hostname` | web1 |
| `ansible_os_family` | Debian / RedHat |
| `ansible_distribution` | Ubuntu |
| `ansible_distribution_version` | 22.04 |
| `ansible_default_ipv4.address` | 10.0.0.1 |
| `ansible_processor_vcpus` | 4 |
| `ansible_memtotal_mb` | 8192 |
| `ansible_architecture` | x86_64 |

```yaml
- debug:
    msg: "OS is {{ ansible_distribution }} {{ ansible_distribution_version }}"
```

### Disable / speed up fact gathering
```yaml
- hosts: web
  gather_facts: false     # skip if you don't need facts (faster)
```

```mermaid
flowchart LR
    A[Play starts] --> B[setup module runs]
    B --> C[Facts stored as variables]
    C --> D[Use facts in tasks/templates]
```

---

## Magic Variables (built-in)

| Variable | Meaning |
|----------|---------|
| `hostvars` | Access another host's vars/facts |
| `groups` | All groups + their hosts |
| `group_names` | Groups the current host belongs to |
| `inventory_hostname` | Current host's inventory name |
| `ansible_play_hosts` | Hosts active in the current play |

```yaml
- debug:
    msg: "DB IP is {{ hostvars['db1'].ansible_default_ipv4.address }}"
```

---

## Conditionals — `when`

```yaml
- name: Install Apache on RedHat only
  yum:
    name: httpd
    state: present
  when: ansible_os_family == "RedHat"

- name: Install Apache on Debian only
  apt:
    name: apache2
    state: present
  when: ansible_os_family == "Debian"
```

### Multiple conditions
```yaml
# AND (list = all must be true)
when:
  - ansible_os_family == "Debian"
  - ansible_distribution_version == "22.04"

# OR
when: ansible_os_family == "Debian" or ansible_os_family == "RedHat"

# Based on a registered variable
when: nginx_status.rc != 0

# Check if variable is defined
when: my_var is defined
when: my_var is not defined
```

```mermaid
flowchart TD
    T[Task with when] --> C{Condition true?}
    C -- Yes --> RUN[Run task]
    C -- No --> SKIP[Skip - status 'skipped']
```

---

## Loops

### Simple loop (`loop`)
```yaml
- name: Install multiple packages
  apt:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - git
    - curl
```

### Loop over a list variable
```yaml
- name: Create users
  user:
    name: "{{ item }}"
    state: present
  loop: "{{ user_list }}"
```

### Loop over dictionaries
```yaml
- name: Create users with groups
  user:
    name: "{{ item.name }}"
    groups: "{{ item.group }}"
  loop:
    - { name: 'alice', group: 'admin' }
    - { name: 'bob',   group: 'dev' }
```

### Loop with index / conditions
```yaml
- name: Print with index
  debug:
    msg: "{{ item }} at index {{ ansible_loop.index }}"
  loop: "{{ servers }}"
  loop_control:
    extended: true

- name: Conditional loop
  debug:
    msg: "{{ item }}"
  loop: [1, 2, 3, 4, 5]
  when: item > 2
```

> Older syntax used `with_items`; modern Ansible prefers `loop`.

---

## Jinja2 Filters (transform data)

```yaml
{{ name | upper }}                 # UPPERCASE
{{ name | lower }}
{{ my_var | default('fallback') }} # default if undefined
{{ list | length }}                # count
{{ list | join(', ') }}            # join to string
{{ number | int }}
{{ path | basename }}              # filename
{{ dict | to_json }}
{{ text | regex_replace('a','b') }}
```

---

## Key Takeaways

- Variables come from many places; **extra vars (`-e`) win**, **role defaults lose**.
- **Facts** are auto-gathered system data (`ansible_*`); disable with `gather_facts: false` for speed.
- **`register`** captures task output; **`set_fact`** creates runtime vars.
- **`when`** = conditionals; **`loop`** = iteration.
- **Jinja2 filters** transform values inline.
