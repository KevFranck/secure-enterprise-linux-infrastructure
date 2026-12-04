# Fiche de révision RHCSA — Checkpoint 0

## 1. Inventaire système

| Commande                | Fonction                             |
| ----------------------- | ------------------------------------ |
| cat /etc/redhat-release | Version de RHEL                      |
| hostnamectl             | Informations système                 |
| hostname                | Nom de la machine                    |
| uname -r                | Version du kernel                    |
| lscpu                   | Informations CPU                     |
| free -h                 | Utilisation de la RAM                |
| lsblk                   | Inventaire des disques               |
| lsblk -f                | Systèmes de fichiers                 |
| df -hT                  | Utilisation des systèmes de fichiers |

## 2. Souscription et logiciels

| Commande                      | Fonction                       |
| ----------------------------- | ------------------------------ |
| subscription-manager status   | Etat de la souscription        |
| subscription-manager identity | Identité du système enregistré |
| subscription-manager register | Enregistrer le système         |
| dnf repolist                  | Lister les dépôts activés      |
| dnf makecache                 | Actualiser les métadonnées     |
| rpm -q PACKAGE                | Vérifier un paquet installé    |

## 3. Administration réseau

| Commande                            | Fonction                             |
| ----------------------------------- | ------------------------------------ |
| ip -br addr                         | Affichage synthétique des interfaces |
| ip route                            | Table de routage                     |
| nmcli device status                 | Etat des interfaces                  |
| nmcli connection show               | Profils réseau                       |
| nmcli connection modify             | Modifier un profil                   |
| nmcli connection up                 | Activer un profil                    |
| ping -c 4 ADDRESS                   | Tester la connectivité               |
| getent hosts HOSTNAME               | Tester la résolution de noms         |
| arping -D -I INTERFACE -c 3 ADDRESS | Détecter un conflit IPv4             |

### Configuration IPv4 statique

```bash
sudo nmcli connection modify ens18 \
  ipv4.addresses 192.168.100.50/24 \
  ipv4.gateway 192.168.100.1 \
  ipv4.dns 192.168.100.1 \
  ipv4.method manual \
  connection.autoconnect yes

sudo nmcli connection up ens18
```

Les adresses IP sont illustratives.

## 4. Utilisateurs et groupes

| Commande               | Fonction                              |
| ---------------------- | ------------------------------------- |
| useradd -m USER        | Créer un utilisateur avec HOME        |
| passwd USER            | Définir un mot de passe               |
| usermod -aG GROUP USER | Ajouter un groupe secondaire          |
| id USER                | Afficher UID, GID et groupes          |
| getent passwd USER     | Consulter les informations du compte  |
| su - USER              | Changer d'utilisateur                 |
| whoami                 | Afficher l'identité effective         |
| sudo COMMAND           | Exécuter une commande avec privilèges |

Attention : ne pas oublier -a avec usermod -G.

## 5. Permissions

| Commande            | Fonction                                  |
| ------------------- | ----------------------------------------- |
| chmod 700 DIRECTORY | Accès complet au propriétaire uniquement  |
| chmod 600 FILE      | Lecture et écriture au propriétaire       |
| ls -ld DIRECTORY    | Examiner les permissions du répertoire    |
| ls -l FILE          | Examiner les permissions du fichier       |
| umask 077           | Restreindre les permissions à la création |

## 6. Administration SSH

| Commande                  | Fonction                            |
| ------------------------- | ----------------------------------- |
| ssh USER@HOST             | Connexion distante                  |
| ssh -i KEY USER@HOST      | Utiliser une clé privée             |
| ssh-keygen -t ed25519     | Générer une paire de clés           |
| ssh-keygen -lf PUBLIC_KEY | Afficher une empreinte              |
| sshd -t                   | Vérifier la syntaxe du serveur SSH  |
| sshd -T                   | Afficher la configuration effective |

### Fichiers importants

- /etc/ssh/sshd_config
- /etc/ssh/sshd_config.d/
- ~/.ssh/authorized_keys
- ~/.ssh/known_hosts

### Permissions recommandées

| Fichier ou répertoire  | Permission |
| ---------------------- | ---------- |
| ~/.ssh                 | 700        |
| ~/.ssh/authorized_keys | 600        |
| Clé privée sous Linux  | 600        |

## 7. Gestion des services systemd

