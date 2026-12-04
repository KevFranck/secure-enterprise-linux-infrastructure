# Incident 001 — Kernel Panic pendant l'installation de RHEL 10

## 1. Informations générales

| Paramètre         | Description                        |
| ----------------- | ---------------------------------- |
| Incident ID       | INC-001                            |
| Date              | Décembre 2026                      |
| Catégorie         | Virtualisation / Système           |
| Machine concernée | rhel-srv02                         |
| Hyperviseur       | Proxmox VE                         |
| Système           | Red Hat Enterprise Linux 10        |
| Impact            | Installation du système impossible |
| Statut            | Résolu                             |

## 2. Description de l'incident

Lors du démarrage de la seconde machine virtuelle
à partir de l'image ISO RHEL 10, le système
a rencontré un Kernel Panic.

Le processus de démarrage a été interrompu,
empêchant l'accès à l'installateur.

Message d'erreur observé :

```text
Kernel panic - not syncing: Attempted to kill init!
exitcode=0x00007f00
```

## 3. Compréhension du problème

Un Kernel Panic survient lorsque le kernel Linux
rencontre une situation critique qui l'empêche
de poursuivre son fonctionnement normalement.

Dans cet incident, le message indique que
le processus d'initialisation PID 1
s'est terminé de manière inattendue.

Le processus PID 1 joue un rôle essentiel
dans l'initialisation du système.

Sa terminaison peut entraîner un Kernel Panic.

## 4. Hypothèses de diagnostic

Plusieurs causes possibles ont été identifiées.

| Hypothèse                                       | Priorité |
| ----------------------------------------------- | -------- |
| Modèle de CPU virtuel incompatible              | Élevée   |
| Mémoire insuffisante                            | Moyenne  |
| Image ISO corrompue                             | Faible   |
| Configuration matérielle virtuelle incompatible | Moyenne  |

Le premier serveur RHEL fonctionnant correctement
sur le même hyperviseur, une différence entre
les configurations des deux VM constituait
une piste de diagnostic pertinente.

## 5. Analyse de la compatibilité CPU

RHEL 10 sur architecture x86-64 nécessite
un processeur compatible avec le niveau
de microarchitecture x86-64-v3.

Un hyperviseur peut présenter au système invité
un modèle de CPU virtuel qui ne possède pas
toutes les fonctionnalités du processeur physique.

Le serveur physique utilise un processeur
Intel Core i7-8700 compatible avec x86-64-v3.

Dans Proxmox, le type de CPU host permet
d'exposer davantage de fonctionnalités
du processeur physique à la machine virtuelle.

## 6. Procédure de diagnostic

La procédure proposée était la suivante :

1. Arrêter la machine virtuelle concernée.
2. Examiner sa configuration matérielle.
3. Comparer sa configuration avec celle
   du premier serveur fonctionnel.
4. Vérifier le type de processeur virtuel.
5. Sélectionner le type host si nécessaire.
6. Redémarrer la machine virtuelle.
7. Vérifier le démarrage de l'installateur.
8. Poursuivre l'installation de RHEL.

Chemin dans Proxmox :

Hardware > Processors > Edit > Type

Configuration CPU recommandée pour ce laboratoire :

- Sockets : 1
- Cores : 2
- CPU type : host

## 7. Résolution

L'installation de RHEL sur la seconde
machine virtuelle a ensuite réussi.

Le serveur a pu être démarré et configuré.

La compatibilité du CPU virtuel constituait
l'hypothèse principale du diagnostic.

Toutefois, la modification exacte ayant
résolu l'incident n'a pas été enregistrée.

La cause racine reste donc non confirmée.

## 8. Validation après résolution

Les vérifications suivantes permettent
de contrôler le fonctionnement du système :

```bash
cat /etc/redhat-release
lscpu
hostnamectl
free -h
lsblk
```

Vérification des messages du kernel :

```bash
sudo journalctl -k -b --no-pager
```

Identification des erreurs critiques
du démarrage actuel :

```bash
sudo journalctl -b -p err --no-pager
```

Le serveur secondaire a ensuite été
intégré à l'infrastructure.

## 9. Mesures préventives

- Vérifier les exigences matérielles du système
  avant de créer une VM.
- Choisir un modèle de CPU virtuel compatible.
- Comparer les configurations avec une VM
  fonctionnelle lorsque cela est possible.
- Vérifier l'intégrité des images ISO.
- Documenter chaque modification.
- Modifier un seul paramètre à la fois
  pendant le diagnostic.
- Créer des snapshots après validation
  des configurations fonctionnelles.

## 10. Compétences développées

- Diagnostic des incidents de démarrage Linux.
- Compréhension du rôle du kernel.
- Compréhension du processus PID 1.
- Analyse de la compatibilité CPU.
- Administration des ressources virtuelles.
- Dépannage des machines virtuelles Proxmox.
- Vérification des journaux système.
- Documentation des incidents techniques.

## 11. Leçons retenues

Un processeur physique compatible ne garantit
pas automatiquement que le processeur présenté
à une machine virtuelle possède les mêmes
fonctionnalités.

Il est également important de distinguer
une hypothèse de diagnostic d'une cause
racine effectivement démontrée.

## 12. Références

- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10
- https://pve.proxmox.com/pve-docs/
