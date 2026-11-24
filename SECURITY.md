# Security Policy

## Supported versions

Security fixes are provided for the latest stable Tunnelde release and the current `dev` branch.
Older releases may be asked to upgrade before a fix is assessed.

## Reporting a vulnerability

Please report suspected vulnerabilities privately through
[GitHub Security Advisories](https://github.com/TunneldeDev/Tunnelde/security/advisories/new).
Do not open a public issue, discussion or pull request containing exploit details.

Include the affected version or commit, platform, reproduction steps and impact. If the issue
affects a plugin or the Hub registry, identify the repository and package version as well.

Maintainers will acknowledge the report, investigate it and coordinate disclosure after a fix is
available. Please allow reasonable time for remediation before publishing details.

## Scope notes

Executable plugins run with the permissions of the local user. Plugin API permissions are not an
operating-system sandbox. Vulnerabilities in third-party plugins should be reported to their
maintainers and to TunneldeDev if the Hub catalogue needs an emergency review.
