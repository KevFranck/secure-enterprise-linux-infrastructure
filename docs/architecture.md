# Architecture technique

## 1. Contexte

Cette infrastructure reproduit un environnement Linux
d'entreprise destiné à l'hébergement de services,
au partage de ressources et à l'administration sécurisée
de plusieurs serveurs.

Elle repose sur deux machines virtuelles Red Hat
Enterprise Linux 10 hébergées sur Proxmox VE.

## 2. Infrastructure physique

| Composant        | Caractéristique    |
| ---------------- | ------------------ |
| Serveur physique | Dell Inspiron 5680 |
| Processeur       | Intel Core i7-8700 |
| Hyperviseur      | Proxmox VE         |
| Stockage SSD     | 256 Go             |
| Stockage HDD     | 4 To               |
| Réseau           | Ethernet           |
| Routeur          | Tenda Wi-Fi 7      |

## 3. Infrastructure virtuelle

### Serveur principal : rhel-srv01

| Ressource               | Configuration      |
| ----------------------- | ------------------ |
| VM ID                   | 101                |
| Distribution            | RHEL 10.3          |
| Processeur              | 2 vCPU             |
| CPU type                | host               |
| RAM                     | 2 GiB              |
| Disque système          | 150 GiB            |
| Disque supplémentaire 1 | 20 GiB             |
| Disque supplémentaire 2 | 20 GiB             |
| Contrôleur              | VirtIO SCSI single |
| Carte réseau            | VirtIO             |
| Bridge                  | vmbr0              |

Responsabilités prévues :

- Hébergement des services internes.
- Gestion du stockage LVM.
- Partage de fichiers NFS.
- Gestion des utilisateurs et des accès.
- Hébergement de services conteneurisés.
- Automatisation des opérations de maintenance.

### Serveur secondaire : rhel-srv02

| Ressource             | Configuration |
| --------------------- | ------------- |
| VM ID                 | 102           |
| Distribution          | RHEL 10       |
| Processeur            | 2 vCPU        |
| RAM                   | 2 GiB         |
| Disque système        | 25 GiB        |
| Disque supplémentaire | 20 GiB        |
| Carte réseau          | VirtIO        |
| Bridge                | vmbr0         |

Responsabilités prévues :

- Client NFS et autofs.
- Tests de communication réseau.
- Transferts de fichiers.
- Stockage des sauvegardes.
- Tests de restauration.
- Validation des politiques de sécurité.

## 4. Architecture réseau

Les deux machines virtuelles sont connectées
au réseau local via le Linux Bridge vmbr0.

Chaque serveur possède une adresse IPv4 statique
configurée avec NetworkManager.

Les adresses utilisées dans cette documentation
sont des exemples anonymisés.

| Equipement | Adresse illustrative |
| ---------- | -------------------- |
| Passerelle | 192.168.100.1        |
| rhel-srv01 | 192.168.100.50/24    |
| rhel-srv02 | 192.168.100.51/24    |
| DNS        | 192.168.100.1        |

```mermaid
flowchart TD
    NET["Internet"] --> RTR["Routeur"]
    RTR --> LAN["Réseau local"]
    PC["Poste administrateur"] --> LAN

    subgraph PVE["Proxmox VE"]
        BR["Linux Bridge - vmbr0"]
        S1["rhel-srv01"]
        S2["rhel-srv02"]

        BR --> S1
        BR --> S2
        S1 <-->|Communication interne| S2
    end

    LAN --> BR
    PC -.->|SSH TCP 22| S1
    PC -.->|SSH TCP 22| S2
```

### Justification des choix

- Les adresses statiques garantissent une accessibilité
  stable des services.
- NetworkManager permet de rendre les configurations
  persistantes après redémarrage.
- VirtIO fournit des périphériques virtualisés
  optimisés pour KVM.
- Le bridge vmbr0 permet aux machines virtuelles
  de communiquer avec le réseau local.

## 5. Architecture de stockage

### Stockage du serveur principal

Le disque système utilise LVM.

Les deux disques supplémentaires sont réservés
aux exercices de stockage et à la future
infrastructure de données.

