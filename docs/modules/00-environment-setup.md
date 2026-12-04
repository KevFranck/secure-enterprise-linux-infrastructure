# Checkpoint 0 — Préparation de l'environnement

## 1. Objectifs

- Préparer un environnement RHEL adapté au RHCSA.
- Déployer deux serveurs Linux sur Proxmox VE.
- Configurer un réseau statique persistant.
- Sécuriser les accès administratifs.
- Vérifier SELinux et firewalld.
- Préparer les ressources de stockage.
- Mettre en place des points de restauration.

## 2. Prérequis

- Un serveur Proxmox VE fonctionnel.
- Une image ISO Red Hat Enterprise Linux 10.
- Une souscription Red Hat Developer individuelle.
- Un poste administrateur équipé d'un client SSH.
- Une connexion Internet.

Les adresses IP présentes dans ce document sont
anonymisées et doivent être adaptées à l'environnement
de déploiement.

## 3. Création des machines virtuelles

| Ressource               | rhel-srv01      | rhel-srv02      |
| ----------------------- | --------------- | --------------- |
| VM ID                   | 101             | 102             |
| Système                 | RHEL 10         | RHEL 10         |
| vCPU                    | 2               | 2               |
| CPU type                | host            | host            |
| RAM                     | 2 GiB           | 2 GiB           |
| Disque système          | 150 GiB         | 25 GiB          |
| Disques supplémentaires | 2 x 20 GiB      | 20 GiB          |
| Contrôleur              | VirtIO SCSI     | VirtIO SCSI     |
| Carte réseau            | VirtIO          | VirtIO          |
| Bridge                  | vmbr0           | vmbr0           |
| Installation            | Minimal Install | Minimal Install |

Les deux serveurs sont administrés principalement
en ligne de commande.

## 4. Inventaire du système

Après installation, vérifier les ressources
et la version du système.

```bash
cat /etc/redhat-release
hostnamectl
lscpu
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -hT
```

### Explication

| Commande                | Fonction                                      |
| ----------------------- | --------------------------------------------- |
| cat /etc/redhat-release | Version de RHEL                               |
| hostnamectl             | Identité et informations système              |
| lscpu                   | Informations sur le processeur                |
| free -h                 | Utilisation de la mémoire                     |
| lsblk                   | Inventaire des périphériques de stockage      |
| df -hT                  | Utilisation et types des systèmes de fichiers |

Le serveur principal utilise déjà LVM pour
son disque système.

## 5. Souscription et dépôts Red Hat

Vérifier l'enregistrement du système.

```bash
sudo subscription-manager status
sudo subscription-manager identity
```

Si le système n'est pas enregistré :

```bash
sudo subscription-manager register
```

Saisir les identifiants Red Hat lorsque
le programme les demande.

Vérifier ensuite les dépôts :

```bash
sudo dnf repolist
sudo dnf makecache
```

Dépôts principaux attendus :

- rhel-10-for-x86_64-baseos-rpms
- rhel-10-for-x86_64-appstream-rpms

### Résultat attendu

Les dépôts sont accessibles et DNF peut
télécharger leurs métadonnées.

Avec Simple Content Access, le statut de
souscription seul ne suffit pas pour confirmer
l'accès effectif aux dépôts.

## 6. Configuration des hostnames

Sur le serveur principal :

```bash
sudo hostnamectl set-hostname rhel-srv01
```

Sur le serveur secondaire :

```bash
sudo hostnamectl set-hostname rhel-srv02
```

Vérification :

```bash
hostnamectl --static
cat /etc/hostname
```

La configuration est persistante après redémarrage.

## 7. Configuration réseau

### 7.1. Inventaire réseau

```bash
ip -br address
ip route
nmcli device status
nmcli connection show
cat /etc/resolv.conf
```

### 7.2. Plan d'adressage illustratif

| Equipement | Adresse           |
| ---------- | ----------------- |
| Passerelle | 192.168.100.1     |
| rhel-srv01 | 192.168.100.50/24 |
| rhel-srv02 | 192.168.100.51/24 |
| DNS        | 192.168.100.1     |

Les adresses statiques doivent être disponibles
et ne pas entrer en conflit avec les attributions DHCP.

### 7.3. Détection des conflits IP

```bash
sudo arping -D -I ens18 -c 3 192.168.100.50
sudo arping -D -I ens18 -c 3 192.168.100.51
```

L'absence de réponse indique qu'aucun équipement
actif n'a répondu à la détection ARP.

Elle ne garantit pas qu'un équipement éteint
n'utilise pas déjà cette adresse.

### 7.4. Configuration du serveur principal

Depuis la console Proxmox :

```bash
sudo nmcli connection modify ens18 \
  ipv4.addresses 192.168.100.50/24 \
  ipv4.gateway 192.168.100.1 \
  ipv4.dns 192.168.100.1 \
  ipv4.method manual \
  connection.autoconnect yes
```

Appliquer la configuration :

```bash
sudo nmcli connection up ens18
```

### 7.5. Configuration du serveur secondaire

