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
- Installation des rôles **AD DS** et **DNS**, promotion en contrôleur de domaine pour la forêt `lab.local`.
- Structuration de l'annuaire avec création d'Unités d'Organisation (OU) dédiées : `Utilisateurs_Lab`, `Ordinateurs_Lab` et `Admins_Lab`.
- Création de l'utilisateur de test **`j.dupont`** dans `Utilisateurs_Lab` (et groupe associé).

### B. Configuration réseau et DNS persistante (`Ubuntu1`)
- Configuration d'une adresse IP statique (`192.168.10.20/24`) et du serveur DNS (`192.168.10.10`, domaine de recherche `lab.local`) via `/etc/netplan/00-installer-config.yaml` (géré par `NetworkManager`).
- Validation de la résolution DNS directe et des enregistrements SRV du contrôleur de domaine :

```bash
dig lab.local +short
dig @192.168.10.10 _ldap._tcp.dc._msdcs.lab.local SRV +short
```
### C. Authentification Kerberos et jointure au domaine
- Installation des paquets d'intégration Active Directory : `krb5-user`, `realmd`, `sssd`, `sssd-tools` et `adcli`.
- Validation de l'obtention du ticket Kerberos TGT pour l'utilisateur `j.dupont@LAB.LOCAL` (`kinit` / `klist`).

![Obtention d'un ticket Kerberos TGT valide pour j.dupont@LAB.LOCAL depuis Ubuntu1](screenshots/klist-kerberos.png)
*Figure 1 – Obtention d'un ticket Kerberos TGT valide pour `j.dupont@LAB.LOCAL` depuis `Ubuntu1`*

- Jointure de `Ubuntu1` au domaine `lab.local` via `realmd`, puis vérification de la présence de l'objet ordinateur `UBUNTU1` dans *Utilisateurs et ordinateurs Active Directory* (déplacé dans l'OU `Ordinateurs_Lab`).

```bash
sudo realm join -v --user=Administrateur lab.local
```

![Objet ordinateur UBUNTU1 intégré dans l'OU Ordinateurs_Lab sur DC01](screenshots/ad-ubuntu1.png)
*Figure 2 – Objet ordinateur `UBUNTU1` intégré dans l'OU `Ordinateurs_Lab` sur `DC01`*

- Activation de la création automatique des répertoires personnels lors de la première connexion d'un utilisateur du domaine :

```bash
sudo pam-auth-update --enable mkhomedir
```

## 4. Incidents rencontrés et résolutions (Troubleshooting)
- **Échec de résolution des dépôts `apt` sur Ubuntu** : la VM était uniquement connectée au réseau interne isolé `lab-net`. *Résolution :* ajout temporaire d'une seconde carte réseau en mode **NAT** dans VirtualBox pour télécharger les paquets sans impacter la configuration IP statique de `enp0s3`.
- **Erreur `kinit: Password incorrect`** : échec d'authentification Kerberos malgré un dialogue fonctionnel avec le KDC. *Résolution :* vérification de la synchronisation horaire (< 5 min) et contrôle des options de compte dans AD (réinitialisation du mot de passe et décochage de l'option de changement obligatoire à la première ouverture de session).
- **Erreur `realm: Failed to join the domain`** : l'analyse des journaux (`journalctl REALMD_OPERATION=...`) a révélé `Client 'Administrator@LAB.LOCAL' not found`. *Résolution :* Windows Server étant installé en français, le compte par défaut est **`Administrateur`** et non `Administrator`. Relance réussie avec `--user=Administrateur`.

## 5. Compétences techniques mobilisées
- **Systèmes & Annuaire** : Windows Server 2025, Active Directory (AD DS, OU, comptes), Linux Ubuntu (administration CLI, permissions `sudo`, PAM).
- **Réseau & Protocoles** : Plan d'adressage IPv4, DNS (enregistrements SRV), Kerberos, LDAP, Netplan / NetworkManager.
- **Outils & Méthodologie** : Oracle VirtualBox (réseau interne, NAT, snapshots), `realmd`, `sssd`, `adcli`, diagnostic via `journalctl` et `dig`.


