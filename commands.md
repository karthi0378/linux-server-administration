# Linux Administration Commands

## System Information
hostnamectl
cat /etc/os-release
df -h
ip addr

## User Management
sudo groupadd itteam
sudo useradd -m -G itteam ituser
id ituser

## Permissions
sudo chown root:itteam /srv/company/IT
sudo chmod 2770 /srv/company/IT

## Apache
sudo systemctl enable --now httpd
sudo systemctl status httpd

## SSH
sudo systemctl enable --now sshd
sudo systemctl status sshd

## Firewall
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
