# Changelog of ansible-sshd

## v1.1.1 / 2025-10-05

- Improved task conditions for TOTP authentication to ensure proper definition checks.
- Updated SSH daemon template to support custom configuration lines.

## v1.1.0 / 2025-08-07

* Moved service facts gathering and SSH service name determination to tasks.
* Updated service restart logic to use dynamic service name.
* Changed package removal task to use the generic package module.

## v1.0.0 / 2025-06-21

* First Commit
