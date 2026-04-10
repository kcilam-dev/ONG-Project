# 🛡️ ONG Zero Trust — Infrastructure GNS3
## 📥 Télécharger le projet GNS3
##👉 [Télécharger https://drive.google.com/file/d/1RApuqItPHfHenVMfqG1mOmAlDbQCHd7I/view?usp=sharing]

## 📋 Informations du projet

| Champ | Valeur |
|---|---|
| **Projet** | ONG Zero Trust |
| **Domaine** | zerotrust.local |
| **Outil** | GNS3 (serveur Jedha) |

---

## 🗺️ Plan réseau

| VLAN | Réseau | Serveur | IP |
|---|---|---|---|
| VLAN 10 | 192.168.10.0/24 | Wazuh Manager | 192.168.10.10 |
| VLAN 20 | 192.168.20.0/24 | Serveur Web + Nextcloud | 192.168.20.10 |
| VLAN 30 | 192.168.30.0/24 | Active Directory | 192.168.30.10 |
| LAN | 192.168.1.0/24 | pfSense (admin) | 192.168.1.1 |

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

1. Démarre **pfSense** en premier (clic droit → Start)
2. Attends 2-3 minutes que pfSense soit complètement démarré
3. Démarre **Wazuh-manager**
4. Démarre **Web-cloud**
5. Démarre **AD-Server**
6. Démarre **webterm-1**

---

### Étape 3 — Configurer le webterm

Le webterm nécessite une configuration manuelle à chaque démarrage.

**Ouvre la console du webterm** (clic droit → Console) puis tape :

```bash
ip addr add 192.168.10.50/24 dev eth0
ip route add default via 192.168.10.1
```

**Vérifie que ça fonctionne :**
```bash
ip a
```
Tu dois voir `192.168.10.50` sur `eth0` ✅

---

### Étape 4 — Accéder à l'interface pfSense

Dans Firefox du webterm, tape :
```
http://192.168.1.1
```

**Identifiants pfSense :**
```
Username : admin
Password : (mot de passe communiqué par le chef de projet)
```

⚠️ Le clavier du webterm est en **QWERTY** — utilise `;` pour taper un `.`

---

### Étape 5 — Vérifier les VMs Debian

**Connexion aux Debian (Wazuh et Web-cloud) :**
```
login    : debian
password : debian
```

**Vérifier l'IP de Wazuh-manager :**
```bash
ip a
```
Tu dois voir `192.168.10.10/24` sur `ens4` ✅

Si l'IP n'est pas là, la reconfigurer :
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

### Étape 6 — Vérifier la connectivité

Depuis Wazuh-manager, teste la connexion à pfSense :
```bash
ping -c 3 192.168.10.1
```
Tu dois recevoir 3 réponses ✅

---

## 🔧 Répartition des tâches

| Membre | Responsabilité |
|---|---|
| **Membre 1** | Wazuh Manager + Sécurité (UFW/Fail2ban) |
| **Collègue 2** | Active Directory (Samba AD) + Nextcloud |
| **Collègue 3** | Serveur Web (Nginx) + Base de données (MySQL) |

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
3. Contacte l'équipe sur le groupe de projet

---

*Projet réalisé dans le cadre du bootcamp Jedha — RNCP Niveau 6*
