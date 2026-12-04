# Feuille de route — Secure Enterprise Linux Infrastructure

## 1. Objectifs du projet

- Construire une infrastructure Linux sécurisée et reproductible.
- Maîtriser l'administration de Red Hat Enterprise Linux 10.
- Couvrir les objectifs officiels de la certification RHCSA EX200.
- Développer une autonomie en diagnostic et dépannage.
- Constituer un portfolio technique professionnel.

## 2. Calendrier prévisionnel

- Début du projet : décembre 2026.
- Date cible de certification : mars 2027.
- Disponibilité : 10 heures par semaine.
- Volume de formation estimé : 95 heures.

## 3. Phase 0 — Préparation de l'environnement

Durée estimée : 3 heures.

- [x] Inventaire des ressources Proxmox.
- [x] Installation de RHEL 10.
- [x] Vérification des souscriptions Red Hat.
- [x] Vérification des dépôts BaseOS et AppStream.
- [x] Configuration des hostnames.
- [x] Configuration des adresses IP statiques.
- [x] Création des comptes administrateurs.
- [x] Configuration des privilèges sudo.
- [x] Authentification SSH par clé Ed25519.
- [x] Durcissement des accès SSH.
- [x] Vérification de SELinux.
- [x] Vérification de firewalld.
- [x] Ajout des disques virtuels.
- [x] Déploiement du second serveur.
- [x] Tests de communication entre les serveurs.
- [x] Validation après redémarrage.
- [x] Création des snapshots baseline-configured.
- [x] Initialisation du dépôt GitHub.
- [x] Finalisation de la documentation.
- [x] Validation finale du checkpoint 0.

## 4. Phase I — Fondamentaux Linux

### Module 1 — Architecture Linux

Durée estimée : 4 heures.

- [ ] Comprendre le kernel et le shell.
- [ ] Comprendre l'arborescence Linux.
- [ ] Identifier les composants du système.
- [ ] Maîtriser la documentation intégrée.
- [ ] Réaliser un inventaire système.

### Module 2 — Outils essentiels

Durée estimée : 5 heures.

- [ ] Manipuler les fichiers et répertoires.
- [ ] Utiliser les redirections et pipelines.
- [ ] Maîtriser grep et les expressions régulières.
- [ ] Rechercher des fichiers avec find.
- [ ] Créer des liens physiques et symboliques.
- [ ] Utiliser Vim.
- [ ] Créer et extraire des archives.

### Module 3 — Utilisateurs et groupes

Durée estimée : 5 heures.

- [ ] Administrer les comptes utilisateurs.
- [ ] Administrer les groupes.
- [ ] Configurer les politiques de mots de passe.
- [ ] Gérer les privilèges sudo.
- [ ] Créer les comptes des départements IT,
      Finance et Operations.

### Module 4 — Permissions Linux

Durée estimée : 4 heures.

- [ ] Maîtriser chmod, chown et chgrp.
- [ ] Comprendre les permissions octales.
- [ ] Configurer umask.
- [ ] Comprendre SUID, SGID et Sticky Bit.
- [ ] Sécuriser les répertoires des départements.

### Module 5 — Gestion des logiciels

Durée estimée : 5 heures.

- [ ] Administrer les paquets RPM.
- [ ] Installer et supprimer des logiciels avec DNF.
- [ ] Configurer les repositories.
- [ ] Gérer les mises à jour.
- [ ] Administrer les applications Flatpak.

## 5. Phase II — Administration système

### Module 6 — Processus et performances

Durée estimée : 5 heures.

- [ ] Identifier les processus.
- [ ] Administrer les processus.
- [ ] Gérer les signaux.
- [ ] Modifier les priorités.
- [ ] Analyser les ressources système.
- [ ] Configurer les profils tuned.

### Module 7 — Services et journalisation

Durée estimée : 5 heures.

- [ ] Comprendre systemd.
- [ ] Administrer les services.
- [ ] Configurer leur démarrage automatique.
- [ ] Analyser les journaux avec journalctl.
- [ ] Configurer la journalisation persistante.
- [ ] Vérifier la synchronisation horaire avec Chrony.

### Module 8 — Réseau et administration distante

Durée estimée : 5 heures.

- [ ] Administrer IPv4 et IPv6.
- [ ] Maîtriser NetworkManager et nmcli.
- [ ] Configurer la résolution de noms.
- [ ] Administrer les connexions SSH.
- [ ] Transférer des fichiers avec SCP et SFTP.
- [ ] Diagnostiquer les problèmes réseau.

## 6. Phase III — Administration du stockage

### Module 9 — Disques et partitions

Durée estimée : 6 heures.

- [ ] Identifier les périphériques de stockage.
- [ ] Comprendre GPT.
- [ ] Créer et supprimer des partitions.
- [ ] Utiliser les UUID et labels.
- [ ] Configurer des espaces swap.

### Module 10 — Logical Volume Manager

Durée estimée : 6 heures.