```mermaid
flowchart TD
    D0["Disque système - 150 GiB"]
    D0 --> P1["Partition de démarrage BIOS"]
    D0 --> P2["Partition /boot - XFS"]
    D0 --> P3["Physical Volume LVM"]

    P3 --> VG["Volume Group - rhel"]

    VG --> ROOT["Logical Volume root"]
    VG --> HOME["Logical Volume home"]
    VG --> SWAP["Logical Volume swap"]

    ROOT --> R["/"]
    HOME --> H["/home"]
    SWAP --> S["SWAP"]

    D1["Disque supplémentaire - 20 GiB"]
    D2["Disque supplémentaire - 20 GiB"]

    D1 --> FUTURE["Future infrastructure LVM"]
    D2 --> FUTURE
```

Les disques supplémentaires sont actuellement
non partitionnés.

### Stockage du serveur secondaire

Le serveur secondaire dispose d'un disque système
et d'un disque supplémentaire dédié aux futurs
exercices de sauvegarde et de restauration.

## 6. Architecture de sécurité

La sécurité repose sur plusieurs couches :

- Authentification SSH par clé Ed25519.
- Compte administrateur non-root.
- Gestion des privilèges avec sudo.
- Pare-feu firewalld.
- Permissions Linux.
- SELinux en mode Enforcing.

```mermaid
flowchart TD
    ADMIN["Administrateur"]
    ADMIN -->|SSH Ed25519| FW["firewalld"]
    FW --> SSH["OpenSSH"]
    SSH --> USER["sysadmin"]
    USER --> SUDO["sudo"]
    SUDO --> ROOT["Privilèges root"]

    SSH -.->|Refusé| PASSWORD["Authentification par mot de passe"]
    SSH -.->|Refusé| ROOTLOGIN["Connexion directe root"]

    DAC["Permissions Linux"]
    MAC["SELinux Enforcing"]

    DAC --> RESOURCE["Ressources système"]
    MAC --> RESOURCE
```

### Politique SSH

La configuration personnalisée est stockée dans :

/etc/ssh/sshd_config.d/00-hardening.conf

Les paramètres appliqués sont :

- PermitRootLogin no
- PasswordAuthentication no
- PubkeyAuthentication yes
- KbdInteractiveAuthentication no
- AuthenticationMethods publickey

### Politique SELinux

SELinux est actif en mode Enforcing
avec la politique targeted.

### Politique firewalld

Le pare-feu est actif et configuré
pour démarrer automatiquement.

Les services autorisés comprennent :

- ssh
- cockpit
- dhcpv6-client

Cockpit est volontairement conservé pour
la supervision et l'administration occasionnelle.

Les exercices RHCSA sont réalisés en CLI.

## 7. Stratégie de récupération

Des snapshots Proxmox sont créés avant
les opérations présentant des risques.

| Snapshot            | Fonction                        |
| ------------------- | ------------------------------- |
| baseline-configured | Configuration initiale validée  |
| pre-storage-lab     | Avant partitionnement           |
| pre-lvm-lab         | Avant modification LVM          |
| pre-firewall-lab    | Avant modification du pare-feu  |
| pre-selinux-lab     | Avant modification SELinux      |
| pre-boot-recovery   | Avant modification du démarrage |

Les snapshots ne remplacent pas les sauvegardes.

Une stratégie de sauvegarde et de restauration
sera implémentée progressivement.

## 8. Limites actuelles

Cette infrastructure constitue un laboratoire
personnel reproduisant un environnement
professionnel.

Les deux machines virtuelles sont hébergées
sur un même serveur physique.

Par conséquent :

- Il n'existe pas encore de haute disponibilité.
- Le serveur physique constitue un point
  unique de défaillance.
- Les sauvegardes locales ne protègent pas
  contre une panne complète du serveur.
- Le réseau n'est pas encore segmenté en VLAN.
- La supervision centralisée reste à implémenter.

## 9. Evolutions prévues

- Stockage LVM dédié aux données.
- Partages réseau NFS.
- Montages automatiques avec autofs.
- Gestion des utilisateurs par département.
- Durcissement avancé des services.
- Automatisation avec Bash et systemd timers.
- Sauvegarde et restauration des données.
- Déploiement de conteneurs Podman.
- Automatisation avec Ansible en complément.

## 10. Statut

Infrastructure de base déployée.

Les configurations initiales du réseau,
de SSH et de la sécurité ont été validées.

Les services applicatifs et le stockage de données
seront implémentés au cours des prochains modules.
