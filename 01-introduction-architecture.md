# 01 — Introduction & Architecture

## What is Ansible?

**Ansible** is an open-source **IT automation** tool used for:

- **Configuration Management** — keep servers in a desired state (packages, files, services).
- **Application Deployment** — deploy apps consistently across many machines.
- **Orchestration** — coordinate multi-tier deployments (DB → backend → frontend → load balancer).
- **Provisioning** — spin up cloud infrastructure (AWS, Azure, GCP).
- **Security & Compliance** — enforce policies across your fleet.

> Created by **Michael DeHaan** in 2012, acquired by **Red Hat** in 2015.

---

## Key Characteristics

| Feature | Description |
|--------|-------------|
| **Agentless** | No software/agent to install on managed nodes. Uses **SSH** (Linux) or **WinRM** (Windows). |
| **Push-based** | Control node *pushes* configuration to managed nodes (Puppet/Chef are pull-based). |
| **Idempotent** | Running the same playbook multiple times produces the same result — no unwanted changes. |
| **Declarative + Procedural** | You declare desired state (YAML), but tasks run in order (top to bottom). |
| **Simple (YAML)** | Human-readable playbooks; low learning curve. |
| **Python-based** | Written in Python; modules run on the target using Python. |

---

## Why "Agentless" matters

```mermaid
flowchart LR
    subgraph Traditional["Agent-based (Puppet/Chef)"]
        A[Control Server] -- needs agent --> B[Agent on Node1]
        A -- needs agent --> C[Agent on Node2]
    end
    subgraph Ansible["Agentless (Ansible)"]
        D[Control Node] -- SSH --> E[Node1]
        D -- SSH --> F[Node2]
    end
```

- No extra ports, daemons, or agents to maintain.
- Only requirement on managed nodes: **SSH access + Python** (for Linux).
- The control node only needs **Ansible + Python**.

---

## Ansible Architecture

```mermaid
flowchart TD
    subgraph Control["Control Node (Ansible installed)"]
        PB[Playbooks - YAML]
        INV[Inventory - hosts]
        MOD[Modules]
        PLUG[Plugins]
        CFG[ansible.cfg]
    end

    PB --> ENGINE[Ansible Engine]
    INV --> ENGINE
    MOD --> ENGINE
    PLUG --> ENGINE
    CFG --> ENGINE

    ENGINE -- SSH/WinRM --> N1[Managed Node 1]
    ENGINE -- SSH/WinRM --> N2[Managed Node 2]
    ENGINE -- SSH/WinRM --> N3[Managed Node 3]
```

### Core Components

| Component | Purpose |
|-----------|---------|
| **Control Node** | The machine where Ansible is installed and commands are run from. |
| **Managed Nodes** | The target servers/devices being configured (a.k.a. *hosts*). |
| **Inventory** | List of managed nodes (INI/YAML), can be grouped. |
| **Modules** | Small programs that do the actual work (e.g., `apt`, `copy`, `service`). Ansible ships 1000s. |
| **Tasks** | A single action = one module call. |
| **Playbooks** | YAML files containing an ordered set of plays/tasks. |
| **Plays** | Maps a group of hosts to a set of tasks. |
| **Roles** | Reusable, structured bundles of tasks/vars/templates. |
| **Plugins** | Extend core functionality (connection, callback, lookup, filter). |
| **Facts** | System information auto-gathered from managed nodes. |
| **ansible.cfg** | Configuration file controlling Ansible behavior. |

---

## How Ansible Executes (High-Level Flow)

```mermaid
sequenceDiagram
    participant U as User
    participant C as Control Node
    participant N as Managed Node
    U->>C: Run playbook (ansible-playbook site.yml)
    C->>C: Read inventory + playbook
    C->>N: Connect via SSH
    C->>N: Gather facts (setup module)
    C->>N: Copy temp Python module
    N->>N: Execute module (idempotent)
    N-->>C: Return JSON result (ok/changed/failed)
    C->>N: Remove temp module
    C-->>U: Show recap (ok/changed/unreachable/failed)
```

**Steps in words:**
1. Ansible reads the **inventory** and **playbook**.
2. Connects to each managed node over **SSH**.
3. Copies the required **module** (Python code) to a temp dir on the node.
4. Executes the module — module checks current state and only changes what's needed (**idempotency**).
5. Returns a **JSON** result, then deletes the temp module.
6. Prints a **PLAY RECAP** summary.

---

## Push vs Pull

```mermaid
flowchart LR
    subgraph Push["Ansible - PUSH"]
        CN[Control Node] -->|pushes config| Node1
        CN -->|pushes config| Node2
    end
    subgraph Pull["Puppet/Chef - PULL"]
        Master[Master Server]
        AgentA[Agent] -->|pulls config| Master
        AgentB[Agent] -->|pulls config| Master
    end
```

---

## Ansible vs Other Tools (Quick Compare)

| Feature | Ansible | Puppet | Chef | Terraform |
|--------|---------|--------|------|-----------|
| Language | YAML | Puppet DSL (Ruby) | Ruby DSL | HCL |
| Model | Push | Pull | Pull | Push |
| Agent | Agentless | Agent | Agent | Agentless |
| Main use | Config mgmt + orchestration | Config mgmt | Config mgmt | Infra provisioning |
| Idempotent | Yes | Yes | Yes | Yes |

> **Ansible vs Terraform:** Terraform is best for *provisioning infrastructure* (declarative state). Ansible is best for *configuring* that infrastructure. They are often used **together**.

---

## Ansible Editions

- **Ansible Core** — the open-source CLI engine (`ansible`, `ansible-playbook`).
- **Ansible Community (ansible package)** — Core + a curated set of collections.
- **Ansible Automation Platform (AAP)** — Red Hat's enterprise product (includes **AWX/Automation Controller** — a web UI, RBAC, scheduling, REST API).
- **AWX** — the open-source upstream of Automation Controller.

---

## Key Takeaways

- Ansible = **agentless, push-based, idempotent** automation via **SSH**.
- Control node runs playbooks; managed nodes just need SSH + Python.
- Written in **Python**, configured in **YAML**.
- Core building blocks: **Inventory → Playbook → Plays → Tasks → Modules**.
