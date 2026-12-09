# Ansible Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Ansible: 50 easy, 50 moderate and 50 advanced. The answers target ansible-core 2.22, the current release on the Ansible docs site, and the community Ansible package 15 built on it. Where a feature changed between releases, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Ansible?](#1-what-is-ansible)
- [2: What is the difference between ansible-core and the ansible package?](#2-what-is-the-difference-between-ansible-core-and-the-ansible-package)
- [3: How do you install Ansible on a control node?](#3-how-do-you-install-ansible-on-a-control-node)
- [4: What is a control node and what is a managed node?](#4-what-is-a-control-node-and-what-is-a-managed-node)
- [5: What is an inventory?](#5-what-is-an-inventory)
- [6: What is the default inventory file location?](#6-what-is-the-default-inventory-file-location)
- [7: What is a playbook?](#7-what-is-a-playbook)
- [8: What is a play?](#8-what-is-a-play)
- [9: What is a task?](#9-what-is-a-task)
- [10: What is a module?](#10-what-is-a-module)
- [11: What is the fully qualified collection name (FQCN) and why do you use it?](#11-what-is-the-fully-qualified-collection-name-fqcn-and-why-do-you-use-it)
- [12: What is a handler?](#12-what-is-a-handler)
- [13: What does idempotency mean in Ansible?](#13-what-does-idempotency-mean-in-ansible)
- [14: What does changed mean in Ansible output?](#14-what-does-changed-mean-in-ansible-output)
- [15: What is ansible-playbook?](#15-what-is-ansible-playbook)
- [16: What is the ad hoc command in Ansible?](#16-what-is-the-ad-hoc-command-in-ansible)
- [17: What does the ping module do?](#17-what-does-the-ping-module-do)
- [18: What does become do?](#18-what-does-become-do)
- [19: What is ansible.cfg?](#19-what-is-ansiblecfg)
- [20: What is a variable and how do you set one?](#20-what-is-a-variable-and-how-do-you-set-one)
- [21: What is the debug module used for?](#21-what-is-the-debug-module-used-for)
- [22: What are facts?](#22-what-are-facts)
- [23: What is the difference between a vars file and group_vars?](#23-what-is-the-difference-between-a-vars-file-and-group_vars)
- [24: What is a role?](#24-what-is-a-role)
- [25: What is the difference between a role's defaults and vars?](#25-what-is-the-difference-between-a-roles-defaults-and-vars)
- [26: What is a template and how is it written?](#26-what-is-a-template-and-how-is-it-written)
- [27: What is the difference between copy and template?](#27-what-is-the-difference-between-copy-and-template)
- [28: What is a Jinja2 filter?](#28-what-is-a-jinja2-filter)
- [29: What is the difference between when and failed_when?](#29-what-is-the-difference-between-when-and-failed_when)
- [30: How do you run a task only when a condition is true?](#30-how-do-you-run-a-task-only-when-a-condition-is-true)
- [31: How do you loop over a list in Ansible?](#31-how-do-you-loop-over-a-list-in-ansible)
- [32: How do you loop over a dictionary?](#32-how-do-you-loop-over-a-dictionary)
- [33: What is a block in Ansible?](#33-what-is-a-block-in-ansible)
- [34: What do rescue and always do?](#34-what-do-rescue-and-always-do)
- [35: What are tags?](#35-what-are-tags)
- [36: What does --check mode do?](#36-what-does---check-mode-do)
- [37: What does --diff do?](#37-what-does---diff-do)
- [38: What is Ansible Vault?](#38-what-is-ansible-vault)
- [39: How do you encrypt a single variable with Vault?](#39-how-do-you-encrypt-a-single-variable-with-vault)
- [40: How do you run a playbook that uses Vault?](#40-how-do-you-run-a-playbook-that-uses-vault)
- [41: What is ansible-galaxy?](#41-what-is-ansible-galaxy)
- [42: What is a collection?](#42-what-is-a-collection)
- [43: What is ansible-doc?](#43-what-is-ansible-doc)
- [44: What is ansible-lint?](#44-what-is-ansible-lint)
- [45: What is the difference between the command module and the shell module?](#45-what-is-the-difference-between-the-command-module-and-the-shell-module)
- [46: What is a shell task's changed_when used for?](#46-what-is-a-shell-tasks-changed_when-used-for)
- [47: What does register do?](#47-what-does-register-do)
- [48: What is the inventory_hostname variable?](#48-what-is-the-inventory_hostname-variable)
- [49: What is the difference between a play's hosts and the --limit option?](#49-what-is-the-difference-between-a-plays-hosts-and-the---limit-option)
- [50: What does ansible-inventory do?](#50-what-does-ansible-inventory-do)

### Moderate Questions (51-100)

- [51: What is the order of variable precedence in Ansible?](#51-what-is-the-order-of-variable-precedence-in-ansible)
- [52: How do you see the value of a variable and where it came from?](#52-how-do-you-see-the-value-of-a-variable-and-where-it-came-from)
- [53: What are the most common causes of unexpected variable values?](#53-what-are-the-most-common-causes-of-unexpected-variable-values)
- [54: How does the template module decide when to change a file?](#54-how-does-the-template-module-decide-when-to-change-a-file)
- [55: What does the validate option do in template and copy?](#55-what-does-the-validate-option-do-in-template-and-copy)
- [56: What is the difference between include_tasks, import_tasks and their role versions?](#56-what-is-the-difference-between-include_tasks-import_tasks-and-their-role-versions)
- [57: How do you loop with a condition on each item?](#57-how-do-you-loop-with-a-condition-on-each-item)
- [58: How do you control the loop output and the loop variable name?](#58-how-do-you-control-the-loop-output-and-the-loop-variable-name)
- [59: What is the difference between loop and until?](#59-what-is-the-difference-between-loop-and-until)
- [60: How do you handle errors in a task without stopping the play?](#60-how-do-you-handle-errors-in-a-task-without-stopping-the-play)
- [61: What does any_errors_fatal do?](#61-what-does-any_errors_fatal-do)
- [62: What is serial and how does it work?](#62-what-is-serial-and-how-does-it-work)
- [63: What is the difference between serial and forks?](#63-what-is-the-difference-between-serial-and-forks)
- [64: What strategies does Ansible have?](#64-what-strategies-does-ansible-have)
- [65: How do async and poll work?](#65-how-do-async-and-poll-work)
- [66: What is delegate_to and when do you use it?](#66-what-is-delegate_to-and-when-do-you-use-it)
- [67: What is run_once?](#67-what-is-run_once)
- [68: What is the difference between local_action and delegate_to localhost?](#68-what-is-the-difference-between-local_action-and-delegate_to-localhost)
- [69: How does Ansible connect to a host, and what are the connection options?](#69-how-does-ansible-connect-to-a-host-and-what-are-the-connection-options)
- [70: What is pipelining and why does it help?](#70-what-is-pipelining-and-why-does-it-help)
- [71: How do you speed up SSH connections across many runs?](#71-how-do-you-speed-up-ssh-connections-across-many-runs)
- [72: What is fact caching?](#72-what-is-fact-caching)
- [73: What is the difference between a role's tasks and a playbook's tasks when using handlers?](#73-what-is-the-difference-between-a-roles-tasks-and-a-playbooks-tasks-when-using-handlers)
- [74: How do you force handlers to run when a task fails?](#74-how-do-you-force-handlers-to-run-when-a-task-fails)
- [75: What does meta do in a playbook?](#75-what-does-meta-do-in-a-playbook)
- [76: How do you use the dynamic inventory for a cloud provider?](#76-how-do-you-use-the-dynamic-inventory-for-a-cloud-provider)
- [77: What is the difference between a static and a dynamic inventory?](#77-what-is-the-difference-between-a-static-and-a-dynamic-inventory)
- [78: How do you pick a host subset that depends on a variable?](#78-how-do-you-pick-a-host-subset-that-depends-on-a-variable)
- [79: What is group_by and when do you use it?](#79-what-is-group_by-and-when-do-you-use-it)
- [80: How do you install roles and collections from a requirements file?](#80-how-do-you-install-roles-and-collections-from-a-requirements-file)
- [81: What is the difference between a collection and a role?](#81-what-is-the-difference-between-a-collection-and-a-role)
- [82: How do you check the version of a collection that is installed?](#82-how-do-you-check-the-version-of-a-collection-that-is-installed)
- [83: What is the difference between a module's options and its return values?](#83-what-is-the-difference-between-a-modules-options-and-its-return-values)
- [84: How do you call a REST API from a playbook?](#84-how-do-you-call-a-rest-api-from-a-playbook)
- [85: Why should you use no_log with API calls?](#85-why-should-you-use-no_log-with-api-calls)
- [86: How do you handle Jinja2 template errors in playbooks?](#86-how-do-you-handle-jinja2-template-errors-in-playbooks)
- [87: How do you use the set_fact module?](#87-how-do-you-use-the-set_fact-module)
- [88: What is the difference between set_fact and register?](#88-what-is-the-difference-between-set_fact-and-register)
- [89: How do you wait for a port or a file in Ansible?](#89-how-do-you-wait-for-a-port-or-a-file-in-ansible)
- [90: How do you reboot a host safely?](#90-how-do-you-reboot-a-host-safely)
- [91: How do you manage systemd services?](#91-how-do-you-manage-systemd-services)
- [92: How do you manage packages across different Linux distributions?](#92-how-do-you-manage-packages-across-different-linux-distributions)
- [93: How do you run tests for a role?](#93-how-do-you-run-tests-for-a-role)
- [94: What does Molecule check that ansible-lint does not?](#94-what-does-molecule-check-that-ansible-lint-does-not)
- [95: What is the purpose of the check mode version of a task?](#95-what-is-the-purpose-of-the-check-mode-version-of-a-task)
- [96: How does Ansible handle secrets in logs?](#96-how-does-ansible-handle-secrets-in-logs)
- [97: What is the difference between a playbook run that uses -e and one that uses vars_prompt?](#97-what-is-the-difference-between-a-playbook-run-that-uses--e-and-one-that-uses-vars_prompt)
- [98: How do you run the same playbook against several environments?](#98-how-do-you-run-the-same-playbook-against-several-environments)
- [99: What does the --start-at-task option do?](#99-what-does-the---start-at-task-option-do)
- [100: How do you make a playbook easy to read for others?](#100-how-do-you-make-a-playbook-easy-to-read-for-others)

### Advanced Questions (101-150)

- [101: How does Ansible execute a module on a remote host?](#101-how-does-ansible-execute-a-module-on-a-remote-host)
- [102: What is the role of the connection plugin, the action plugin and the module?](#102-what-is-the-role-of-the-connection-plugin-the-action-plugin-and-the-module)
- [103: Why does the template module render on the control node rather than the target?](#103-why-does-the-template-module-render-on-the-control-node-rather-than-the-target)
- [104: How does Ansible decide the order of variable lookups in templates, and why does that matter for performance?](#104-how-does-ansible-decide-the-order-of-variable-lookups-in-templates-and-why-does-that-matter-for-performance)
- [105: What is an execution environment?](#105-what-is-an-execution-environment)
- [106: How do you build an execution environment?](#106-how-do-you-build-an-execution-environment)
- [107: What is ansible-navigator for?](#107-what-is-ansible-navigator-for)
- [108: How do you run a playbook in an execution environment with ansible-navigator?](#108-how-do-you-run-a-playbook-in-an-execution-environment-with-ansible-navigator)
- [109: What is Ansible Automation Platform?](#109-what-is-ansible-automation-platform)
- [110: How are credentials handled in the automation controller?](#110-how-are-credentials-handled-in-the-automation-controller)
- [111: What is a workflow in the automation controller?](#111-what-is-a-workflow-in-the-automation-controller)
- [112: What is Event-Driven Ansible?](#112-what-is-event-driven-ansible)
- [113: What does a rulebook look like?](#113-what-does-a-rulebook-look-like)
- [114: How does an EDA rule get its event data, and how do you keep it safe?](#114-how-does-an-eda-rule-get-its-event-data-and-how-do-you-keep-it-safe)
- [115: How would you use Ansible to provision GPU servers for LLM inference?](#115-how-would-you-use-ansible-to-provision-gpu-servers-for-llm-inference)
- [116: How do you install NVIDIA drivers with Ansible, and why is it tricky?](#116-how-do-you-install-nvidia-drivers-with-ansible-and-why-is-it-tricky)
- [117: How do you deploy vLLM with Ansible?](#117-how-do-you-deploy-vllm-with-ansible)
- [118: How do you deploy Ollama with Ansible?](#118-how-do-you-deploy-ollama-with-ansible)
- [119: How do you call an LLM API from a playbook with the uri module?](#119-how-do-you-call-an-llm-api-from-a-playbook-with-the-uri-module)
- [120: How do you keep AI-generated playbook changes safe?](#120-how-do-you-keep-ai-generated-playbook-changes-safe)
- [121: How do you manage LLM API keys with Vault?](#121-how-do-you-manage-llm-api-keys-with-vault)
- [122: Does Ansible Lightspeed help write playbooks with AI?](#122-does-ansible-lightspeed-help-write-playbooks-with-ai)
- [123: What is the automation intelligent assistant in Ansible Automation Platform?](#123-what-is-the-automation-intelligent-assistant-in-ansible-automation-platform)
- [124: What is the Ansible Automation Platform MCP server?](#124-what-is-the-ansible-automation-platform-mcp-server)
- [125: Is there an Ansible MCP tool for working on playbooks?](#125-is-there-an-ansible-mcp-tool-for-working-on-playbooks)
- [126: How does Ansible compare with Terraform?](#126-how-does-ansible-compare-with-terraform)
- [127: How does Ansible compare with Chef and Puppet?](#127-how-does-ansible-compare-with-chef-and-puppet)
- [128: What are the trade-offs of an agentless model?](#128-what-are-the-trade-offs-of-an-agentless-model)
- [129: How do you write a custom module?](#129-how-do-you-write-a-custom-module)
- [130: What is the difference between a module and an action plugin?](#130-what-is-the-difference-between-a-module-and-an-action-plugin)
- [131: What other plugin types can you write?](#131-what-other-plugin-types-can-you-write)
- [132: How do you test a collection?](#132-how-do-you-test-a-collection)
- [133: How do you publish and sign a collection?](#133-how-do-you-publish-and-sign-a-collection)
- [134: What is an ansible-lint profile and why use one?](#134-what-is-an-ansible-lint-profile-and-why-use-one)
- [135: What is the difference between an unreachable host and a failed task?](#135-what-is-the-difference-between-an-unreachable-host-and-a-failed-task)
- [136: How do you scale Ansible to thousands of hosts?](#136-how-do-you-scale-ansible-to-thousands-of-hosts)
- [137: What is automation mesh?](#137-what-is-automation-mesh)
- [138: How do you keep the automation controller's own database and config safe?](#138-how-do-you-keep-the-automation-controllers-own-database-and-config-safe)
- [139: What is least privilege in an Ansible setup?](#139-what-is-least-privilege-in-an-ansible-setup)
- [140: What are the security risks in playbooks?](#140-what-are-the-security-risks-in-playbooks)
- [141: How do you handle an unsafe shell command with untrusted input?](#141-how-do-you-handle-an-unsafe-shell-command-with-untrusted-input)
- [142: How do you manage drift in an Ansible-managed fleet?](#142-how-do-you-manage-drift-in-an-ansible-managed-fleet)
- [143: How do you run an Ansible job from a CI pipeline?](#143-how-do-you-run-an-ansible-job-from-a-ci-pipeline)
- [144: What is the difference between the --syntax-check flag and --list-tasks?](#144-what-is-the-difference-between-the---syntax-check-flag-and---list-tasks)
- [145: How do you debug a failing playbook efficiently?](#145-how-do-you-debug-a-failing-playbook-efficiently)
- [146: How do you test a playbook without touching real servers?](#146-how-do-you-test-a-playbook-without-touching-real-servers)
- [147: What is the role of the Ansible Galaxy and Automation Hub sources?](#147-what-is-the-role-of-the-ansible-galaxy-and-automation-hub-sources)
- [148: What are some pitfalls with Jinja2 in Ansible?](#148-what-are-some-pitfalls-with-jinja2-in-ansible)
- [149: How do you handle a task that must run only once per change window?](#149-how-do-you-handle-a-task-that-must-run-only-once-per-change-window)
- [150: How would you design an Ansible system that uses AI to respond to incidents?](#150-how-would-you-design-an-ansible-system-that-uses-ai-to-respond-to-incidents)

---

# Easy Questions (1-50)

## 1: What is Ansible?

Ansible is an open source automation tool from Red Hat. You describe the state you want a machine to be in, using YAML files called playbooks, and Ansible connects to the machine and makes the changes needed to reach that state. By default it connects over SSH to Linux hosts and over WinRM to Windows hosts. It does not need an agent installed on the managed machines.

## 2: What is the difference between ansible-core and the ansible package?

ansible-core is the engine. It provides the ansible-playbook, ansible, ansible-vault, ansible-galaxy and ansible-config commands, the language and the built-in modules in the ansible.builtin collection. The ansible package is the community distribution. It installs ansible-core plus a large set of collections, such as community.general and amazon.aws. Teams that want a small, controlled install often use ansible-core alone and install only the collections they need.

## 3: How do you install Ansible on a control node?

Install it with pip into a virtual environment, or with your OS package manager. A common approach on Linux is:

```bash
python3 -m venv ~/ansible-venv
source ~/ansible-venv/bin/activate
pip install ansible-core
ansible --version
```

The control node needs Python. The managed nodes need Python too, unless you use a module that does not need it.

## 4: What is a control node and what is a managed node?

The control node is the machine where Ansible runs. It reads your playbooks and inventory and opens connections to the targets. A managed node is a machine that Ansible configures. Managed nodes need no Ansible installation for most modules, but they do need Python so that the modules can run on them.

## 5: What is an inventory?

An inventory is the list of hosts Ansible can manage, organized into groups. It can be a plain text INI-style file, a YAML file, or a script or plugin that builds the list dynamically. A minimal static inventory looks like this:

```ini
[webservers]
web1.example.com
web2.example.com

[dbservers]
db1.example.com
```

## 6: What is the default inventory file location?

The default is /etc/ansible/hosts. You can point Ansible at another inventory with the -i flag, or set the inventory key in ansible.cfg. In practice most projects keep an inventory file inside the project directory and pass it with -i.

## 7: What is a playbook?

A playbook is a YAML file that holds one or more plays. Each play maps a set of hosts to a list of tasks, and the playbook runs the plays in order from top to bottom.

```yaml
- name: Configure web servers
  hosts: webservers
  become: true
  tasks:
    - name: Install nginx
      ansible.builtin.package:
        name: nginx
        state: present
```

## 8: What is a play?

A play is one entry in a playbook. It sets the target hosts with the hosts key, and it can set variables, privilege settings, roles and tasks. A playbook can contain several plays, and each one can target a different group.

## 9: What is a task?

A task is one action that Ansible runs on each target host. It calls one module, such as ansible.builtin.copy or ansible.builtin.service, with the arguments that module needs. Tasks run in the order they are listed in the play.

## 10: What is a module?

A module is a unit of code that does one job on a target, such as installing a package, copying a file or starting a service. Ansible copies the module to the managed node, runs it, and collects the result as JSON. Ansible ships with hundreds of modules, and collections add many more.

## 11: What is the fully qualified collection name (FQCN) and why do you use it?

The FQCN is the full name of a module, made of its namespace, collection and module name, for example ansible.builtin.copy or community.general.ufw. Using FQCNs removes ambiguity, because two collections can ship modules with the same short name. ansible-lint flags short names such as copy as a style issue. Short names still work for the built-in modules, but the modern style is to write the FQCN every time.

## 12: What is a handler?

A handler is a task that runs only when another task reports a change and notifies it. Handlers are usually used to restart or reload a service after its config file changes. Handlers run once at the end of the play, even if they are notified several times.

```yaml
tasks:
  - name: Copy nginx config
    ansible.builtin.template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    notify: Reload nginx

handlers:
  - name: Reload nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

## 13: What does idempotency mean in Ansible?

Idempotency means that running the same playbook several times gives the same result. The first run makes the changes, and later runs find that the system is already in the desired state and report no change. Well-written modules check the current state before they act. Shell and command tasks are not idempotent by default, so you need to add checks such as creates or changed_when.

## 14: What does changed mean in Ansible output?

Each task ends with a status. ok means the task ran and the target was already in the right state. changed means the task made a change. failed means the task errored, and skipped means a condition was false. The PLAY RECAP at the end lists counts for each host.

## 15: What is ansible-playbook?

ansible-playbook is the command that runs a playbook. A typical run looks like this:

```bash
ansible-playbook -i inventory.ini site.yml
```

Other common flags are --check for a dry run, --diff to show file changes, --limit to target a subset of hosts, and -e to pass extra variables.

## 16: What is the ad hoc command in Ansible?

An ad hoc command runs one module against one or more hosts without a playbook. It is useful for quick checks and one-off changes.

```bash
ansible webservers -m ansible.builtin.ping
ansible all -b -m ansible.builtin.package -a "name=htop state=present"
```

## 17: What does the ping module do?

ansible.builtin.ping checks that Ansible can connect to a host and run Python on it. It does not send an ICMP ping. A successful run returns pong. It is the standard first test after you set up inventory.

## 18: What does become do?

become tells Ansible to run a task or play with elevated privileges, usually through sudo. You can set it on a play, a block or a task with become: true. Set the user with become_user, and the method with become_method. It is the Ansible equivalent of sudo.

## 19: What is ansible.cfg?

ansible.cfg is the configuration file for Ansible. It sets defaults such as the inventory path, the remote user, forks, the roles path and the SSH options. Ansible reads it from the first place it finds one: the ANSIBLE_CONFIG environment variable, ansible.cfg in the current directory, ~/.ansible.cfg, or /etc/ansible/ansible.cfg. Use ansible-config dump to see the values in effect.

## 20: What is a variable and how do you set one?

A variable stores a value that you can use in a playbook, template or inventory. You can define variables in a play with vars, in a file with vars_files, in inventory, in role defaults or vars, or on the command line with -e. Reference them with Jinja2 syntax:

```yaml
- name: Greet the user
  ansible.builtin.debug:
    msg: "Deploying version {{ app_version }}"
  vars:
    app_version: "1.4.2"
```

## 21: What is the debug module used for?

ansible.builtin.debug prints a message or the value of a variable. It is the main tool for checking what a variable holds during development. Use var to print a variable directly, or msg to print a string.

```yaml
- name: Show the disk list
  ansible.builtin.debug:
    var: ansible_facts.devices
```

## 22: What are facts?

Facts are information that Ansible collects about a host at the start of a play, such as the OS family, IP addresses, CPU count and mounted disks. They are stored in the ansible_facts variable. The setup module collects them, and gather_facts: true in the play runs it automatically. You can turn gathering off with gather_facts: false to save time when you do not need the data.

## 23: What is the difference between a vars file and group_vars?

Group variables live in files under group_vars/ named after an inventory group, for example group_vars/webservers.yml. Host variables live under host_vars/ named after a host. Ansible loads these files automatically for the matching hosts. A vars_files entry in a play loads a file you name explicitly, for every host the play targets.

## 24: What is a role?

A role is a standard directory layout for grouping related tasks, handlers, templates, files, variables and defaults. Roles make content reusable. A role has a fixed set of folders, such as tasks, handlers, defaults, vars, templates, files and meta. You apply a role in a play with the roles key or with include_role and import_role tasks.

## 25: What is the difference between a role's defaults and vars?

defaults/main.yml holds the lowest-priority variables in a role, so anyone can override them. vars/main.yml holds higher-priority variables that are meant for internal use and are hard to override. Put settings that users should change in defaults.

## 26: What is a template and how is it written?

A template is a file that Jinja2 renders before Ansible copies it to the target. You use the ansible.builtin.template module with a file ending in .j2. Variables inside double curly braces are replaced with their values.

```jinja
server_name {{ inventory_hostname }};
listen {{ http_port | default(80) }};
```

## 27: What is the difference between copy and template?

ansible.builtin.copy sends a file as it is. ansible.builtin.template renders the file with Jinja2 first, so variables and logic in the file are replaced with real values. Use copy for static files and template for any file that needs variables.

## 28: What is a Jinja2 filter?

A filter changes a value. It is written after a pipe character. Common filters include default, upper, lower, join, to_json and password_hash.

```yaml
- name: Show a value with a fallback
  ansible.builtin.debug:
    msg: "{{ region | default('us-east-1') | upper }}"
```

## 29: What is the difference between when and failed_when?

when is a condition that decides whether a task runs at all. failed_when is a condition that decides whether a task that ran counts as failed. Use when to skip work, and failed_when to change how a command's output is judged.

## 30: How do you run a task only when a condition is true?

Add a when clause with a Jinja2 expression. You can write the expression without the braces, because when already treats it as a condition.

```yaml
- name: Install Apache on Debian family hosts only
  ansible.builtin.package:
    name: apache2
    state: present
  when: ansible_facts['os_family'] == 'Debian'
```

## 31: How do you loop over a list in Ansible?

Use the loop keyword with the list to repeat the task over. The current item is available as item. Loops replace the older with_items style, which is still supported but not recommended for new code.

```yaml
- name: Create several users
  ansible.builtin.user:
    name: "{{ item }}"
    state: present
  loop:
    - alice
    - bob
    - carol
```

## 32: How do you loop over a dictionary?

Use the dict2items filter to turn a dictionary into a list of key and value pairs, then loop over the result. Each item has a key and a value field.

```yaml
- name: Print each setting
  ansible.builtin.debug:
    msg: "{{ item.key }} = {{ item.value }}"
  loop: "{{ app_settings | dict2items }}"
```

## 33: What is a block in Ansible?

A block groups several tasks so that they share options such as when, become or tags. It is also the base for error handling with rescue and always. A block is not a task, so it cannot be used with loop.

## 34: What do rescue and always do?

rescue holds tasks that run only when a task in the block fails. always holds tasks that run whether the block succeeds or fails. Together they work like try, catch and finally in other languages.

```yaml
- name: Deploy with rollback
  block:
    - name: Deploy the app
      ansible.builtin.command: /opt/app/deploy.sh
  rescue:
    - name: Roll back
      ansible.builtin.command: /opt/app/rollback.sh
  always:
    - name: Record the attempt
      ansible.builtin.debug:
        msg: "Deploy finished"
```

## 35: What are tags?

Tags are labels you attach to tasks, blocks, roles or plays. You can then run only the tagged parts with --tags, or skip them with --skip-tags. Tags are useful for running one part of a large playbook, such as only the configuration step.

```bash
ansible-playbook site.yml --tags "config"
```

## 36: What does --check mode do?

Check mode, started with --check, runs the playbook without making changes. Modules that support it report what they would have changed. Modules that do not support it are skipped. It is a useful preview, but it cannot predict results that depend on earlier tasks that did not run.

## 37: What does --diff do?

--diff shows the before and after content for changed files, usually as a unified diff. It is often used with --check to review file changes before applying them.

```bash
ansible-playbook site.yml --check --diff
```

## 38: What is Ansible Vault?

Ansible Vault encrypts sensitive data such as passwords and API keys, so you can store them in a project repository. You can encrypt a whole file or a single value. Vault data is decrypted at run time with a password, or with a password file or script.

## 39: How do you encrypt a single variable with Vault?

Use ansible-vault encrypt_string. It prints a YAML value that you paste into a vars file. The rest of the file stays readable.

```bash
ansible-vault encrypt_string 'sup3r-secret' --name 'db_password'
```

## 40: How do you run a playbook that uses Vault?

Pass a password with --ask-vault-pass, or point to a file with --vault-password-file. Keep the password file out of version control.

```bash
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --vault-password-file ~/.vault_pass.txt
```

## 41: What is ansible-galaxy?

ansible-galaxy is the command for installing roles and collections. It downloads them from Ansible Galaxy or another configured source, such as Automation Hub or a private Git repository. Use a requirements file to pin the versions your project needs.

```bash
ansible-galaxy collection install community.general
ansible-galaxy install -r requirements.yml
```

## 42: What is a collection?

A collection is a package that bundles playbook content such as modules, plugins, roles and docs under one namespace. Collections have a version number and can be installed separately from ansible-core. Most modules that are not in ansible.builtin now come from collections.

## 43: What is ansible-doc?

ansible-doc shows the documentation for a module, plugin or keyword, including its options and examples. It is the fastest way to check the arguments of a module you have not used before.

```bash
ansible-doc ansible.builtin.copy
```

## 44: What is ansible-lint?

ansible-lint is a linter for Ansible content. It checks playbooks and roles for bad practices, such as missing names, short module names, risky file modes and deprecated syntax. Running it in CI catches many problems before a playbook reaches production.

## 45: What is the difference between the command module and the shell module?

command runs a program directly and does not pass the text through a shell, so pipes, redirects and variables do not work. shell runs the text through /bin/sh, so those features work. Prefer command when you can, because it is safer and easier to read. Use shell only when you need shell features.

## 46: What is a shell task's changed_when used for?

command and shell always report changed unless you tell them otherwise. changed_when is a condition that decides whether the task counts as changed. It lets you report a change only when the output shows one.

```yaml
- name: Check the app version
  ansible.builtin.command: /opt/app/bin/version
  register: app_version
  changed_when: false
```

## 47: What does register do?

register saves the result of a task in a variable, so later tasks can read it. The variable holds fields such as stdout, stderr, rc and changed. It is used together with when and debug.

```yaml
- name: Read the hostname
  ansible.builtin.command: hostname
  register: host_result

- name: Show it
  ansible.builtin.debug:
    var: host_result.stdout
```

## 48: What is the inventory_hostname variable?

inventory_hostname holds the name of the current host as it appears in the inventory. It is often used in templates and tasks, for example to set a server name. It is different from ansible_hostname, which is a fact that comes from the host itself.

## 49: What is the difference between a play's hosts and the --limit option?

The hosts key in a play sets which inventory group or host the play targets. --limit narrows that set further at run time, without editing the playbook. For example, --limit web1 runs the play only on web1 if it is part of the play's hosts.

## 50: What does ansible-inventory do?

ansible-inventory shows the inventory that Ansible builds. It can print the group tree with --graph, the full variable set for each host with --list or --host, and the output of dynamic inventory plugins. It is the best tool for checking why a host has an unexpected variable.

```bash
ansible-inventory -i inventory.ini --graph
ansible-inventory -i inventory.ini --host web1
```

# Moderate Questions (51-100)

## 51: What is the order of variable precedence in Ansible?

Ansible has many places to set variables, and they have a fixed order. The lowest priority is role defaults, then inventory group vars, host vars, playbook vars and vars files, then role vars and task vars. Extra vars passed with -e have the highest priority. A value set in a higher-priority place replaces the same name from a lower one. The official precedence list runs to about twenty levels, so most teams only rely on a few of them: defaults, group_vars, host_vars, play vars and -e.

## 52: How do you see the value of a variable and where it came from?

Run ansible-inventory --host for inventory values, or add a debug task that prints the variable. ansible -m debug with -a "var=name" also works for ad hoc checks. When a value is unexpected, check the higher-priority sources first, especially -e values and host_vars.

## 53: What are the most common causes of unexpected variable values?

A group_vars file for a group a host belongs to indirectly, a host_vars file that was not updated, a -e flag left in a shell alias, or a role default that another role's vars overrides. Use ansible-inventory --host to confirm the merged result before debugging the tasks.

## 54: How does the template module decide when to change a file?

The template module renders the Jinja2 file on the control node, then compares the result with the file on the target. It only writes the file if the content differs, and it reports changed only in that case. Set the owner, group and mode options so permission changes are also managed.

## 55: What does the validate option do in template and copy?

validate runs a command against the new file before Ansible replaces the old one. The placeholder %s stands for the temporary file path. If the check fails, the old file stays in place. This protects a running service from a broken config.

```yaml
- name: Deploy sshd config safely
  ansible.builtin.template:
    src: sshd_config.j2
    dest: /etc/ssh/sshd_config
    validate: /usr/sbin/sshd -t -f %s
  notify: Restart sshd
```

## 56: What is the difference between include_tasks, import_tasks and their role versions?

import_tasks is static. Ansible loads the file when it parses the playbook, so its tasks show in --list-tasks and tags and when apply to every task. include_tasks is dynamic. Ansible loads the file when it reaches the task, so loop and variables set at run time work, but tags and when are applied to the include itself and not to each task. import_role and include_role follow the same split.

## 57: How do you loop with a condition on each item?

Put when inside the task. Ansible evaluates it for each item, and the variable item is available in the expression.

```yaml
- name: Start only the enabled services
  ansible.builtin.service:
    name: "{{ item.name }}"
    state: started
  loop: "{{ services }}"
  when: item.enabled
```

## 58: How do you control the loop output and the loop variable name?

Use loop_control. label replaces the full item in the output, which keeps secrets out of logs. loop_var renames item, which helps when nested loops or included roles also use item.

```yaml
- name: Create database users
  ansible.builtin.user:
    name: "{{ user.name }}"
  loop: "{{ db_users }}"
  loop_control:
    loop_var: user
    label: "{{ user.name }}"
```

## 59: What is the difference between loop and until?

loop repeats a task once for each item in a list. until repeats a single task until a condition is true, up to a maximum number of retries, with a delay between attempts. Use until with retries and delay to wait for a service or an API to become ready.

```yaml
- name: Wait for the app to answer
  ansible.builtin.uri:
    url: http://app.internal:8080/health
    status_code: 200
  register: health
  until: health.status == 200
  retries: 20
  delay: 5
```

## 60: How do you handle errors in a task without stopping the play?

Use ignore_errors: true to keep going after a failure. Use failed_when to set your own failure rule, such as a specific return code. Use block with rescue when you need to run recovery steps. ignore_errors hides real failures, so prefer failed_when or rescue when you can.

## 61: What does any_errors_fatal do?

any_errors_fatal stops the whole play on every host as soon as one host fails. It is useful for a rolling change where a partial state is dangerous. max_fail_percentage is a related option that stops when a set share of hosts fails.

## 62: What is serial and how does it work?

serial runs the play on a batch of hosts at a time, instead of all hosts at once. It can be a number, a percentage, or a list that sets different batch sizes, for example a canary batch of one host followed by larger batches. Use it for rolling updates behind a load balancer.

```yaml
- name: Rolling update
  hosts: webservers
  serial:
    - 1
    - "25%"
    - "100%"
  tasks:
    - name: Deploy release
      ansible.builtin.command: /opt/app/release.sh
```

## 63: What is the difference between serial and forks?

forks sets how many hosts Ansible works on at the same time for each task, with a default of 5 in the config file. serial splits the play into batches, and each batch runs all of its tasks before the next batch starts. Forks controls parallel connections, and serial controls ordering across hosts.

## 64: What strategies does Ansible have?

The default strategy is linear. Each task runs on all hosts before the next task starts. free lets each host run ahead to the next task without waiting. host_pinned keeps each host on one worker until it finishes the play. debug runs tasks in an interactive debugger. Choose free when hosts are independent and speed matters, and linear when you need all hosts at the same step.

## 65: How do async and poll work?

async lets a task run in the background for up to a set number of seconds. poll controls how often Ansible checks on it. With poll: 0, the task runs in fire-and-forget mode, and you check its result later with async_status. Use async for long-running commands such as a big package upgrade.

```yaml
- name: Run a long upgrade in the background
  ansible.builtin.command: /usr/local/bin/long-upgrade.sh
  async: 1800
  poll: 30
```

## 66: What is delegate_to and when do you use it?

delegate_to runs a task on a different host than the one being configured. A common case is adding a host to a load balancer, or running an API call from the control node. Facts about the original host still apply, unless you set delegate_facts.

```yaml
- name: Remove web1 from the load balancer
  ansible.builtin.uri:
    url: "https://lb.example.com/api/pool/remove"
    method: POST
    body_format: json
    body:
      host: "{{ inventory_hostname }}"
  delegate_to: localhost
```

## 67: What is run_once?

run_once runs a task on only one host in the batch, usually the first. The task runs once, and its result is shared with the other hosts. It is useful for setup steps such as creating a database schema. Combine it with delegate_to to choose which host does the work.

## 68: What is the difference between local_action and delegate_to localhost?

local_action is an old shorthand that runs a task on the control node. It is deprecated in favor of delegate_to: localhost, which is the same thing written in the standard way. New code should use delegate_to.

## 69: How does Ansible connect to a host, and what are the connection options?

By default Ansible uses the ssh connection plugin, which runs the OpenSSH client. You can set the remote user, port, key file and SSH arguments in inventory or in ansible.cfg. Other connection plugins include local for the control node, winrm for Windows, and docker or podman for containers. Set ansible_connection per host or group to switch plugins.

## 70: What is pipelining and why does it help?

Pipelining sends module code to the target over the existing SSH session, instead of writing a temporary file and running it. This cuts round trips and speeds up runs, especially when there are many small tasks. It needs requiretty to be off in sudoers when you use become. Turn it on with pipelining = True in the ssh_connection section of ansible.cfg.

## 71: How do you speed up SSH connections across many runs?

Turn on ControlPersist in the SSH arguments so the SSH connection stays open between tasks and runs. Pipelining and a larger number of forks also help. Fact caching avoids gathering the same facts on every run. Set gathering = smart in the defaults section to skip fact collection when the facts are already cached and the host has not changed.

## 72: What is fact caching?

Fact caching stores gathered facts between runs, in a file, Redis or another backend. The next run reads them instead of running the setup module again. It is configured in ansible.cfg with the fact_caching settings. Facts can go stale, so set a timeout with fact_caching_timeout.

## 73: What is the difference between a role's tasks and a playbook's tasks when using handlers?

Handlers defined in a role run only when a task in that role notifies them, or any task in the play notifies them by name. Handler names are global within a play, so two roles with a handler of the same name can cause the wrong one to run. Use unique handler names, or add a prefix that matches the role name.

## 74: How do you force handlers to run when a task fails?

By default, handlers do not run if a later task fails and the play stops. Use --force-handlers on the command line, or force_handlers: true in the play, so notified handlers still run after a failure. This keeps a service running with a new config when a later step breaks.

## 75: What does meta do in a playbook?

meta tasks control Ansible itself. meta: flush_handlers runs all pending handlers right away. meta: end_play stops the play for the current host. meta: refresh_inventory reloads dynamic inventory, and meta: clear_facts removes cached facts. They are useful for forcing order in an otherwise handler-driven play.

## 76: How do you use the dynamic inventory for a cloud provider?

Use an inventory plugin, such as amazon.aws.aws_ec2, azure.azcollection.azure_rm or a plugin from another cloud collection. The plugin queries the cloud API and builds the host list at run time. Name the file with the plugin's suffix, for example aws_ec2.yml, and set the regions, filters and keyed_groups options in it.

```yaml
plugin: amazon.aws.aws_ec2
regions:
  - us-east-1
keyed_groups:
  - key: tags.Role
    prefix: role
```

## 77: What is the difference between a static and a dynamic inventory?

A static inventory is a file you write by hand, and it changes only when someone edits it. A dynamic inventory is built when Ansible runs, from a cloud API, a CMDB or a plugin. Dynamic inventory keeps the host list current when machines come and go, but it adds an API call on every run and needs credentials.

## 78: How do you pick a host subset that depends on a variable?

Use the group and host patterns in the hosts key, with operators such as : for union, : with & for intersection and ! for exclusion. The --limit flag does the same at run time. You can also use the group_by module to create groups from facts.

## 79: What is group_by and when do you use it?

ansible.builtin.group_by adds the current host to a new group based on a value, such as the OS family or the environment. Later plays can target that group. It is useful when the grouping depends on facts rather than the inventory file.

```yaml
- name: Group hosts by OS family
  ansible.builtin.group_by:
    key: "os_{{ ansible_facts['os_family'] }}"
```

## 80: How do you install roles and collections from a requirements file?

Write a requirements.yml that lists collections and roles with versions, then run ansible-galaxy install -r requirements.yml. Pinning versions keeps runs repeatable across machines and CI.

```yaml
collections:
  - name: community.general
    version: ">=10.0.0"
  - name: ansible.posix
roles:
  - name: geerlingguy.docker
    version: 7.4.1
```

## 81: What is the difference between a collection and a role?

A role is a unit of tasks and files that you apply to hosts. A collection is a package that can hold many roles, plus modules, plugins, filters and docs. Roles inside collections are called by their FQCN, for example community.general.some_role. Collections are the newer and standard way to ship reusable content.

## 82: How do you check the version of a collection that is installed?

Run ansible-galaxy collection list. It prints each collection, its version and the path where it is installed. Use ansible-galaxy collection verify to check installed files against the published checksums.

## 83: What is the difference between a module's options and its return values?

Options are the arguments you pass in the task, and the module docs list them. Return values are the data the module sends back, such as changed, msg, stdout or a result dictionary, and ansible-doc lists them too. Register saves return values in a variable so later tasks can use them.

## 84: How do you call a REST API from a playbook?

Use ansible.builtin.uri. Set url, method, headers and body, and set body_format to json when you send JSON. Use return_content: true to read the response body, and status_code to define which codes count as success.

```yaml
- name: Create a monitoring check
  ansible.builtin.uri:
    url: https://api.example.com/v1/checks
    method: POST
    headers:
      Authorization: "Bearer {{ api_token }}"
    body_format: json
    body:
      name: "web-health"
      interval: 60
    status_code: [200, 201]
    return_content: true
  no_log: true
```

## 85: Why should you use no_log with API calls?

no_log: true stops Ansible from printing the task's arguments and results, which can contain tokens or passwords. Without it, a verbose run prints secrets to the terminal and to any log that captures output. Use it on any task that handles credentials, and check the output afterward.

## 86: How do you handle Jinja2 template errors in playbooks?

Undefined variables raise errors, so use the default filter for optional values, or the is defined test to check first. Use ansible.builtin.assert to check the inputs early and print a clear message. Most template errors come from missing variables or wrong quoting inside when conditions.

```yaml
- name: Check required input
  ansible.builtin.assert:
    that:
      - app_version is defined
      - app_version is match('^[0-9.]+$')
    fail_msg: "app_version must be set to a numeric version"
```

## 87: How do you use the set_fact module?

ansible.builtin.set_fact creates or changes a variable for the rest of the play, for the current host. It is useful for building a value from several facts or from a register result. Set cacheable: true to store it in the fact cache.

## 88: What is the difference between set_fact and register?

register stores the full return value of a task in a new variable. set_fact sets any value you compute, and it can be used at any point. Use register to keep the output of a command, and set_fact to build or rename a value.

## 89: How do you wait for a port or a file in Ansible?

Use ansible.builtin.wait_for with port to wait until a TCP port accepts connections, or with path to wait until a file exists. Set timeout to limit how long it waits. It is more reliable than a fixed pause.

```yaml
- name: Wait for the database port
  ansible.builtin.wait_for:
    host: db.internal
    port: 5432
    timeout: 120
```

## 90: How do you reboot a host safely?

Use ansible.builtin.reboot. It reboots the host, waits for it to come back and then checks that it can run a command. Set reboot_timeout for slow machines. The module handles the wait, so you do not need a separate wait_for step.

## 91: How do you manage systemd services?

Use ansible.builtin.systemd_service, which has a stable name in recent releases. Set name, state (started, stopped, restarted or reloaded), and enabled to control startup. Pair it with a handler when a config change needs a reload.

## 92: How do you manage packages across different Linux distributions?

Use ansible.builtin.package for a common interface, which calls apt, dnf or yum behind the scenes. Use the specific module, such as ansible.builtin.apt, when you need an option that only that package manager has. Check the facts for the OS family first when the package names differ.

## 93: How do you run tests for a role?

Use Molecule. It creates a test instance, applies the role, runs verification and then removes the instance. A scenario defines the driver, such as Docker or Podman, the platforms, the playbook to run and the verifier. Run molecule test for the full cycle, or molecule converge while you develop.

## 94: What does Molecule check that ansible-lint does not?

ansible-lint checks the content without running it, so it finds style and syntax issues. Molecule runs the role on a real or container target and checks the result, including idempotency. It can catch a role that breaks on a second run, which a linter cannot see.

## 95: What is the purpose of the check mode version of a task?

In check mode, modules that support it report the changes they would make and do not change the target. Some modules need check_mode: false in a task so they can still run to gather information, for example a command that reads a state. Plan for check mode when you write custom modules, because every module should say what it would do.

## 96: How does Ansible handle secrets in logs?

Use no_log on sensitive tasks, label loop items so values are not printed, and store secrets in Vault. Ansible also masks variables marked as no_log in its output. Keep the verbosity low on CI runs, and do not print secrets with debug.

## 97: What is the difference between a playbook run that uses -e and one that uses vars_prompt?

-e passes variables on the command line, so they are fixed for the run. vars_prompt asks the user for a value when the play starts. Use vars_prompt for interactive runs and -e or a vars file in automation. Pair vars_prompt with private: true for passwords.

## 98: How do you run the same playbook against several environments?

Use one inventory directory per environment, such as inventories/dev and inventories/prod, each with its own hosts file and group_vars. Pass the inventory with -i. The playbook and roles stay the same, so the only change between environments is the data.

## 99: What does the --start-at-task option do?

--start-at-task begins the run at the first task that matches the given name. It skips earlier tasks, which saves time while you fix a failed task. It does not check whether the earlier tasks have already run, so use it with care.

## 100: How do you make a playbook easy to read for others?

Give every play and task a clear name, use FQCNs, keep roles small and focused, put variables in defaults with comments, and avoid long shell pipelines. Run ansible-lint in CI and pin the collection versions. These steps make a playbook easier to review and safer to change.

# Advanced Questions (101-150)

## 101: How does Ansible execute a module on a remote host?

Ansible builds the module as a Python script with its arguments, then sends it to the target. Over SSH it writes the module to a temporary directory under the remote user's home, runs it with the remote Python interpreter, reads the JSON result from stdout and removes the temporary files. With pipelining, the module is sent over the open SSH session instead of being written to disk. Understanding this flow explains why modules need Python on the target and why a temp directory must be writable.

## 102: What is the role of the connection plugin, the action plugin and the module?

The connection plugin sets up the link to the target, such as SSH or a container exec. The action plugin runs on the control node and prepares the work, for example the template action renders the file locally before it sends it. The module runs on the target and does the actual change. Knowing this split helps when a task behaves differently with delegate_to or with a different connection.

## 103: Why does the template module render on the control node rather than the target?

Rendering on the control node keeps the Jinja2 engine and the variables in one place, and it means the target needs no Jinja2 install. It also lets Ansible compare the rendered content with the target file to decide whether the task has changed. The cost is that large rendered files travel over the network, and any file the template uses must be reachable from the control node.

## 104: How does Ansible decide the order of variable lookups in templates, and why does that matter for performance?

Jinja2 lookups are lazy, so a variable is only evaluated when a task uses it. Expensive lookups, such as a lookup plugin that calls an API, run every time the expression is evaluated, even inside a loop. Store the result once with register or set_fact and reuse it. This avoids repeated API calls and makes runs faster and more predictable.

## 105: What is an execution environment?

An execution environment is a container image that bundles ansible-core, the collections, Python libraries and system tools that a playbook needs. Ansible Automation Platform and AWX run jobs inside execution environments, so every job gets the same, versioned runtime. It replaces the old practice of installing tools on each controller by hand.

## 106: How do you build an execution environment?

Use ansible-builder. Write an execution-environment.yml file that lists the base image, the Galaxy requirements file, the Python requirements and the system packages. Then run ansible-builder build with a tag. The output is a container image you can push to a registry.

```yaml
version: 3
images:
  base_image:
    name: ghcr.io/ansible-community/community-ee-base:latest
dependencies:
  galaxy: requirements.yml
  python: requirements.txt
  system: bindep.txt
```

## 107: What is ansible-navigator for?

ansible-navigator is a text-based tool for running and reviewing playbooks inside execution environments. It lets you pick the image, run a playbook, and browse the results, including the JSON of each task, without installing the content on your laptop. It is the recommended way to test playbooks in the same environment that AAP will use.

## 108: How do you run a playbook in an execution environment with ansible-navigator?

Use ansible-navigator run with the playbook and the image name. Add --mode stdout for plain output, which suits CI. Make sure the image is available locally or pull it from the registry first.

```bash
ansible-navigator run site.yml \
  --execution-environment-image registry.example.com/ee/web:1.2.0 \
  --mode stdout
```

## 109: What is Ansible Automation Platform?

Ansible Automation Platform is Red Hat's supported product for running Ansible at scale. It includes the automation controller, which runs jobs with RBAC, credentials, schedules and workflows, the automation hub for certified and private collections, Event-Driven Ansible for event-driven automation, and the execution environments. AWX is the open source upstream project for the controller. Its code is shared with the platform, but AWX has no commercial support.

## 110: How are credentials handled in the automation controller?

The controller stores credentials, such as SSH keys, cloud keys and API tokens, in an encrypted database. Users never see the secret values after they are saved. Job templates attach credentials at run time, so playbooks do not hold secrets. Teams can share a credential without sharing the secret.

## 111: What is a workflow in the automation controller?

A workflow chains job templates and other workflows into a graph. Each node can run on success, failure or always, so you can build a flow such as deploy, then verify, then roll back on failure. Workflows give a clear record of a multi-step change.

## 112: What is Event-Driven Ansible?

Event-Driven Ansible, or EDA, runs automation in response to events. It watches a source, such as a webhook, a message queue or a monitoring tool, and runs an action when a rule matches. The rules live in rulebooks, and the engine is ansible-rulebook. EDA is useful for self-healing, such as restarting a service when an alert fires.

## 113: What does a rulebook look like?

A rulebook is a YAML file with one or more rulesets. Each ruleset names an event source, and each rule has a condition that matches the event and an action to run. The action can start a job template or run a playbook.

```yaml
- name: Restart on failed health check
  hosts: all
  sources:
    - ansible.eda.webhook:
        host: 0.0.0.0
        port: 5000
  rules:
    - name: Restart the app when the check fails
      condition: event.payload.status == "down"
      action:
        run_job_template:
          name: restart-app
          organization: Default
```

## 114: How does an EDA rule get its event data, and how do you keep it safe?

The source plugin turns the incoming data into an event, and the condition reads the event through the event variable. Validate the source, use a secret for the webhook token, and limit which hosts or job templates a rule can trigger. An event rule that can run any job is a risk, so give the rule's token only the rights it needs.

## 115: How would you use Ansible to provision GPU servers for LLM inference?

The usual approach has four layers. Terraform or a cloud module creates the instance with a GPU type, such as an NVIDIA A10 or H100 on a cloud provider. Ansible then configures the operating system, installs the NVIDIA driver and the CUDA runtime that the inference software needs, and sets up Docker or Python. A final role starts the inference server, such as vLLM, as a systemd service, and a verification task checks it. Keep the driver version pinned, because a driver mismatch is the most common cause of failure on GPU hosts.

## 116: How do you install NVIDIA drivers with Ansible, and why is it tricky?

A driver install needs the kernel headers, the right package for the distribution, and often a reboot. Install the headers and the driver package with ansible.builtin.package or the vendor's repository, then use ansible.builtin.reboot. Check the result with nvidia-smi through a command task that uses changed_when: false. The tricky part is that a kernel update can break the driver module, so pin the kernel or rebuild the module after an update, and test the change on a staging host first.

```yaml
- name: Check the GPU driver is loaded
  ansible.builtin.command: nvidia-smi --query-gpu=name,driver_version --format=csv,noheader
  register: gpu_info
  changed_when: false
  failed_when: gpu_info.rc != 0
```

## 117: How do you deploy vLLM with Ansible?

Create a Python virtual environment, install vllm into it with ansible.builtin.pip, and write a systemd unit that runs vllm serve with the model name, the port and the GPU options. vLLM exposes an OpenAI-compatible HTTP API, so clients can use the same request format as the OpenAI API. Wait for the port with wait_for, then send a test request with uri. Keep model weights on a path that the service user can read, and set the tensor parallel size to match the GPU count.

## 118: How do you deploy Ollama with Ansible?

Ollama has an install script and a service that listens on port 11434. A common playbook downloads the installer with a checksum, runs it with the shell or command module under creates so it runs once, and manages the service with ansible.builtin.systemd_service. To load a model, run ollama pull with creates or check the list of models first, so it does not download again on every run. Set OLLAMA_HOST in a drop-in file when the server must listen on a private interface.

## 119: How do you call an LLM API from a playbook with the uri module?

Use ansible.builtin.uri with the chat endpoint of the provider, the bearer token in a header, and a JSON body. Set body_format to json and status_code to the expected code. Register the result and read the text with a filter such as json_query or by indexing the response. Use no_log so the prompt and the key do not appear in the output. This is useful for generating a config from a model or for summarizing a run, but the output needs a check before a playbook acts on it.

```yaml
- name: Ask the model for a summary
  ansible.builtin.uri:
    url: "{{ llm_base_url }}/v1/chat/completions"
    method: POST
    headers:
      Authorization: "Bearer {{ llm_api_key }}"
    body_format: json
    body:
      model: "{{ llm_model }}"
      messages:
        - role: user
          content: "Summarize this deploy log: {{ deploy_log }}"
    status_code: 200
    return_content: true
  register: summary_reply
  no_log: true
```

## 120: How do you keep AI-generated playbook changes safe?

Treat generated content as a draft. Run ansible-lint and a syntax check, then run the playbook in check mode with --diff against a staging inventory. Require a pull request review, and run Molecule tests for any role that changed. Pin the collection versions the generated code uses, because a model may suggest a module or option that does not exist in the version you run. Ansible Lightspeed output in particular should be checked against ansible-doc before it is merged.

## 121: How do you manage LLM API keys with Vault?

Store each key in an encrypted Vault file, or pull it from an external secret manager with a lookup or a credential in the automation controller. Use encrypt_string for a single key in a vars file, and keep the vault password in the controller's credential store, not in a repository. Rotate the key by changing the encrypted value and running the playbook again. Never print the key, and never pass it as a -e argument that appears in shell history or process lists.

## 122: Does Ansible Lightspeed help write playbooks with AI?

Yes. Red Hat Ansible Lightspeed with IBM watsonx Code Assistant generates Ansible content from a natural language prompt. It runs as a service and is used through the VS Code extension and related tools, and it can be deployed in the cloud or on premises. Its generated code should be reviewed like any other code. The Ansible Lightspeed VS Code extension gained bring-your-own-LLM support in December 2025, so teams can connect their own model. Feature names and packaging change between releases, so check the release notes for the version you run.

## 123: What is the automation intelligent assistant in Ansible Automation Platform?

It is the assistant that was called the Ansible Lightspeed intelligent assistant before Ansible Automation Platform 2.7. It answers questions about the platform for troubleshooting, onboarding and daily management. It uses a retrieval pipeline over Red Hat documentation, and AAP 2.7 lets organizations add their own material to that pipeline. The assistant is for the platform itself, not a code generator for playbooks.

## 124: What is the Ansible Automation Platform MCP server?

It is a bridge that exposes the AAP API through the Model Context Protocol, so AI agents can query jobs, gather facts and launch workflows. It is available for AAP 2.6 and 2.7 and is a Technology Preview, so Red Hat does not give it production support. The image must match the AAP version, because some APIs changed between releases. Use it in a lab or pilot, and put strict access controls on any agent that can launch jobs.

## 125: Is there an Ansible MCP tool for working on playbooks?

Yes, there are several. The Ansible development tools provide an MCP server that wraps the development CLI, so an AI editor can run lint and related checks. A separate ansible.mcp collection has modules that let a playbook talk to MCP servers. These are different products from the AAP MCP server, so check which one fits the task before you install it.

## 126: How does Ansible compare with Terraform?

Terraform is built for provisioning. It manages the lifecycle of cloud resources, keeps a state file that maps code to real objects, and plans changes before it applies them. Ansible is built for configuration. It changes what runs inside a machine, such as packages, files and services. Ansible has no state file, so its idempotency depends on the modules and on the task logic. Many teams use Terraform to create the machines and Ansible to configure them.

## 127: How does Ansible compare with Chef and Puppet?

Chef and Puppet usually use an agent that runs on each node and pulls its desired state from a server on a schedule. Ansible is agentless by default and pushes changes over SSH or WinRM from the control node. Chef uses Ruby recipes and Puppet uses its own declarative language, while Ansible uses YAML playbooks. Ansible can also pull, with ansible-pull, which runs a playbook from a Git repository on the node itself, so it can match the pull model when that is needed.

## 128: What are the trade-offs of an agentless model?

Agentless tools need no daemon on each host, which means less to patch and fewer open ports. The control node does the work, so it must reach every host, and large fleets need more forks, connection tuning or execution nodes. Drift is not corrected continuously, because the play runs only when someone starts it. A scheduled job or an EDA rule can close that gap.

## 129: How do you write a custom module?

A module is a Python file in a library directory, or in a collection's plugins/modules folder. It defines an argument spec, creates an AnsibleModule object, does the work, and returns JSON with changed and any other data. Module code must be idempotent and should support check mode with module.check_mode.

```python
from ansible.module_utils.basic import AnsibleModule


def main():
    module = AnsibleModule(
        argument_spec=dict(
            path=dict(type="path", required=True),
            content=dict(type="str", required=True),
        ),
        supports_check_mode=True,
    )
    path = module.params["path"]
    content = module.params["content"]
    try:
        with open(path) as fh:
            current = fh.read()
    except FileNotFoundError:
        current = None

    changed = current != content
    if changed and not module.check_mode:
        with open(path, "w") as fh:
            fh.write(content)
    module.exit_json(changed=changed, path=path)


if __name__ == "__main__":
    main()
```

## 130: What is the difference between a module and an action plugin?

A module runs on the target and does the work there. An action plugin runs on the control node, and it can run a module, change its arguments or do work that does not need a target. Templates, copies and fetches are action plugins that prepare files on the control node before a module runs. Write an action plugin when the logic belongs on the control node or must change how another module is called.

## 131: What other plugin types can you write?

Ansible has filter plugins, which add Jinja2 filters, and test plugins, which add tests you can use after is, such as a version comparison. It has lookup plugins, which read data from a source during evaluation, and callback plugins, which change how output is shown or sent to other systems. Inventory plugins build the host list, and connection plugins set up the link to hosts. Each type lives in a known folder in a collection, and ansible-doc can list them.

## 132: How do you test a collection?

Use ansible-test. It runs sanity tests that check the code against Ansible's rules, unit tests with pytest for Python logic, and integration tests that run modules against a real or container target. Put the tests in the collection's tests folder, and run them in CI on each supported ansible-core version. The matrix of versions matters, because a collection can break on a new core release.

## 133: How do you publish and sign a collection?

Build the archive with ansible-galaxy collection build, then publish it with ansible-galaxy collection publish to Galaxy or Automation Hub. Sign the collection so users can verify it, and keep the version in galaxy.yml under control with a release process. Publish to a private hub when the content is internal.

## 134: What is an ansible-lint profile and why use one?

ansible-lint has profiles that set how strict the checks are. A basic profile catches syntax and style problems, and stricter profiles check for production practices such as FQCNs, file modes and risky shell use. Start with a profile that matches your current code, fix the findings, and then raise the bar over time. Use the skip list only with a reason written next to each entry.

## 135: What is the difference between an unreachable host and a failed task?

An unreachable host is one that Ansible could not connect to, so no task ran there, and the host shows as unreachable in the recap. A failed task means the host was reached and the task errored. The distinction matters for retries and reporting, because an unreachable host needs a network or credential check, while a failed task needs a fix in the content or the target state.

## 136: How do you scale Ansible to thousands of hosts?

Use forks and the free strategy to raise parallelism, and serial batches for risky changes. Turn on pipelining and connection reuse, and cache facts or turn off gathering where you do not need them. In AAP, add execution nodes through automation mesh, so work runs close to the hosts across sites. Split inventories by region or team, and keep playbooks small so each run does only what is needed.

## 137: What is automation mesh?

Automation mesh is the topology used by Ansible Automation Platform to spread work across execution nodes and hop nodes. Control nodes send jobs to execution nodes, which run the playbooks close to the target hosts, and hop nodes relay the traffic through firewalls. It lets one controller manage hosts across networks without opening every path from the central server.

## 138: How do you keep the automation controller's own database and config safe?

Back up the controller's database and its secret key with the platform's backup tooling on a schedule. The secret key is needed to decrypt stored credentials, so losing it means losing the credentials. Restore into a test instance first, and keep the backups encrypted and in a separate location.

## 139: What is least privilege in an Ansible setup?

Give each job template only the credentials it needs, and use a dedicated service account on each host with sudo rules limited to the commands it runs. Avoid running everything as root, and do not give the controller admin rights on every host. Use RBAC in the controller so teams can run only their job templates.

## 140: What are the security risks in playbooks?

Common risks include secrets in plain text, shell commands built from untrusted input, and tasks that disable TLS checks. Another risk is a collection or role from an untrusted source, which runs code with the privileges of the job. Review third-party content, pin versions, validate input with assert, and avoid validate_certs: false in production.

## 141: How do you handle an unsafe shell command with untrusted input?

Pass the input as an argument to command, not into a shell string, so it is not interpreted by the shell. If you must use shell, quote the value with the quote filter, and validate the input with a regex before it is used. Avoid building commands from variables that a user can set through a survey in the controller.

## 142: How do you manage drift in an Ansible-managed fleet?

Run the playbook in check mode on a schedule and send the result to a report, such as the controller's job history. A job with a changed count above zero shows drift. Some teams use an EDA rule to run the fix when a monitoring event shows a change. Fix the drift by changing the playbook or the host, and do not leave it as a manual exception.

## 143: How do you run an Ansible job from a CI pipeline?

Install a pinned ansible-core and collections in the pipeline image, or run the job in an execution environment. Load the inventory and the Vault password from the pipeline's secret store, then run ansible-lint, a syntax check and a check-mode run before the real run. Keep the real run behind an approval step, and store the output as a build artifact.

## 144: What is the difference between the --syntax-check flag and --list-tasks?

--syntax-check parses the playbook and reports syntax errors, without connecting to any host. --list-tasks prints the tasks each play will run, with tags, so you can see the scope. Both are fast and help in CI before a real run. --list-hosts shows the hosts each play would target.

## 145: How do you debug a failing playbook efficiently?

Add -v or -vvv to see module arguments and return values, run the failing task alone with tags or --start-at-task, and use debug to print variables. Run in check mode to see the planned change, and use ansible-navigator to inspect the task JSON. Fix the first failure in the output, not the last one, because later failures often follow from it.

## 146: How do you test a playbook without touching real servers?

Run it against a container or VM target with Molecule, or use a local inventory pointing at test containers. Use check mode for a dry run, and mock external APIs with a stub server for the uri tasks. A test environment with the same OS and package versions gives the most useful results.

## 147: What is the role of the Ansible Galaxy and Automation Hub sources?

Galaxy hosts community roles and collections that anyone can publish. Automation Hub is Red Hat's source of certified and validated collections for supported content, and it can also host private collections for a company. Configure the sources in ansible.cfg or in the requirements setup, and set the priority so the trusted source wins when the same name appears in two places.

## 148: What are some pitfalls with Jinja2 in Ansible?

Quoting is a common source of bugs, because a value like yes or on can be read as a boolean in YAML. Expressions in when do not need braces, but a value inside a string does. Filters on undefined variables raise errors, and the default filter only works on undefined values and not on empty strings unless you set the second argument to true.

## 149: How do you handle a task that must run only once per change window?

Use a flag fact or a marker file on the host, checked with stat and when, so the task skips on later runs. For a cluster-wide step, use run_once on one host and record the result in a shared place such as a database row. Document the marker so operators know how to reset it.

## 150: How would you design an Ansible system that uses AI to respond to incidents?

Start with a monitoring tool that sends alerts to EDA as events. A rulebook matches known-safe alerts, such as a stuck service, and runs a job template with fixed steps. Alerts that do not match a rule go to an LLM through a uri task that asks for a summary and a suggested cause, with the reply stored and sent to a human. The model never runs changes on its own. Credentials live in Vault or the controller, every AI step is logged, and the playbooks stay under review and testing. This design gives fast responses to known problems and keeps people in control of anything new.
