
# Linux Server Implementation

## 1. User and Group Management

Created department groups:

- itteam
- hrteam
- financeteam

Created users:

- ituser
- hruser
- financeuser

## 2. Directory Permissions

Created:

- /srv/company/IT
- /srv/company/HR
- /srv/company/Finance

Configured ownership and permissions using:

- chown
- chmod
- group permissions

Tested access restrictions between departments.

## 3. Apache Web Server

Installed Apache using DNF.

Started and enabled the httpd service.

Created a custom company webpage.

Tested using curl http://localhost.

## 4. SSH Server

Installed and enabled OpenSSH Server.

Tested local SSH connectivity.

## 5. Firewall

Configured firewalld.

Allowed HTTP and SSH services.
