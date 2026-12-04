# Secure Enterprise Linux Infrastructure

## Présentation

Ce projet consiste à concevoir, déployer, sécuriser et administrer une infrastructure Linux d'entreprise basée sur Red Hat Enterprise Linux 10 et Proxmox VE.

L'objectif est de reproduire un environnement informatique professionnel permettant l'hébergement de services, la gestion centralisée des ressources, le partage de fichiers, l'administration sécurisée et l'automatisation des opérations de maintenance.

Ce projet s'inscrit également dans une démarche de préparation à la certification Red Hat Certified System Administrator (RHCSA — EX200).

## Objectifs techniques

- Déployer et administrer plusieurs serveurs RHEL.
- Configurer une infrastructure réseau persistante.
- Gérer les utilisateurs, groupes et privilèges administratifs.
- Sécuriser les accès distants avec OpenSSH.
- Administrer le stockage avec LVM.
- Configurer des systèmes de fichiers locaux et réseau.
- Appliquer des politiques de sécurité SELinux et firewalld.
- Administrer les services avec systemd.
- Automatiser les opérations avec Bash.
- Mettre en place des procédures de sauvegarde et de restauration.
- Héberger des services conteneurisés avec Podman.
- Documenter les configurations et procédures de dépannage.

## Technologies utilisées

| Technologie                 | Utilisation                       |
| --------------------------- | --------------------------------- |
| Proxmox VE                  | Virtualisation                    |
| Red Hat Enterprise Linux 10 | Système d'exploitation serveur    |
| NetworkManager              | Administration réseau             |
| OpenSSH                     | Administration distante sécurisée |
| LVM                         | Gestion du stockage               |
| XFS / ext4                  | Systèmes de fichiers              |
| NFS / autofs                | Stockage réseau                   |
| SELinux                     | Contrôle d'accès obligatoire      |
| firewalld                   | Sécurité réseau                   |
| systemd                     | Gestion des services              |
| Bash                        | Automatisation                    |
| Podman                      | Conteneurisation                  |
| Git / GitHub                | Versionnement et documentation    |

## Architecture

```mermaid
flowchart TD
    ADMIN["Poste administrateur Windows"]
    LAN["Réseau local"]

    ADMIN -->|SSH Ed25519| LAN

    subgraph PVE["Proxmox VE"]
        BR["Linux Bridge - vmbr0"]

        subgraph S1["rhel-srv01"]
            OS1["RHEL 10"]
            D1["Disque système - 150 GiB"]
            D2["Disque Lab - 20 GiB"]
            D3["Disque Lab - 20 GiB"]
        end

        subgraph S2["rhel-srv02"]
            OS2["RHEL 10"]
            D4["Disque système - 25 GiB"]
            D5["Disque Backup - 20 GiB"]
        end

        BR --> OS1
        BR --> OS2
        OS1 --> D1
        OS1 --> D2
        OS1 --> D3
        OS2 --> D4
        OS2 --> D5
    end

    LAN --> BR
    OS1 <-->|Communication réseau| OS2
```

## Infrastructure matérielle

| Ressource               | rhel-srv01        | rhel-srv02         |
| ----------------------- | ----------------- | ------------------ |
| Système                 | RHEL 10           | RHEL 10            |
| vCPU                    | 2                 | 2                  |
| RAM                     | 2 GiB             | 2 GiB              |
| Disque système          | 150 GiB           | 25 GiB             |
| Stockage supplémentaire | 2 x 20 GiB        | 20 GiB             |
| Configuration réseau    | Statique          | Statique           |
| Administration          | SSH               | SSH                |
| Rôle                    | Serveur principal | Serveur secondaire |

## Politique de sécurité

Les mesures de sécurité initiales comprennent :

- Utilisation d'un compte administrateur non-root.
- Élévation des privilèges avec sudo.
- Authentification SSH par clé Ed25519.
- Interdiction de la connexion SSH directe de root.
- Désactivation de l'authentification SSH par mot de passe.
- SELinux en mode Enforcing.
- Pare-feu firewalld actif et persistant.
- Vérification des configurations après redémarrage.
- Création de snapshots avant les opérations sensibles.

Cockpit est conservé pour les besoins de supervision du laboratoire. Les exercices d'administration sont réalisés en ligne de commande.

## Progression du projet

- [x] Déploiement des machines virtuelles RHEL
- [x] Configuration des dépôts Red Hat
- [x] Configuration des noms d'hôtes
- [x] Configuration réseau statique
- [x] Création des comptes administrateurs
- [x] Sécurisation des connexions SSH
- [x] Vérification de SELinux et firewalld
- [x] Ajout des disques virtuels
- [x] Création des snapshots de référence
- [x] Documentation initiale
- [ ] Administration des utilisateurs et groupes
- [ ] Gestion avancée des permissions
- [ ] Gestion des logiciels
- [ ] Gestion des processus et services
- [ ] Administration réseau avancée
- [ ] Partitionnement et stockage LVM
- [ ] Systèmes de fichiers locaux et réseau
- [ ] Configuration avancée de firewalld
- [ ] Administration SELinux
- [ ] Automatisation avec Bash
- [ ] Sauvegarde et restauration
- [ ] Gestion des conteneurs Podman
- [ ] Tests d'intégration
- [ ] Validation finale

## Documentation

- [Architecture technique](docs/architecture.md)
- [Feuille de route](docs/roadmap.md)
- [Préparation de l'environnement](docs/modules/00-environment-setup.md)
- [Dépannage : Kernel Panic](docs/troubleshooting/001-kernel-panic.md)
- [Configuration SSH](configs/ssh/00-hardening.conf)
- [Fiche de révision initiale](cheatsheets/environment-setup.md)

## Compétences développées

- Administration Linux en environnement virtualisé.
- Administration réseau IPv4.
- Gestion des identités et des accès.
- Sécurisation des infrastructures.
- Diagnostic et résolution d'incidents.
- Gestion des configurations persistantes.
- Documentation technique et versionnement Git.

## Références

- [Objectifs officiels RHCSA EX200](https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam)
- [Documentation officielle RHEL 10](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10)
- [Documentation Proxmox VE](https://pve.proxmox.com/pve-docs/)

## Statut

Projet en cours de développement.

## Licence

MIT
