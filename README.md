# Ansible Infrastructure Automation Lab

Automates the setup of a web server and a database server on Rocky Linux 10 using Ansible, run from a RHEL 10 control node. Everything runs in VirtualBox on a single PC.

## Architecture

```
            Host-only / bridged LAN
  +-------------------+  SSH   +-------------------+
  | control (RHEL 10) | -----> | node1 (Rocky 10)  |  web: Nginx
  | Ansible control   |        | 192.168.1.202     |
  +-------------------+        +---------+---------+
           |                             |  TCP 3306 (node1 only)
           |  SSH                        v
           +--------------------> +-------------------+
                                  | node2 (Rocky 10)  |  db: MariaDB
                                  | 192.168.1.203     |
                                  +-------------------+
```

| Host | Role | Services |
|------|------|----------|
| control | Ansible control node | ansible-core, git |
| node1 | Web server (`[web]`) | Nginx, firewalld (HTTP) |
| node2 | Database server (`[db]`) | MariaDB, firewalld (3306 from node1 only) |

## Project structure

```
ansible-lab/
├── ansible.cfg            # default settings (inventory, remote user, become)
├── inventory.ini          # hosts and groups
├── site.yml               # builds web and database servers
├── cleanup.yml            # tears down what site.yml configured
├── mkdir.yml              # small demo: creates /directory on all nodes
└── group_vars/
    └── db/
        └── vault.yml      # encrypted with Ansible Vault (db_password)
```

## Requirements

- Control node: RHEL 10 (or any RHEL-family system) with `ansible-core` and `git`
- Managed nodes: Rocky Linux 10 with SSH and Python 3
- Collections: `ansible.posix` (firewalld) and `community.mysql` (MariaDB users and databases)

```bash
ansible-galaxy collection install ansible.posix "community.mysql:<4.0.0"
```

## Setup

1. **SSH key login** from control to each node:
   ```bash
   ssh-keygen -t ed25519
   ssh-copy-id ansible@192.168.1.202
   ssh-copy-id ansible@192.168.1.203
   ```
2. **Passwordless sudo** on the nodes (lab use only):
   ```bash
   echo "ansible ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/ansible
   ```
3. **Inventory** (`inventory.ini`):
   ```ini
   [web]
   node1 ansible_host=192.168.1.202

   [db]
   node2 ansible_host=192.168.1.203
   ```
4. **Vault password** for the database user:
   ```bash
   ansible-vault create group_vars/db/vault.yml
   # contents:
   # db_password: "YourStrongPassword"
   ```
5. **Test connectivity:**
   ```bash
   ansible all -m ping
   ```

## Usage

Build both servers:
```bash
ansible-playbook site.yml --ask-vault-pass
```

Check the web server:
```bash
curl http://192.168.1.202
```

Check idempotency. A second run should report `changed=0`:
```bash
ansible-playbook site.yml --ask-vault-pass
```

Tear everything down. This backs up `appdb` first, and it only runs when you confirm:
```bash
ansible-playbook cleanup.yml -e confirm=yes --ask-vault-pass
```

## What the playbook does

- **All hosts:** installs `vim-enhanced`, `firewalld` and `chrony`, and starts `firewalld` and `chronyd`.
- **web (node1):** installs Nginx, deploys a test page showing the hostname, enables Nginx and opens HTTP in firewalld.
- **db (node2):** installs MariaDB, creates the `appdb` database and the `appuser` account, and allows that account to connect only from node1. Port 3306 is opened in firewalld for node1 only.

## Verification

- `ansible all -m ping` returns `pong` from both nodes.
- `curl http://192.168.1.202` returns the Ansible-deployed page.
- A second run of `site.yml` reports `changed=0`.
- From node1, `mariadb -h 192.168.1.203 -u appuser -p appdb` connects.
- From any other host, the database port is refused.

## Problems I solved

- **Boot loop in VirtualBox:** the VM restarted repeatedly during install. I traced it in the VBox log and recreated the VM without Unattended Installation.
- **Undefined variable `db_password`:** the `mysql_user` task failed because the variable was missing. I fixed it by placing the Vault file at `group_vars/db/` so the folder name matches the `[db]` group.
- **Hidden errors with `no_log: true`:** the password task failed with a censored message. I temporarily set `no_log: false` to see the error, then turned it back on.

## Screenshots

<!-- Add screenshots here, for example: -->
<!-- ![ping](docs/ping.png) -->
<!-- ![playbook recap](docs/recap.png) -->
<!-- ![nginx page](docs/nginx.png) -->

## Possible next steps

- Split the playbook into roles (`common`, `web`, `db`) with templates and handlers.
- Add SSH hardening and keep SELinux enforcing.
- Connect the web page to the database with a small application.
- Automate database backups and test a restore.
- Add Prometheus and Grafana monitoring, deployed with Ansible.

## Lessons learned

- Ansible describes the desired end state, so repeated runs change nothing.
- Secrets belong in Ansible Vault, never in plain text in Git.
- Variable names and folder names must match group names exactly.
