---
title: "Semaine 1 - Présentation générale et mise en place"
author:
  - LEMAIRE Mano
  - HANQUART Benjamin
---

# Contexte et objectifs

Cette procédure documente la mise en place de l'infrastructure nécessaire au déploiement d'un serveur Matrix (implémentation Synapse) avec le client Element Web sur une machine virtuelle, conformément aux exigences de la semaine 1.

## Travaux réalisés

- [x] Accès SSH à la machine de virtualisation `dattier.iutinfo.fr`
- [x] Configuration d'une authentification par clés ED25519
- [x] Création et démarrage de la machine virtuelle `matrix`
- [x] Configuration réseau statique
- [x] Mise à jour du système
- [x] Installation de certains outils

**Informations importantes :**

| Élément | Valeur |
|---------|--------|
| Machine de virtualisation | `dattier.iutinfo.fr` |
| Plage IP attribuée | `10.42.xx.1-254` |
| Adresse IP de la VM | `10.42.xx.1` |

---

# 1. Connexion sécurisée à la machine de virtualisation {#connexion-distance}

## 1.1 Première connexion SSH

Nous avons établi une première connexion SSH à la machine de virtualisation :

```bash
login@phys$ ssh prenom.nom.etu@dattier.iutinfo.fr
```

Lors de la première connexion, SSH a demandé de confirmer l'empreinte de la clé du serveur :

```
The authenticity of host 'dattier.iutinfo.fr (172.18.48.20)' can't be established.
ED25519 key fingerprint is SHA256:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Après vérification de l'empreinte, nous avons validé par `yes`. La connexion à réussi après la saisie du mot de passe étudiant.

Connexion établie avec succès :

```bash
login@virtu:~$
```

---

## 1.2 Configuration de l'authentification par clés SSH

Pour sécuriser et faciliter les connexions futures, nous avons mis en place une authentification par clés cryptographiques plutôt que par mot de passe.

### Génération de la paire de clés ED25519

Nous avons généré une paire de clés sur la machine physique en utilisant l'algorithme ED25519 (recommandé pour sa sécurité et sa performance) :

```bash
login@phys$ ssh-keygen -t ed25519 -C "prenom.nom.etu"
```

La clé privée a été enregistrée dans `~/.ssh/id_ed25519` (emplacement par défaut) et protégée par une passphrase forte. La clé publique correspondante se trouve dans `~/.ssh/id_ed25519.pub`.

Sortie de la génération :

```
Your identification has been saved in /home/prenom.nom/.ssh/id_ed25519
Your public key has been saved in /home/prenom.nom/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX prenom.nom.etu
```

### Déploiement de la clé publique

Nous avons copié la clé publique sur le serveur de virtualisation :

```bash
login@phys$ ssh-copy-id dattier.iutinfo.fr
```

Résultat :

```
Number of key(s) added: 1
```

### Test de l'authentification par clé

Après reconnexion, l'authentification s'effectue désormais par la clé privée (seule la passphrase de la clé est demandée) :

```bash
login@phys$ ssh dattier.iutinfo.fr
login@virtu:~$ whoami
login
```

---

# 2. Création et configuration de la machine virtuelle {#creer-gerer-vm}

## 2.1 Création de la VM

La machine de virtualisation dispose de l'outil `vmiut` pour gérer les VMs. Nous avons créé une machine virtuelle nommée `matrix` :

```bash
login@virtu$ vmiut creer matrix
```

Résultat :

```
Virtual machine 'test' is created and registered.
UUID: 94864f11-1f0c-4bbd-bb3c-ca1320e02d0f
Settings file: '/datas/virtual_machine/infoetu/prenom.nom.etu/matrix/matrix.vbox'
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Clone medium created in format 'VMDK'. UUID: e8000049-ce5f-4197-bc58-05c53ae1918d
# Paramètres vmiut
MACHINE=matrix
VBOXES=/datas/virtual_machine/infoetu/prenom.nom.etu
RESEAU=vboxtap0
MEMOIRE=1024
VRDEPORT=12250-12259
MODELE=/datas/virtual_machine/public/vm/bookworm-12.12.vdi
HOTE=dattier

# Paramètres VirtualBox
name=matrix
uuid=94864f11-1f0c-4bbd-bb3c-ca1320e02d0f
path=/datas/virtual_machine/infoetu/prenom.nom.etu/matrix
vbox=/datas/virtual_machine/infoetu/prenom.nom.etu/matrix/matrix.vbox
disk=/datas/virtual_machine/infoetu/prenom.nom.etu/matrix/disque.vmdk
memory=1024
etat=poweroff
vrdeport=-1
nic1=bridged
mac1=08:00:27:57:63:1c
ip-potentielle1=

```

Vérification de la création :

```bash
login@virtu$ vmiut info matrix
```

Sortie :

```
# Paramètres vmiut
MACHINE=matrix
VBOXES=/usr/local/virtual_machine/infoetu/prenom.nom.etu
RESEAU=vboxtap0
MEMOIRE=1024
VRDEPORT=12250-12259
MODELE=/datas/virtual_machine/public/vm/bookworm-12.12.vdi
HOTE=dattier

# Paramètres VirtualBox
name=matrix
uuid=39df83e7-176a-4156-8c5c-7b4c7c61a582
path=/datas/virtual_machine/infoetu/prenom.nom.etu/matrix
vbox=/datas/virtual_machine/infoetu/prenom.nom.etu/matrix/matrix.vbox
disk=/datas/virtual_machine/infoetu/prenom.nom.etu/matrix/disque.vmdk
memory=1024
etat=poweroff
vrdeport=-1
nic1=bridged
mac1=08:00:27:63:a1:e8
ip-potentielle1=

