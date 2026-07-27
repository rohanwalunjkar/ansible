# 10 — Ansible Interview Questions (Brief)

Concise Q&A grouped by difficulty. Great for quick revision before an interview.

---

## Basics

**1. What is Ansible?**
An open-source, **agentless**, **push-based** automation tool for configuration management, app deployment, orchestration, and provisioning. Uses **SSH** and **YAML**.

**2. Why is Ansible agentless? What are the benefits?**
No agent/daemon on managed nodes — it connects over SSH. Benefits: less maintenance, no extra ports/software, faster setup, more secure.

**3. What are the requirements for control & managed nodes?**
Control node: Linux + Python + Ansible. Managed node: SSH access + Python (Linux) or WinRM (Windows).

**4. What language is Ansible written in? What language are playbooks in?**
Ansible is written in **Python**; playbooks are written in **YAML**.

**5. What is idempotency?**
Running a playbook multiple times gives the **same result** without making unnecessary changes. Modules check current state first and only act if needed.

**6. Push vs Pull model — where does Ansible fit?**
Ansible is **push** (control node pushes to nodes). Puppet/Chef are **pull** (agents pull from a master).

**7. What is an inventory?**
A file listing managed nodes, optionally grouped. Can be **static** (INI/YAML) or **dynamic** (cloud plugins).

**8. What is an ad-hoc command?**
A one-off CLI command: `ansible web -m apt -a "name=nginx state=present" -b`. Good for quick tasks without a playbook.

---

## Core Concepts

**9. Playbook vs Play vs Task vs Module?**
- **Playbook** = YAML file with one or more plays.
- **Play** = maps hosts to tasks.
- **Task** = a single action (one module call).
- **Module** = the code that does the actual work.

**10. What is a module? Name a few.**
Reusable, idempotent unit of work. Examples: `apt`, `yum`, `copy`, `file`, `service`, `template`, `git`, `user`, `debug`.

**11. command vs shell vs raw?**
- `command`: no shell (no pipes/vars), needs Python.
- `shell`: runs via `/bin/sh` (pipes/vars OK).
- `raw`: direct SSH, no Python needed — used to bootstrap Python.

**12. What are facts? How do you gather them?**
System info auto-collected by the **setup** module at play start (e.g., `ansible_os_family`). Gather manually: `ansible host -m setup`. Disable with `gather_facts: false`.

**13. What are handlers?**
Special tasks triggered by **`notify`** that run **once at the end of a play**, and **only if** the notifying task changed something. Used for restarts/reloads.

**14. What is a template?**
A `.j2` file with **Jinja2** placeholders, rendered with variables/facts before being copied to the node (via `template` module).

**15. copy vs template module?**
`copy` = static files. `template` = files needing variable substitution (Jinja2).

**16. What is a role?**
A structured, reusable bundle of tasks/vars/templates/handlers in a standard directory layout. Created with `ansible-galaxy init`.

**17. Explain the role directory structure.**
`tasks/`, `handlers/`, `templates/`, `files/`, `vars/`, `defaults/`, `meta/`, `tests/`. `main.yml` is the entry point in each.

**18. vars vs defaults in a role?**
`defaults/` = lowest precedence (easily overridden). `vars/` = higher precedence (harder to override).

---

## Variables & Logic

**19. What is variable precedence (highest)?**
**Extra vars (`-e`)** have the highest precedence; **role defaults** the lowest.

**20. What is a registered variable?**
Captures a task's output with `register:` for later use (`stdout`, `rc`, `changed`, etc.).

**21. What is set_fact?**
Creates/updates variables dynamically at runtime.

**22. How do conditionals work?**
Using **`when:`** — task runs only if the expression is true. Multiple list items = AND.

**23. How do loops work?**
Using **`loop:`** (modern) to iterate over lists/dicts. Older: `with_items`.

**24. What are magic variables?**
Built-in vars like `hostvars`, `groups`, `group_names`, `inventory_hostname`, `ansible_play_hosts`.

**25. What is Jinja2 used for?**
Templating — variable substitution, filters, loops, and conditionals in templates and playbooks.

---

## Advanced

**26. What is Ansible Vault?**
Encrypts sensitive data (passwords, keys) so it's safe in Git. Commands: `ansible-vault create/encrypt/edit/view`. Run with `--ask-vault-pass`.

