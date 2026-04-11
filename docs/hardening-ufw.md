# Hardening UFW — ONG Zero Trust

## Wazuh (VLAN 10 — 192.168.10.10)

```bash
sudo ufw default deny incoming
sudo ufw default deny outgoing

# Recevoir logs de tous les VLANs
sudo ufw allow from 192.168.20.0/24 to any port 1514
sudo ufw allow from 192.168.20.0/24 to any port 1515
sudo ufw allow from 192.168.30.0/24 to any port 1514
sudo ufw allow from 192.168.30.0/24 to any port 1515
sudo ufw allow from 192.168.40.0/24 to any port 1514
sudo ufw allow from 192.168.40.0/24 to any port 1515

# SSH admin uniquement
sudo ufw allow from 192.168.50.0/24 to any port 22

# Mises à jour
sudo ufw allow out to any port 80
sudo ufw allow out to any port 443

sudo ufw enable
```

## Nginx (VLAN 40 — DMZ)

```bash
sudo ufw default deny incoming
sudo ufw default deny outgoing

# Accès web depuis Internet
sudo ufw allow from any to any port 80
sudo ufw allow from any to any port 443

# Logs vers Wazuh
sudo ufw allow out to 192.168.10.0/24 port 1514
sudo ufw allow out to 192.168.10.0/24 port 1515

# Accès MySQL
sudo ufw allow out to 192.168.20.0/24 port 3306

# SSH admin uniquement
sudo ufw allow from 192.168.50.0/24 to any port 22

# Mises à jour
sudo ufw allow out to any port 443

sudo ufw enable
```

## Nextcloud/MySQL (VLAN 20)

```bash
sudo ufw default deny incoming
sudo ufw default deny outgoing

# MySQL reçoit depuis Nginx
sudo ufw allow from 192.168.40.0/24 to any port 3306

# Nextcloud → AD (LDAPS)
sudo ufw allow out to 192.168.30.0/24 port 636

# Logs vers Wazuh
sudo ufw allow out to 192.168.10.0/24 port 1514
sudo ufw allow out to 192.168.10.0/24 port 1515

# SSH admin uniquement
sudo ufw allow from 192.168.50.0/24 to any port 22

# Mises à jour
sudo ufw allow out to any port 80
sudo ufw allow out to any port 443

sudo ufw enable
```

## Active Directory (VLAN 30)

```bash
sudo ufw default deny incoming
sudo ufw default deny outgoing

# Recevoir LDAPS depuis Nextcloud
sudo ufw allow from 192.168.20.0/24 to any port 636

# Logs vers Wazuh
sudo ufw allow out to 192.168.10.0/24 port 1514
sudo ufw allow out to 192.168.10.0/24 port 1515

# SSH admin uniquement
sudo ufw allow from 192.168.50.0/24 to any port 22

# Mises à jour
sudo ufw allow out to any port 80
sudo ufw allow out to any port 443

sudo ufw enable
```

## Hardening SSH (toutes les machines Debian)

```bash
# Dans /etc/ssh/sshd_config
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
DebianBanner no
```

## Fail2ban (toutes les machines Debian)

```bash
# Installation
sudo apt install fail2ban

# /etc/fail2ban/jail.local
[sshd]
enabled = true
maxretry = 3
bantime = 3600
findtime = 600
```

> ⚠️ Appliquer ces règles depuis le VLAN 50 uniquement.
> ⚠️ Toujours vérifier la connectivité SSH avant d'activer UFW.
