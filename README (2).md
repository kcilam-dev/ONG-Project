# 🛡️ ONG Zero Trust — Infrastructure GNS3

## 📋 Informations du projet

| Champ | Valeur |
|---|---|
| **Projet** | ONG Zero Trust |
| **Domaine** | zerotrust.local |
| **Outil** | GNS3 (serveur Jedha) |

---

## 🗺️ Plan réseau — Architecture 5 VLANs

| VLAN | Réseau | Serveur | IP |
|---|---|---|---|
| VLAN 10 | 192.168.10.0/24 | Wazuh Manager | 192.168.10.10 |
| VLAN 20 | 192.168.20.0/24 | MySQL + Nextcloud | 192.168.20.10 |
| VLAN 30 | 192.168.30.0/24 | Active Directory | 192.168.30.10 |
| VLAN 40 | 192.168.40.0/24 | DMZ / Nginx | 192.168.40.10 |
| VLAN 50 | 192.168.50.0/24 | Postes Admin | 192.168.50.x |
| LAN | 192.168.1.0/24 | pfSense (gateway) | 192.168.1.1 |

> ⚠️ VLAN 40 et VLAN 50 à créer lundi au démarrage du lab.

---

## 🚀 Étapes pour importer le projet

### Étape 1 — Importer le projet GNS3

1. Connecte-toi au serveur GNS3 de Jedha
2. Dans GNS3 → **File → Import portable project**
3. Sélectionne le fichier `ong Zero trust.gns3project`
4. Clique **OK** et attends le chargement

---

### Étape 2 — Démarrer les VMs dans le bon ordre

⚠️ **L'ordre est important !**

1. Démarre **pfSense** en premier → attends 2-3 minutes
2. Démarre **Wazuh-manager**
3. Démarre **Web-cloud** (Nginx — VLAN 40)
4. Démarre **AD-Server**
5. Démarre **webterm-1**

---

### Étape 3 — Configurer le webterm

Le webterm nécessite une configuration manuelle à chaque démarrage.

**Ouvre la console du webterm** puis tape :

```bash
ip addr add 192.168.10.50/24 dev eth0
ip route add default via 192.168.10.1
```

**Vérification :**
```bash
ip a   # Tu dois voir 192.168.10.50 sur eth0
```

> ⚠️ Le clavier du webterm est en **QWERTY** — utilise `;` pour taper un `.`

---

### Étape 4 — Accéder à l'interface pfSense

Dans Firefox du webterm :
```
http://192.168.1.1
```

**Identifiants pfSense :**
```
Username : admin
Password : (mot de passe communiqué par le chef de projet)
```

---

### Étape 5 — Vérifier les VMs Debian

**Connexion aux Debian :**
```
login    : debian
password : debian
```

**Vérifier l'IP de Wazuh-manager :**
```bash
ip a   # Tu dois voir 192.168.10.10/24 sur ens4
```

Si l'IP n'est pas là :
```bash
sudo nano /etc/network/interfaces
```
Ajouter :
```
auto ens4
iface ens4 inet static
    address 192.168.10.10
    netmask 255.255.255.0
    gateway 192.168.10.1
```
Puis :
```bash
sudo systemctl restart networking
```

---

## 🔧 Répartition des tâches

| Membre | Responsabilité |
|---|---|
| **Membre 1** | Wazuh Manager + Sécurité (UFW/Fail2ban) |
| **Collègue 2** | Active Directory (Samba AD) + Nextcloud |
| **Collègue 3** | Serveur Web Nginx (VLAN 40 DMZ) + MySQL |

---

## 📁 Documentation

| Fichier | Contenu |
|---|---|
| `docs/firewall-rules.md` | Règles pfSense inter-VLAN |
| `docs/hardening-ufw.md` | Règles UFW par machine |
| `docs/hardening-network.md` | Protection ARP et VLAN Hopping |
| `docs/pentest-checklist.md` | Checklist de sécurité |

---

## 📌 Identifiants par défaut

| Service | Login | Mot de passe |
|---|---|---|
| Debian VMs | debian | debian |
| pfSense | admin | *(voir chef de projet)* |
| Windows Server | Administrator | *(voir chef de projet)* |

---

## ❓ En cas de problème

1. Vérifie que pfSense est bien démarré avant les autres VMs
2. Vérifie que le Switch1 est configuré (ports trunk/access)
3. Consulte le guide PDF `Guide_GNS3_Lundi.pdf` pour les étapes détaillées
4. Contacte l'équipe sur le groupe de projet

---

*Projet réalisé dans le cadre du bootcamp Jedha — RNCP Niveau 6*
