# Hardening Réseau — ARP et VLAN

## Protection ARP Spoofing
- LDAPS (port 636) chiffre les credentials même en cas d'interception
- Entrées ARP statiques sur pfSense pour les serveurs critiques
- Dynamic ARP Inspection activé sur les VLANs sensibles

## Protection VLAN Hopping
- DTP désactivé sur tous les ports d'accès
  switchport mode access
  switchport nonegotiate
- VLAN natif changé vers VLAN 99 (inutilisé)
  switchport trunk native vlan 99