```

---

## 2.2 Démarrage de la VM

Démarrage de la VM :

```bash
login@virtu$ vmiut demarrer matrix
```

Résultat :

```
Waiting for VM "matrix" to power on...
VM "matrix" has been successfully started.
```

Vérification de l'état :

```bash
login@virtu$ vmiut info matrix
```

```
# Paramètres vmiut
MACHINE=matrix
VBOXES=/usr/local/virtual_machine/infoetu/prenom.nom.etu
RESEAU=vboxtap0
MEMOIRE=1024
VRDEPORT=12250-12259
MODELE=/datas/virtual_machine/public/vm/bookworm-12.12.vdi
HOTE=dattier

# Paramètres VirtualBox
name=matrix
uuid=39df83e7-176a-4156-8c5c-7b4c7c61a582
path=/datas/virtual_machine/infoetu/prenom.nom.etu/matrix
vbox=/datas/virtual_machine/infoetu/prenom.nom.etu/matrix/matrix.vbox
disk=/datas/virtual_machine/infoetu/prenom.nom.etu/matrix/disque.vmdk
memory=1024
etat=running
vrdeport=12250
nic1=bridged
mac1=08:00:27:63:a1:e8
ip-potentielle1=
```

On remarque bien que la VM est en train de s'exécuter.

---

## 2.3 Connexion SSH à la VM

Première connexion à la VM depuis la machine de virtualisation :

```bash
login@virtu$ ssh root@10.42.xx.1
```

L'empreinte de la clé du serveur a été validée lors du message :

```
The authenticity of host '10.42.xx.1 (10.42.xx.1)' can't be established.
ED25519 key fingerprint is SHA256:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Connexion établie avec le compte `root` :

```
root@matrix:~#
```

---

## 2.4 Configuration de l'accès direct depuis la machine physique

Pour permettre une connexion directe depuis la machine physique, nous avons copié notre clé publique sur la VM :

```bash
login@phys$ ssh-copy-id root@10.42.xx.1
```

Résultat :

```
Number of key(s) added: 1
```

La connexion SSH depuis la machine physique est désormais possible sans rebond via la machine de virtualisation.

---

# 3. Mise à jour et installation d'outils {#configurer-vm}

## 3.1 Mise à jour du système

Mise à jour complète du système pour des raisons de sécurité :

```bash
root@matrix# apt update && apt full-upgrade
```

Sortie (système déjà à jour dans notre cas) :

```
Reading package lists... Done
Building dependency tree... Done
0 upgraded, 0 newly installed, 0 removed packages.
```

---

## 3.2 Installation d'outils essentiels

```bash
root@matrix# apt install vim less tree rsync
```

Sortie de l'installation :

```
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following NEW packages will be installed:
  less rsync tree vim
0 upgraded, 4 newly installed, 0 to remove and 0 not upgraded.
Need to get 2,543 kB of archives.
After this operation, 11.2 MB of additional disk space will be used.
[...]
Setting up vim (2:9.0.1378-2) ...
Setting up tree (2.1.0-1) ...
Setting up rsync (3.2.7-1) ...
Setting up less (590-2) ...
```

### Vérification

Testez que chaque outil est bien installé :

```bash
root@matrix# vim --version
root@matrix# less --version
root@matrix# tree --version
root@matrix# rsync --version
```

---

# 4. Optimisation : configuration avancée SSH {#trucs-en-plus}

Pour faciliter davantage l'utilisation quotidienne de SSH, nous avons configuré le client SSH de la machine physique via le fichier `$HOME/.ssh/config`.

## Configuration du fichier `~/.ssh/config`

Nous avons créé ce fichier avec les paramètres suivants :

```
# Alias pour la machine de virtualisation
Host virt
    HostName dattier.iutinfo.fr
    User prenom.nom.etu

# Alias pour la VM matrix via ProxyJump
Host vm
    HostName 10.42.xx.1
    User root
    ProxyJump virt
```

### Explications

**Alias `virt` :**

- `HostName dattier.iutinfo.fr` : définit le serveur réel
- `User prenom.nom.etu` : connexion en tant qu'étudiant

**Alias `vm` :**

- `HostName 10.42.xx.1` : adresse IP de la VM
- `User root` : connexion directe en tant que root
- `ProxyJump virt` : se connecte d'abord à `virt`, puis automatiquement à la VM

### Utilisation

Avec cette configuration, les commandes suivantes sont équivalentes :

```bash
# Connexion à la machine de virtualisation
login@phys$ ssh virt
# équivalent à : ssh dattier.iutinfo.fr

# Connexion directe à la VM depuis la machine physique
login@phys$ ssh vm
# équivalent à : ssh -J dattier.iutinfo.fr root@10.42.xx.1
```

### Avantages

- **Simplicité** : commandes plus courtes et mémorables
- **Efficacité** : connexion transparente à la VM en un seul saut

## Vérification finale

Pour vérifier que tout fonctionne correctement :

```bash
# Depuis la machine physique
login@phys$ ssh virt
login@virtu$ exit

login@phys$ ssh vm
root@matrix# whoami
root
root@matrix# exit
```

---

L'environnement de travail est maintenant prêt pour la suite du projet : [Semaine 2 - Configuration de PostgreSQL](Procédures/Semaine 2 - Configuration PostgreSQL.md)