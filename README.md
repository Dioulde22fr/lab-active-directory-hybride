# Lab Active Directory Hybride : Windows Server 2025 & Client Linux (Ubuntu)

## 1. Objectif du projet
Déployer une infrastructure de domaine Active Directory fonctionnelle (`lab.local`) sur **Oracle VirtualBox**, et y intégrer un poste client Linux (**Ubuntu**) afin de centraliser l'authentification des utilisateurs via Kerberos et SSSD. L'architecture a été pensée pour rester légère en ressources matérielles (évitant l'ajout d'une VM Windows 10/11 supplémentaire).

## 2. Architecture et topologie réseau
Toutes les machines communiquent sur un réseau interne VirtualBox isolé (`lab-net`). Une carte réseau NAT temporaire a été ajoutée sur le client Linux uniquement pour l'installation des paquets.

| Machine | Rôle | OS | IP statique | DNS |
| :--- | :--- | :--- | :--- | :--- |
| **`DC01`** (`WinServer-AD`) | Contrôleur de domaine (AD DS, DNS) | Windows Server 2025 Evaluation (FR) | `192.168.10.10/24` | `127.0.0.1` |
| **`Ubuntu1`** | Poste client Linux joint au domaine | Ubuntu (NetworkManager / Netplan) | `192.168.10.20/24` | `192.168.10.10` |

## 3. Mise en œuvre étape par étape

### A. Préparation du contrôleur de domaine (`DC01`)
* Installation des rôles **AD DS** et **DNS**, promotion en contrôleur de domaine pour la forêt `lab.local`.
* Structuration de l'annuaire avec création d'Unités d'Organisation (OU) dédiées : `Utilisateurs_Lab`, `Ordinateurs_Lab` et `Admins_Lab`.
* Création de l'utilisateur de test **`j.dupont`** dans `Utilisateurs_Lab` (et groupe associé).

### B. Configuration réseau et DNS persistante (`Ubuntu1`)
* Configuration d'une adresse IP statique (`192.168.10.20/24`) et du serveur DNS (`192.168.10.10`, domaine de recherche `lab.local`) via `/etc/netplan/00-installer-config.yaml` (géré par `NetworkManager`).
* Validation de la résolution DNS directe et des enregistrements SRV du contrôleur de domaine :

```bash
dig lab.local +short
dig @192.168.10.10 _ldap._tcp.dc._msdcs.lab.local SRV +short

