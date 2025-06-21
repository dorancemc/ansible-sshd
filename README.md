ansible-sshd
===============

Role to deploy sshd configuration

Requirements
------------

None

Role Variables
--------------

Check the path defaults/main 

Dependencies
------------

None

Example Playbook
----------------

```yaml
- hosts: servers
    roles:
        - { role: sshd }
```

License
-------

Apache-2.0

Author Information
------------------

Dorance Martinez dorancemc@gmail.com

[![Validate Ansible Role](https://github.com/dorancemc/ansible-sshd/actions/workflows/validate.yml/badge.svg)](https://github.com/dorancemc/ansible-sshd/actions/workflows/validate.yml)
