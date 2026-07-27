# 03 — Inventory

The **inventory** defines the **managed nodes** (hosts) Ansible manages and lets you organize them into **groups**.

---

## Inventory Types

```mermaid
flowchart TD
    INV[Inventory] --> STATIC[Static Inventory<br/>INI / YAML files]
    INV --> DYNAMIC[Dynamic Inventory<br/>scripts / plugins]
    DYNAMIC --> CLOUD[AWS EC2 / Azure / GCP]
    DYNAMIC --> CMDB[CMDB / K8s / VMware]
```

- **Static** — hand-written host lists (INI/YAML). Good for small/fixed environments.
- **Dynamic** — generated at runtime from cloud APIs. Good for elastic/cloud infra.

---

## Static Inventory — INI Format

```ini
# inventory/hosts

# Ungrouped hosts
mail.example.com

[web]
web1.example.com
web2.example.com
192.168.1.10

[db]
db1.example.com ansible_host=10.0.0.5 ansible_user=admin

[web:vars]
ansible_user=ubuntu
http_port=80

# Group of groups
[production:children]
web
db
```

### Ranges (patterns)
```ini
[web]
web[01:05].example.com      # web01 ... web05
```

---

## Static Inventory — YAML Format

```yaml
# inventory/hosts.yml
all:
  children:
    web:
      hosts:
        web1.example.com:
        web2.example.com:
      vars:
        ansible_user: ubuntu
        http_port: 80
    db:
      hosts:
        db1.example.com:
          ansible_host: 10.0.0.5
          ansible_user: admin
    production:
      children:
        web:
        db:
```

---

## Group Hierarchy (visualized)

```mermaid
flowchart TD
    ALL[all] --> PROD[production]
    PROD --> WEB[web]
    PROD --> DB[db]
    WEB --> W1[web1.example.com]
    WEB --> W2[web2.example.com]
    DB --> D1[db1.example.com]
```

- **`all`** — implicit group containing every host.
- **`ungrouped`** — implicit group for hosts not in any other group.
- **`:children`** — creates a group-of-groups.

---

## Connection Variables (common)

| Variable | Purpose |
|----------|---------|
| `ansible_host` | Real IP/DNS to connect to |
| `ansible_user` | SSH user |
| `ansible_port` | SSH port (default 22) |
| `ansible_ssh_private_key_file` | Path to private key |
| `ansible_connection` | `ssh` (default), `local`, `winrm`, `docker` |
| `ansible_python_interpreter` | Path to Python on the node |
| `ansible_become` | Enable privilege escalation |

Example:
```ini
[web]
web1 ansible_host=10.0.0.1 ansible_user=ubuntu ansible_port=2222 ansible_python_interpreter=/usr/bin/python3
```

---

## Variable Files — `group_vars` & `host_vars`

Ansible auto-loads variables from these directories (next to your inventory or playbook):

```
inventory/
├── hosts
├── group_vars/
│   ├── all.yml        # applies to ALL hosts
│   ├── web.yml        # applies to 'web' group
│   └── db.yml
└── host_vars/
    ├── web1.example.com.yml   # applies to a single host
    └── db1.example.com.yml
```

```yaml
# group_vars/web.yml
http_port: 80
max_clients: 200
app_env: production
```

---

## Inspecting Inventory

```bash
ansible-inventory --list                 # full JSON
ansible-inventory --graph                # tree view
ansible-inventory --host web1.example.com

ansible all --list-hosts                 # list all hosts
ansible web --list-hosts                 # hosts in 'web'
```

---

## Host Patterns (targeting)

Used with `ansible <pattern>` or a playbook's `hosts:` line.

| Pattern | Matches |
|---------|---------|
| `all` or `*` | Every host |
| `web` | Group `web` |
| `web1.example.com` | Single host |
| `web:db` | Union — web OR db |
| `web:&staging` | Intersection — in web AND staging |
| `web:!web1` | Exclusion — web but NOT web1 |
| `web*` | Wildcard match |
| `web[0]` | First host in group |
| `~(web|db).*\.com` | Regex |

```bash
ansible 'web:&production' -m ping         # web hosts that are also production
ansible 'all:!db' -m ping                 # everything except db
```

---

## Dynamic Inventory (concept + example)

For cloud environments, hosts change constantly. A **dynamic inventory plugin** queries the cloud API.

```yaml
# inventory/aws_ec2.yml
plugin: amazon.aws.aws_ec2
regions:
  - us-east-1
filters:
  tag:Environment: production
keyed_groups:
  - key: tags.Role       # creates groups like 'role_web'
    prefix: role
```

```bash
ansible-inventory -i inventory/aws_ec2.yml --graph
```

```mermaid
flowchart LR
    A[ansible-playbook] --> B[Dynamic Inventory Plugin]
    B -->|API call| C[(AWS EC2 API)]
    C -->|returns live hosts| B
    B --> D[Grouped hosts by tag]
```

---

## Key Takeaways

- Inventory can be **static** (INI/YAML) or **dynamic** (cloud plugins).
- Organize hosts into **groups** and **groups-of-groups** (`:children`).
- Store variables in **`group_vars/`** and **`host_vars/`**.
- Use **host patterns** (`:` union, `:&` intersection, `:!` exclusion) to target hosts precisely.