```bash
sudo nmcli connection modify ens18 \
  ipv4.addresses 192.168.100.51/24 \
  ipv4.gateway 192.168.100.1 \
  ipv4.dns 192.168.100.1 \
  ipv4.method manual \
  connection.autoconnect yes
```

```bash
sudo nmcli connection up ens18
```

Adapter le nom du profil NetworkManager
si celui-ci diffère de ens18.

### 7.6. Vérifications

```bash
ip -br address
ip route
ping -c 4 192.168.100.1
ping -c 4 8.8.8.8
getent hosts redhat.com
sudo dnf makecache
```

Tester également la communication entre
les deux serveurs.

### 7.7. Persistance

Les profils NetworkManager persistants sont
généralement stockés dans :

/etc/NetworkManager/system-connections/

Identifier le fichier utilisé :

```bash
nmcli -f NAME,FILENAME connection show
```

Redémarrer le système et vérifier que
l'adresse IP et la route par défaut sont conservées.

## 8. Création du compte administrateur

Depuis une session root, sur chaque serveur :

```bash
useradd -m -s /bin/bash sysadmin
passwd sysadmin
usermod -aG wheel sysadmin
```

Vérifier le compte :

```bash
id sysadmin
getent passwd sysadmin
ls -ld /home/sysadmin
```

Tester les privilèges :

```bash
su - sysadmin
whoami
sudo whoami
```

Résultats attendus :

- whoami : sysadmin
- sudo whoami : root

Le groupe wheel permet l'utilisation de sudo
lorsque la politique sudoers l'autorise.

## 9. Configuration du service SSH

### 9.1. Vérification du service

```bash
rpm -q openssh-server openssh-clients
systemctl status sshd --no-pager
systemctl is-enabled sshd
sudo ss -tlnp
```

Si nécessaire :

```bash
sudo dnf install openssh-server
sudo systemctl enable --now sshd
```

Vérifier que le service SSH est autorisé
dans la zone firewalld associée à l'interface.

### 9.2. Vérification de l'identité du serveur

Depuis la console du serveur :

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Comparer cette empreinte avec celle affichée
lors de la première connexion SSH.

### 9.3. Connexion depuis Windows

Dans PowerShell :

```powershell
ssh -V
ssh sysadmin@192.168.100.50
```

### 9.4. Génération d'une paire de clés

Depuis Windows :

```powershell
ssh-keygen -t ed25519 -C "rhcsa-homelab" -f "$HOME\.ssh\rhcsa_ed25519"
```

Protéger la clé privée avec une passphrase.

Ne pas écraser une paire de clés existante.

Fichiers générés :

- rhcsa_ed25519 : clé privée.
- rhcsa_ed25519.pub : clé publique.

La clé privée reste exclusivement sur
le poste administrateur.

### 9.5. Installation de la clé publique

Depuis PowerShell :

```powershell
Get-Content "$HOME\.ssh\rhcsa_ed25519.pub" | ssh sysadmin@192.168.100.50 "umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys"
```

Répéter l'opération pour le second serveur
en adaptant son adresse IP.

