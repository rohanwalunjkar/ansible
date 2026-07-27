# 07 — Handlers, Templates, Roles

## Part A — Handlers

A **handler** is a special task that runs **only when notified** by another task — typically to restart/reload a service **only if something changed**.

```mermaid
flowchart TD
    T[Task: update config] -->|changed?| C{Changed}
    C -- Yes --> N[notify handler]
    C -- No --> SKIP[Handler NOT run]
    N --> END[Run handler at END of play]
```

### Example
```yaml
- name: Configure nginx
  hosts: web
  become: true
  tasks:
    - name: Copy nginx config
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: Restart nginx        # trigger handler

    - name: Copy site config
      copy:
        src: site.conf
        dest: /etc/nginx/conf.d/site.conf
      notify: Restart nginx        # same handler, runs once

  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
```

### Handler Rules
- Run **once** at the **end of the play**, even if notified multiple times.
- Only run if the notifying task reported **changed**.
- Run in the **order handlers are defined**, not notified.
- Force immediately with `meta: flush_handlers`.

```yaml
- name: Force handlers now
  meta: flush_handlers
```

---

## Part B — Templates (Jinja2)

**Templates** are files with **Jinja2** placeholders that Ansible renders with variables/facts before copying to the target. Files end with **`.j2`**.

```mermaid
flowchart LR
    TPL[template .j2 with variables] --> RENDER[Ansible renders with vars + facts]
    RENDER --> OUT[Final file on managed node]
```

### The `template` module
```yaml
- name: Deploy nginx config
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    mode: '0644'
  notify: Restart nginx
```

### Example template — `nginx.conf.j2`
```jinja
# Managed by Ansible - do not edit manually
server {
    listen {{ http_port }};
    server_name {{ ansible_hostname }};

    root {{ app_dir }};

    {% if enable_ssl %}
    listen 443 ssl;
    ssl_certificate {{ ssl_cert_path }};
    {% endif %}

    # Loop over upstream servers
    upstream backend {
    {% for server in backend_servers %}
        server {{ server.host }}:{{ server.port }};
    {% endfor %}
    }
}
```

### Jinja2 Syntax in Templates
| Syntax | Purpose |
|--------|---------|
| `{{ var }}` | Output a variable |
| `{% if %} ... {% endif %}` | Conditional |
| `{% for x in list %} ... {% endfor %}` | Loop |
| `{# comment #}` | Comment |
| `{{ var | filter }}` | Apply a filter |

> `copy` vs `template`: use **`copy`** for static files, **`template`** when the file needs variables.

---

## Part C — Roles

A **role** is a **reusable, structured** way to organize playbook content (tasks, variables, files, templates, handlers) into a standard directory layout. Roles make automation **modular and shareable**.

### Why Roles?
- Reusability across projects.
- Cleaner, smaller playbooks.
- Shareable via **Ansible Galaxy**.
- Clear separation of concerns.

### Standard Role Directory Structure

```
roles/
└── webserver/
    ├── tasks/
    │   └── main.yml         # main task list (required)
    ├── handlers/
    │   └── main.yml         # handlers
    ├── templates/
    │   └── nginx.conf.j2    # Jinja2 templates
    ├── files/
    │   └── index.html       # static files to copy
    ├── vars/
    │   └── main.yml         # high-priority variables
    ├── defaults/
    │   └── main.yml         # default (low-priority) variables
    ├── meta/
    │   └── main.yml         # role metadata & dependencies
    ├── library/             # custom modules
    └── README.md
```

```mermaid
flowchart TD
    ROLE[Role: webserver] --> TASKS[tasks/main.yml]
    ROLE --> HANDLERS[handlers/main.yml]
    ROLE --> TEMPLATES[templates/]
    ROLE --> FILES[files/]
    ROLE --> VARS[vars/main.yml]
    ROLE --> DEFAULTS[defaults/main.yml]
    ROLE --> META[meta/main.yml]
```

### Folder Meanings
| Folder | Purpose |
|--------|---------|
| `tasks/` | Main list of tasks to run |
| `handlers/` | Handlers used by the role |
| `templates/` | Jinja2 templates (`.j2`) |
| `files/` | Static files for `copy` |
| `vars/` | Variables (higher priority) |
| `defaults/` | Default variables (lowest priority, easily overridden) |
| `meta/` | Author info + role dependencies |
| `tests/` | Sample test playbooks |

### Creating a Role
```bash
ansible-galaxy init webserver     # scaffolds the folder structure
```

### Example role — `roles/webserver/tasks/main.yml`
```yaml
---
- name: Install nginx
  apt:
    name: nginx
    state: present
  notify: Restart nginx

- name: Deploy config
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: Restart nginx

- name: Ensure nginx running
  service:
    name: nginx
    state: started
    enabled: true
```

### `roles/webserver/handlers/main.yml`
```yaml
---
- name: Restart nginx
  service:
    name: nginx
    state: restarted
```

### `roles/webserver/defaults/main.yml`
```yaml
---
http_port: 80
app_dir: /var/www/html
```

### Using Roles in a Playbook
```yaml
---
- name: Configure servers
  hosts: web
  become: true
  roles:
    - webserver
    - { role: database, db_port: 3306 }   # role with variables
```

### Advanced role inclusion
```yaml
tasks:
  - import_role:                # STATIC - parsed at parse time
      name: webserver
  - include_role:               # DYNAMIC - included at runtime
      name: database
    when: install_db | bool
```

| Type | Behavior |
|------|----------|
| `import_role` / `import_tasks` | **Static** — processed when the playbook is parsed |
| `include_role` / `include_tasks` | **Dynamic** — processed during execution (supports loops/conditions better) |

---

## Role Execution Order

```mermaid
flowchart TD
    A[pre_tasks] --> B[roles - in listed order]
    B --> C[tasks]
    C --> D[post_tasks]
    D --> E[handlers - if notified]
```

---

## Key Takeaways

- **Handlers** run at the end of a play, **only when notified by a changed task** — perfect for restarts.
- **Templates** are `.j2` Jinja2 files rendered with variables/facts; use `template` module.
- **Roles** organize automation into a standard folder structure for reuse and sharing.
- Scaffold roles with `ansible-galaxy init`; `defaults/` are overridable, `vars/` are higher priority.
