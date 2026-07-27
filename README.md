# Ansible Notes 📘

Complete, example-driven Ansible notes with diagrams — organized for learning and interview prep.

## 📑 Table of Contents

| # | Topic | What's inside |
|---|-------|---------------|
| 01 | [Introduction & Architecture](01-introduction-architecture.md) | What Ansible is, agentless/push/idempotent, architecture, execution flow, tool comparison |
| 02 | [Installation & Setup](02-installation-setup.md) | Install methods, `ansible.cfg`, SSH keys, `become` (sudo), CLI tools |
| 03 | [Inventory](03-inventory.md) | Static/dynamic inventory, groups, `group_vars`/`host_vars`, host patterns |
| 04 | [Ad-Hoc Commands & Modules](04-adhoc-commands-modules.md) | Ad-hoc syntax, `command`/`shell`/`raw`, module categories & references |
| 05 | [Playbooks](05-playbooks.md) | YAML, play anatomy, multi-play, running & recap, idempotency, full example |
| 06 | [Variables, Facts, Loops & Conditionals](06-variables-facts-loops-conditionals.md) | Variable precedence, facts, `register`, `set_fact`, `when`, `loop`, Jinja2 filters |
| 07 | [Handlers, Templates & Roles](07-handlers-templates-roles.md) | Handlers, Jinja2 templates, role structure, `import`/`include` |
| 08 | [Vault, Tags, Error Handling & Galaxy](08-vault-tags-errorhandling-galaxy.md) | Vault, tags, `block/rescue/always`, strategies, delegation, collections |
| 09 | [Best Practices & Real-World](09-best-practices-realworld-cheatsheet.md) | Project layout, performance, rolling deploys, testing, CI/CD, cheat sheet |
| 10 | [Interview Questions (Brief)](10-interview-questions.md) | 50 Q&A + rapid-fire one-liners |

---

## 🗺️ Learning Path

```mermaid
flowchart LR
    A[01 Intro & Architecture] --> B[02 Install & Setup]
    B --> C[03 Inventory]
    C --> D[04 Ad-Hoc & Modules]
    D --> E[05 Playbooks]
    E --> F[06 Variables & Facts]
    F --> G[07 Handlers/Templates/Roles]
    G --> H[08 Vault/Tags/Errors]
    H --> I[09 Best Practices]
    I --> J[10 Interview Prep]
```

---

## 🧠 Core Mental Model

```mermaid
flowchart TD
    INV[Inventory - which hosts] --> PB[Playbook - what to do]
    PB --> PLAY[Plays - hosts to tasks]
    PLAY --> TASK[Tasks - one action each]
    TASK --> MOD[Modules - idempotent workers]
    MOD -- SSH --> NODES[Managed Nodes]
```

**One-liner:** Ansible is an **agentless, push-based, idempotent** automation tool that uses **SSH** and **YAML** to configure your infrastructure.

---

## ⚡ Quick Start

```bash
# 1. Install
python3 -m pip install --user ansible

# 2. Test connectivity
ansible all -i inventory/hosts -m ping

# 3. Run a playbook (dry run first)
ansible-playbook -i inventory/hosts site.yml --check --diff
ansible-playbook -i inventory/hosts site.yml
```

---

## ✅ Coverage Checklist

- [x] Architecture & core concepts
- [x] Installation, config, SSH, become
- [x] Inventory (static + dynamic) & host patterns
- [x] Ad-hoc commands & modules
- [x] Playbooks & idempotency
- [x] Variables, facts, loops, conditionals
- [x] Handlers, templates, roles
- [x] Vault, tags, error handling, strategies
- [x] Galaxy & collections
- [x] Best practices, performance, real-world patterns
- [x] Interview questions (brief)

> Every file ends with a **Key Takeaways** section and includes **diagrams + examples**.