**27. What are tags?**
Labels to selectively run/skip tasks: `--tags`, `--skip-tags`. Special tags: `always`, `never`.

**28. How do you handle errors?**
`ignore_errors`, `failed_when`, `changed_when`, and **`block/rescue/always`** (try/catch/finally).

**29. What is block/rescue/always?**
Error-handling structure: `block` = main tasks, `rescue` = runs on failure, `always` = runs regardless.

**30. What is delegate_to?**
Runs a task on a **different host** than the current one (e.g., update load balancer from a web host's play).

**31. What is run_once?**
Runs a task only **once** across all hosts (e.g., DB migration).

**32. What is serial? Use case?**
Controls batch size for **rolling updates** (`serial: 2` = 2 hosts at a time) to achieve zero-downtime deployments.

**33. What are execution strategies?**
`linear` (default — all hosts sync per task), `free` (each host runs independently), `serial` (batched).

**34. import vs include (roles/tasks)?**
`import_*` = **static** (parsed at parse time). `include_*` = **dynamic** (evaluated at runtime; supports loops/conditions better).

**35. What is async & poll?**
Run long tasks in the background. `async` = max runtime, `poll: 0` = fire-and-forget.

**36. What is Ansible Galaxy?**
Public hub to share/download **roles** and **collections**. Install: `ansible-galaxy install/collection install`.

**37. What is a collection?**
A packaged bundle of modules, roles, and plugins under a namespace. Referenced via **FQCN**: `namespace.collection.module`.

**38. How do you speed up Ansible?**
Enable **SSH pipelining**, increase **forks**, use **fact caching**, `gather_facts: false`, and `async` for long tasks.

**39. What is --check and --diff?**
`--check` = dry run (no changes). `--diff` = shows what would change in files.

**40. What is ansible.cfg?**
The main config file controlling behavior (inventory path, forks, become, ssh settings). Nearest file wins.

---

## Scenario / Practical

**41. How do you run a task only on Ubuntu hosts?**
`when: ansible_distribution == "Ubuntu"`.

**42. How do you restart a service only when config changes?**
Use a **handler** triggered by `notify` from the config task.

**43. How do you store a DB password securely?**
Encrypt it with **Ansible Vault** (e.g., `group_vars/all/vault.yml`), reference via variable.

**44. How do you target multiple groups?**
Host patterns: `web:db` (union), `web:&prod` (intersection), `web:!web1` (exclusion).

**45. How do you make a shell command idempotent?**
Use `creates:`/`removes:` args, or set `changed_when: false`, or prefer a real module.

**46. How do you deploy with zero downtime?**
`serial` for rolling batches + `delegate_to` to remove/add from load balancer + health checks with `until/retries`.

**47. How do you override a variable at runtime?**
Pass extra vars: `ansible-playbook site.yml -e "http_port=8080"`.

**48. How do you test a role?**
Use **Molecule** (containers/VMs), plus `ansible-lint` and `--syntax-check`.

**49. Difference between Ansible and Terraform?**
Terraform = infrastructure **provisioning** (declarative state). Ansible = **configuration management**. Often used together.

**50. How do you debug a playbook?**
Use `-v/-vvv` verbosity, the `debug` module, `--step`, `--start-at-task`, and `--check`.

---

## Rapid-Fire One-Liners

| Question | Answer |
|----------|--------|
| Default connection type? | SSH |
| Default module for `-a`? | `command` |
| Default forks? | 5 |
| Config file order? | `ANSIBLE_CONFIG` → `./ansible.cfg` → `~/.ansible.cfg` → `/etc/ansible/ansible.cfg` |
| Fact-gathering module? | `setup` |
| Encrypt secrets with? | `ansible-vault` |
| Scaffold a role? | `ansible-galaxy init` |
| Dry run flag? | `--check` |
| Privilege escalation? | `become: true` |
| Template extension? | `.j2` |
| Test connectivity? | `-m ping` |
| Rolling update keyword? | `serial` |

---

## Key Takeaways

- Know the **core hierarchy** (Playbook → Play → Task → Module) cold.
- Be crisp on **idempotency, agentless, push model, and facts**.
- Understand **roles, handlers, templates, vault, tags, and error handling**.
- Have **scenario answers** ready (zero-downtime, secrets, conditionals).