| Commande                        | Fonction                          |
| ------------------------------- | --------------------------------- |
| systemctl status SERVICE        | Etat détaillé                     |
| systemctl start SERVICE         | Démarrer                          |
| systemctl stop SERVICE          | Arrêter                           |
| systemctl restart SERVICE       | Redémarrer                        |
| systemctl reload SERVICE        | Recharger la configuration        |
| systemctl enable SERVICE        | Activer au démarrage              |
| systemctl disable SERVICE       | Désactiver au démarrage           |
| systemctl enable --now SERVICE  | Activer et démarrer               |
| systemctl disable --now SERVICE | Désactiver et arrêter             |
| systemctl is-active SERVICE     | Vérifier l'état actif             |
| systemctl is-enabled SERVICE    | Vérifier le démarrage automatique |

## 8. Journalisation et diagnostic

| Commande                 | Fonction                               |
| ------------------------ | -------------------------------------- |
| journalctl -u sshd       | Journaux SSH                           |
| journalctl -u sshd -n 20 | 20 dernières entrées SSH               |
| journalctl -b            | Journaux du démarrage actuel           |
| journalctl -k -b         | Journaux du kernel au démarrage actuel |
| journalctl -b -p err     | Erreurs et priorités supérieures       |
| journalctl -f            | Suivre les journaux en direct          |
| ss -tulnp                | Afficher les sockets réseau en écoute  |

## 9. SELinux

| Commande            | Fonction                         |
| ------------------- | -------------------------------- |
| getenforce          | Mode SELinux actuel              |
| sestatus            | Etat détaillé                    |
| ls -Z               | Afficher les contextes           |
| restorecon -Rv PATH | Restaurer les contextes attendus |

Fichier de configuration :

/etc/selinux/config

Modes SELinux :

- Enforcing
- Permissive
- Disabled

## 10. firewalld

| Commande                                          | Fonction                            |
| ------------------------------------------------- | ----------------------------------- |
| firewall-cmd --state                              | Etat du pare-feu                    |
| firewall-cmd --get-active-zones                   | Zones actives                       |
| firewall-cmd --list-all                           | Configuration de la zone par défaut |
| firewall-cmd --zone=public --list-all             | Configuration de la zone public     |
| firewall-cmd --permanent --zone=public --list-all | Configuration persistante           |
| firewall-cmd --reload                             | Recharger les règles persistantes   |

### Autoriser un service

```bash
sudo firewall-cmd --permanent \
  --zone=public --add-service=ssh

sudo firewall-cmd --reload
```

## 11. Edition avec vi

| Instruction | Fonction                 |
| ----------- | ------------------------ |
| i           | Mode insertion           |
| Esc         | Revenir au mode normal   |
| :w          | Enregistrer              |
| :wq         | Enregistrer et quitter   |
| :q!         | Quitter sans enregistrer |
| /mot        | Rechercher               |
| dd          | Supprimer une ligne      |
| yy          | Copier une ligne         |
| p           | Coller                   |
| u           | Annuler                  |

## 12. Documentation intégrée

| Commande          | Fonction                         |
| ----------------- | -------------------------------- |
| man COMMAND       | Consulter le manuel              |
| man -k KEYWORD    | Rechercher une page de manuel    |
| COMMAND --help    | Afficher les options disponibles |
| man 5 sshd_config | Documentation du fichier SSH     |
| man 8 useradd     | Documentation de useradd         |
| ls /usr/share/doc | Documentation locale             |

Dans une page man :

- / : rechercher.
- n : résultat suivant.
- N : résultat précédent.
- q : quitter.

## 13. Erreurs classiques RHCSA

- Oublier de vérifier la persistance après reboot.
- Confondre active et enabled.
- Oublier --permanent avec firewalld.
- Oublier de recharger le pare-feu.
- Confondre configuration SSH et configuration effective.
- Modifier SSH sans vérifier avec sshd -t.
- Désactiver les mots de passe avant de tester les clés.
- Oublier les contextes SELinux.
- Oublier -a dans usermod -aG.
- Formater un disque sans vérifier son identité.
- Confondre snapshot et sauvegarde indépendante.

## 14. Réflexe de validation

Après toute configuration :

1. Vérifier la syntaxe.
2. Vérifier la configuration effective.
3. Tester le fonctionnement.
4. Examiner les journaux.
5. Redémarrer si nécessaire.
6. Vérifier la persistance.
7. Documenter les résultats.