Depuis chaque serveur, avec sysadmin :

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
restorecon -Rv ~/.ssh
```

Vérifier :

```bash
ls -ldZ ~/.ssh
ls -lZ ~/.ssh/authorized_keys
```

Le type SELinux attendu pour les fichiers SSH
est notamment ssh_home_t.

### 9.6. Tester l'authentification par clé

Depuis une nouvelle fenêtre PowerShell :

```powershell
ssh -i "$HOME\.ssh\rhcsa_ed25519" -o IdentitiesOnly=yes -o PreferredAuthentications=publickey sysadmin@192.168.100.50
```

Vérifier les journaux :

```bash
sudo journalctl -u sshd -n 20 --no-pager
```

Résultat attendu :

Accepted publickey for sysadmin

Ne pas désactiver les mots de passe SSH avant
d'avoir validé cette connexion.

## 10. Durcissement SSH

Créer le fichier de configuration suivant :

/etc/ssh/sshd_config.d/00-hardening.conf

```bash
sudo vi /etc/ssh/sshd_config.d/00-hardening.conf
```

Contenu :

```ini
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
KbdInteractiveAuthentication no
AuthenticationMethods publickey
```

Configurer les permissions :

```bash
sudo chmod 600 /etc/ssh/sshd_config.d/00-hardening.conf
sudo restorecon -v /etc/ssh/sshd_config.d/00-hardening.conf
```

Vérifier la syntaxe :

```bash
sudo sshd -t
```

Vérifier la configuration effective :

```bash
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|authenticationmethods) '
```

Si toutes les vérifications réussissent :

```bash
sudo systemctl reload sshd
```

Conserver une session SSH fonctionnelle
et un accès à la console Proxmox.

### Tests de sécurité

Connexion par clé :

```powershell
ssh -i "$HOME\.ssh\rhcsa_ed25519" -o IdentitiesOnly=yes sysadmin@192.168.100.50
```

Connexion par mot de passe :

```powershell
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password sysadmin@192.168.100.50
```

Connexion directe de root :

```powershell
ssh -i "$HOME\.ssh\rhcsa_ed25519" root@192.168.100.50
```

| Test                       | Résultat attendu |
| -------------------------- | ---------------- |
| Connexion sysadmin par clé | Autorisée        |
| Connexion par mot de passe | Refusée          |
| Connexion directe de root  | Refusée          |
| Elévation sudo             | Autorisée        |

La directive effective PermitRootLogin no
doit également être vérifiée.

## 11. Vérification de SELinux

```bash
getenforce
sestatus
cat /etc/selinux/config
```

Configuration attendue :

```ini
SELINUX=enforcing
SELINUXTYPE=targeted
```

SELinux doit rester actif en mode Enforcing.

## 12. Vérification du pare-feu

```bash
systemctl is-active firewalld
systemctl is-enabled firewalld
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --zone=public --list-all
sudo firewall-cmd --permanent --zone=public --list-all
```

Vérifier les ports en écoute :

```bash
sudo ss -tulnp
```

Services conservés dans le laboratoire :

- OpenSSH : TCP 22.
- Cockpit : TCP 9090.
- Chrony : synchronisation horaire.

Cockpit est volontairement conservé.
Son accès ne doit pas être exposé directement
sur Internet.

## 13. Préparation du stockage supplémentaire

Dans Proxmox :

Hardware > Add > Hard Disk

### Serveur principal

- scsi1 : 20 GiB.
- scsi2 : 20 GiB.

### Serveur secondaire

- scsi1 : 20 GiB.

Configuration retenue :

- Format QCOW2.
- Stockage HDD.
- Contrôleur VirtIO SCSI.
- IO thread activé.
- Discard activé.

Vérification depuis RHEL :

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

Les nouveaux disques restent vierges
jusqu'aux laboratoires de stockage.

Ne pas supposer que les noms /dev/sdb
et /dev/sdc sont toujours identiques.

## 14. Création des snapshots Proxmox

Arrêter proprement les deux serveurs :

```bash
sudo shutdown -h now
```

Dans Proxmox, pour chaque VM :

Snapshots > Take Snapshot

Paramètres :

- Name : baseline-configured.
- Include RAM : No.
- Description : configuration initiale validée.

Redémarrer les deux machines virtuelles.

Les snapshots ne remplacent pas
des sauvegardes indépendantes.

## 15. Validation finale

Sur chaque serveur :

```bash
hostname
ip -br address
ip route
getenforce
systemctl is-active sshd firewalld
systemctl is-enabled sshd firewalld
sudo whoami
lsblk
sudo dnf repolist
```

Vérifier également :

- La connexion SSH par clé.
- Le refus des connexions SSH par mot de passe.
- Le refus de la connexion SSH directe de root.
- La communication entre les deux serveurs.
- La persistance des configurations.
- La présence des snapshots.

## 16. Retour arrière

### Réinitialisation du réseau en DHCP

Depuis la console Proxmox :

```bash
sudo nmcli connection modify ens18 \
  ipv4.method auto \
  ipv4.addresses "" \
  ipv4.gateway "" \
  ipv4.dns ""
```

```bash
sudo nmcli connection up ens18
```

### Annulation du durcissement SSH

Depuis la console Proxmox :

```bash
sudo rm /etc/ssh/sshd_config.d/00-hardening.conf
sudo sshd -t
sudo systemctl reload sshd
```

Cette procédure restaure les paramètres
définis dans les autres fichiers de configuration.

### Restauration complète

Utiliser le snapshot baseline-configured
dans Proxmox si nécessaire.

Attention : un rollback peut entraîner
la perte des modifications réalisées
après la création du snapshot.

## 17. Incident rencontré

Un Kernel Panic est survenu pendant
l'installation du second serveur.

La compatibilité du processeur virtuel
avec les exigences de RHEL 10 a été
identifiée comme une piste de diagnostic.

L'installation a ensuite été réalisée
avec succès.

Voir :

[Rapport d'incident](../troubleshooting/001-kernel-panic.md)

## 18. Compétences pratiquées

- Virtualisation KVM et Proxmox.
- Installation de RHEL.
- Gestion des souscriptions et dépôts.
- Administration réseau IPv4.
- Gestion des utilisateurs et groupes.
- Gestion des privilèges sudo.
- Authentification SSH par clé.
- Durcissement des services.
- Permissions Linux.
- Vérification des contextes SELinux.
- Administration de firewalld.
- Gestion des services systemd.
- Analyse des journaux.
- Gestion des snapshots.

## 19. Documentation intégrée

```bash
man hostnamectl
man nmcli
man nm-settings-nmcli
man useradd
man usermod
man chmod
man ssh
man sshd_config
man systemctl
man journalctl
man firewall-cmd
man restorecon
```

## 20. Conclusion

L'infrastructure de base est déployée
et opérationnelle selon les tests réalisés.

Les deux serveurs disposent d'une configuration
réseau persistante, d'un accès administratif
sécurisé et de ressources dédiées aux futurs
laboratoires.

Cette infrastructure constitue la base
du projet Secure Enterprise Linux Infrastructure.
