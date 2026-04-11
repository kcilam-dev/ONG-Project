# Règles Firewall pfSense — ONG Zero Trust

## Plan des VLANs

| VLAN | Contenu | Subnet |
|------|---------|--------|
| 10 | Wazuh | 192.168.10.0/24 |
| 20 | MySQL + Nextcloud | 192.168.20.0/24 |
| 30 | Active Directory | 192.168.30.0/24 |
| 40 | DMZ / Nginx | 192.168.40.0/24 |
| 50 | Postes admin | 192.168.50.0/24 |

## Règles inter-VLAN

| # | Source | Destination | Port | Action | Justification |
|---|--------|------------|------|--------|---------------|
| 1 | VLAN 40 Nginx | VLAN 10 Wazuh | 1514/1515 | ✅ Allow | Logs + enrôlement |
| 2 | VLAN 20 Nextcloud/MySQL | VLAN 10 Wazuh | 1514/1515 | ✅ Allow | Logs + enrôlement |
| 3 | VLAN 30 AD | VLAN 10 Wazuh | 1514/1515 | ✅ Allow | Logs + enrôlement |
| 4 | VLAN 20 Nextcloud | VLAN 30 AD | 636 | ✅ Allow | Auth LDAPS chiffrée |
| 5 | VLAN 40 Nginx | VLAN 20 MySQL | 3306 | ✅ Allow | Accès BDD |
| 6 | VLAN 50 Admin | Tous serveurs | 22 | ✅ Allow | SSH admin uniquement |
| 7 | Tous serveurs | VLAN 50 Admin | 22 | ❌ Deny | Serveurs n'initient rien |
| 8 | Tous VLANs | Internet | 80/443 | ✅ Allow | Mises à jour |
| 9 | VLAN 40 DMZ | VLAN 30 AD | Tout | ❌ Deny | DMZ isolée de l'AD |
| 10 | Tout | Tout | Tout | ❌ Deny | Règle par défaut |

> ⚠️ La règle 10 doit toujours être la dernière dans pfSense.
