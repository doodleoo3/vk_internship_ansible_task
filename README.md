# vk_internship_ansible_task

## Prerequisites

- Ansible >= 2.15 on the control node.
- Target hosts: RHEL-family 8/9 (Rocky, Alma, RHEL), reachable by SSH with `sudo` privileges.
- Update [inventory/hosts.yml](inventory/hosts.yml) with your host IPs, SSH user, and private key path.

## Install dependencies

```bash
ansible-galaxy install -r requirements.yaml
```

## Run

```bash
# full run
ansible-playbook site.yml

# dry-run with diff
ansible-playbook site.yml --check --diff

# scope to one service
ansible-playbook site.yml --tags chrony
ansible-playbook site.yml --tags nginx
ansible-playbook site.yml --tags postgresql
```
