# [Ansible role dovecot](#ansible-role-dovecot)

Install and configure dovecot on your system.

|GitHub|GitLab|Downloads|Version|
|------|------|---------|-------|
|[![github](https://github.com/robertdebock/ansible-role-dovecot/workflows/Ansible%20Molecule/badge.svg)](https://github.com/robertdebock/ansible-role-dovecot/actions)|[![gitlab](https://gitlab.com/robertdebock-iac/ansible-role-dovecot/badges/master/pipeline.svg)](https://gitlab.com/robertdebock-iac/ansible-role-dovecot)|[![downloads](https://img.shields.io/ansible/role/d/robertdebock/dovecot)](https://galaxy.ansible.com/robertdebock/dovecot)|[![Version](https://img.shields.io/github/release/robertdebock/ansible-role-dovecot.svg)](https://github.com/robertdebock/ansible-role-dovecot/releases/)|

## [Example Playbook](#example-playbook)

This example is taken from [`molecule/default/converge.yml`](https://github.com/robertdebock/ansible-role-dovecot/blob/master/molecule/default/converge.yml) and is tested on each push, pull request and release.

```yaml
---
- name: Converge
  hosts: all
  become: true
  gather_facts: true

  roles:
    - role: robertdebock.dovecot
```

The machine needs to be prepared. In CI this is done using [`molecule/default/prepare.yml`](https://github.com/robertdebock/ansible-role-dovecot/blob/master/molecule/default/prepare.yml):

```yaml
---
- name: Prepare
  hosts: all
  become: true
  gather_facts: false

  roles:
    - role: robertdebock.bootstrap
```

Also see a [full explanation and example](https://robertdebock.nl/how-to-use-these-roles.html) on how to use these roles.

## [Role Variables](#role-variables)

The default values for the variables are set in [`defaults/main.yml`](https://github.com/robertdebock/ansible-role-dovecot/blob/master/defaults/main.yml):

```yaml
---
# defaults file for dovecot

# Set the location for the mailbox.
dovecot_mailbox_location: "mbox:~/mail:INBOX=/var/spool/mail/%u"

# Dovecot 2.4 (Debian 13, Ubuntu 26.04) does not know `mail_location`, it uses these three
# settings instead. `dovecot_mailbox_location` is ignored there.
# The type of mailbox storage.
dovecot_mail_driver: mbox

# The directory where mailboxes are stored.
dovecot_mail_path: "~/mail"

# The location of the INBOX.
dovecot_mail_inbox_path: "/var/spool/mail/%{user}"

# Grant access to these supplementary groups for mail processes.
dovecot_mail_access_groups: mail
```

## [Requirements](#requirements)

- pip packages listed in [requirements.txt](https://github.com/robertdebock/ansible-role-dovecot/blob/master/requirements.txt).

## [State of used roles](#state-of-used-roles)

The following roles are used to prepare a system. You can prepare your system in another way.

| Requirement | GitHub | GitLab |
|-------------|--------|--------|
|[robertdebock.bootstrap](https://galaxy.ansible.com/robertdebock/bootstrap)|[![Build Status GitHub](https://github.com/robertdebock/ansible-role-bootstrap/workflows/Ansible%20Molecule/badge.svg)](https://github.com/robertdebock/ansible-role-bootstrap/actions)|[![Build Status GitLab](https://gitlab.com/robertdebock-iac/ansible-role-bootstrap/badges/master/pipeline.svg)](https://gitlab.com/robertdebock-iac/ansible-role-bootstrap)|

## [Context](#context)

This role is part of many compatible roles. Have a look at [the documentation of these roles](https://robertdebock.nl/) for further information.

Here is an overview of related roles:
![dependencies](https://raw.githubusercontent.com/robertdebock/ansible-role-dovecot/png/requirements.png "Dependencies")

## [Compatibility](#compatibility)

This role has been tested on these [container images](https://hub.docker.com/u/robertdebock):

|container|tags|
|---------|----|
|[Alpine](https://hub.docker.com/r/robertdebock/alpine)|all|
|[EL](https://hub.docker.com/r/robertdebock/enterpriselinux)|all|
|[Debian](https://hub.docker.com/r/robertdebock/debian)|all|
|[Fedora](https://hub.docker.com/r/robertdebock/fedora)|all|
|[Ubuntu](https://hub.docker.com/r/robertdebock/ubuntu)|all|
|[opensuse](https://hub.docker.com/r/robertdebock/opensuse)|all|
|[ArchLinux](https://hub.docker.com/r/robertdebock/archlinux)|all|

The minimum version of Ansible (ansible-core) required is 2.20, tests are done with the latest release of ansible-core.

If you find issues, please register them on [GitHub](https://github.com/robertdebock/ansible-role-dovecot/issues).

## [License](#license)

[Apache-2.0](https://github.com/robertdebock/ansible-role-dovecot/blob/master/LICENSE).

## [Author Information](#author-information)

[robertdebock](https://robertdebock.nl/)

Please consider [sponsoring me](https://github.com/sponsors/robertdebock).