- [ ] Créer des Physical Volumes.
- [ ] Créer des Volume Groups.
- [ ] Créer des Logical Volumes.
- [ ] Étendre des volumes logiques.
- [ ] Étendre les systèmes de fichiers.
- [ ] Configurer le stockage de l'entreprise.

### Module 11 — Systèmes de fichiers

Durée estimée : 5 heures.

- [ ] Administrer XFS.
- [ ] Administrer ext4.
- [ ] Administrer VFAT.
- [ ] Configurer les montages persistants.
- [ ] Administrer /etc/fstab.
- [ ] Configurer un serveur NFS.
- [ ] Configurer un client NFS.
- [ ] Configurer autofs.

## 7. Phase IV — Sécurité et automatisation

### Module 12 — Sécurité réseau

Durée estimée : 5 heures.

- [ ] Comprendre les zones firewalld.
- [ ] Administrer les services et ports.
- [ ] Maîtriser Runtime et Permanent.
- [ ] Approfondir le durcissement SSH.
- [ ] Tester les règles de sécurité.

### Module 13 — SELinux

Durée estimée : 6 heures.

- [ ] Comprendre DAC et MAC.
- [ ] Administrer les modes SELinux.
- [ ] Identifier les contextes de sécurité.
- [ ] Restaurer les contextes.
- [ ] Configurer les contextes persistants.
- [ ] Administrer les SELinux Booleans.
- [ ] Administrer les labels de ports.
- [ ] Diagnostiquer les violations SELinux.

### Module 14 — Bash et automatisation

Durée estimée : 5 heures.

- [ ] Utiliser les variables Bash.
- [ ] Utiliser les conditions.
- [ ] Utiliser les boucles.
- [ ] Traiter les arguments des scripts.
- [ ] Configurer cron et at.
- [ ] Configurer des systemd timers.
- [ ] Automatiser les sauvegardes.
- [ ] Automatiser les opérations de maintenance.

### Module 15 — Démarrage et récupération

Durée estimée : 5 heures.

- [ ] Comprendre le processus de démarrage.
- [ ] Administrer GRUB.
- [ ] Administrer les systemd targets.
- [ ] Utiliser les modes de récupération.
- [ ] Récupérer un accès administrateur.
- [ ] Diagnostiquer les problèmes de démarrage.

## 8. Phase V — Finalisation et certification

### Module 16 — Podman et intégration

Durée estimée : 4 heures.

Module complémentaire professionnel.

- [ ] Comprendre les conteneurs Linux.
- [ ] Administrer les images et conteneurs.
- [ ] Utiliser Podman rootless.
- [ ] Configurer le stockage persistant.
- [ ] Administrer les services avec Quadlet.
- [ ] Déployer un service web interne.
- [ ] Réaliser les tests d'intégration.

### Module 17 — Révisions et examens blancs

Durée estimée : 12 heures.

- [ ] Réviser les objectifs officiels EX200.
- [ ] Réaliser des exercices transversaux.
- [ ] Identifier les points faibles.
- [ ] Réaliser un premier examen blanc chronométré.
- [ ] Corriger les erreurs.
- [ ] Réaliser un second examen blanc chronométré.
- [ ] Valider les compétences acquises.
- [ ] Finaliser la documentation du projet.

## 9. Extensions facultatives

Ces compétences seront étudiées en complément
du référentiel prioritaire de l'examen.

- [ ] ACL avancées.
- [ ] Stratis.
- [ ] VDO.
- [ ] Kickstart.
- [ ] Supervision centralisée.
- [ ] Automatisation avec Ansible.
- [ ] Intégration avec une infrastructure cloud.

## 10. Critères de validation des modules

Un module est considéré comme terminé lorsque :

- Les concepts théoriques sont compris.
- Les laboratoires guidés sont réalisés.
- Les exercices autonomes sont validés.
- Les configurations persistantes sont testées.
- Les problèmes rencontrés sont documentés.
- La documentation GitHub est mise à jour.
- Le quiz de contrôle est validé.

## 11. Niveaux de maîtrise

| Niveau | Description                              |
| ------ | ---------------------------------------- |
| 0      | Compétence non étudiée                   |
| 1      | Concept compris                          |
| 2      | Réalisation avec assistance              |
| 3      | Réalisation autonome                     |
| 4      | Réalisation autonome, rapide et vérifiée |

## 12. Jalons du projet

| Jalon | Livrable                             | Statut  |
| ----- | ------------------------------------ | ------- |
| M0    | Infrastructure de base               | Terminé |
| M1    | Gestion des identités et permissions | À faire |
| M2    | Administration des services Linux    | À faire |
| M3    | Infrastructure réseau                | À faire |
| M4    | Architecture de stockage LVM         | À faire |
| M5    | Partages de fichiers réseau          | À faire |
| M6    | Infrastructure sécurisée             | À faire |
| M7    | Automatisation et sauvegardes        | À faire |
| M8    | Services conteneurisés               | À faire |
| M9    | Validation finale                    | À faire |

## 13. Référence officielle

https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam
