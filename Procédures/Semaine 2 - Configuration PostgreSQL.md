---
title: "Semaine 2 - Fin de configuration et mise en place d'un premier service"
author:
  - LEMAIRE Mano
  - HANQUART Benjamin
---

# Contexte et objectifs

Cette procédure documente la finalisation de la configuration de la machine virtuelle et l'installation d'un serveur de base de données PostgreSQL, nécessaire au fonctionnement de Synapse.

## Travaux réalisés

- [x] Modification du hostname de la VM en `matrix`
- [x] Installation et configuration de `sudo`
- [x] Installation de PostgreSQL
- [x] Configuration d'une base de données pour Synapse

---

# 1. Configuration du nom de machine {#changement-hostname}

Pour une meilleure identification de la machine virtuelle, nous avons modifié son hostname pour qu'elle s'appelle `matrix`.

## 1.1 Modification du fichier `/etc/hostname`

```bash
root@matrix# nano /etc/hostname
```

Contenu du fichier :

```
matrix
```

## 1.2 Modification du fichier `/etc/hosts`

Nous avons édité le fichier `/etc/hosts` pour associer le hostname à l'adresse locale :

```bash
root@matrix# nano /etc/hosts
```

Contenu modifié :

```
127.0.0.1       localhost
127.0.1.1       matrix

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

**Note :** La configuration réseau dans `/etc/network/interfaces` a déjà été effectuée lors de la [semaine 1](Procédures/Semaine%1%-%Mise%en%place.md).

## 1.3 Vérification

```bash
root@matrix# ping matrix
PING matrix (127.0.1.1) 56(84) bytes of data.
64 bytes from matrix (127.0.1.1): icmp_seq=1 ttl=64 time=0.040 ms
64 bytes from matrix (127.0.1.1): icmp_seq=2 ttl=64 time=0.065 ms
```

Après redémarrage, le prompt affiche correctement :

```
root@matrix:~#
```

---

# 2. Installation et configuration de `sudo` {#installation-sudo}

Pour éviter de travailler systématiquement en tant que `root`, nous avons installé et configuré `sudo`.

## 2.1 Installation

```bash
root@matrix# apt install sudo
```

Sortie :

```
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following NEW packages will be installed:
  sudo
0 upgraded, 1 newly installed, 0 to remove and 0 not upgraded.
```

## 2.2 Configuration de l'utilisateur `user`

Nous avons ajouté l'utilisateur `user` au groupe `sudo` :

```bash
root@matrix# usermod -aG sudo user
```

Vérification de l'appartenance au groupe :

```bash
root@matrix# groups user
user : user sudo
```

## 2.3 Test de fonctionnement

Après reconnexion avec l'utilisateur `user` :

```bash
user@matrix$ sudo whoami
[sudo] password for user:
root
```

**Justification :** L'utilisation de `sudo` permet une traçabilité des actions administratives tout en limitant les risques liés à l'utilisation permanente du compte `root`.

---

# 3. Installation et configuration de PostgreSQL {#installation-postgresql}

Synapse nécessite une base de données pour stocker les messages, utilisateurs et métadonnées. PostgreSQL a été choisi pour sa robustesse et ses performances.

## 3.1 Installation

Installation du serveur PostgreSQL :

```bash
user@matrix$ sudo apt install postgresql
```

Sortie :

```
Reading package lists... Done
Building dependency tree... Done
The following additional packages will be installed:
  libpq5 postgresql-client-15 postgresql-common
Suggested packages:
  postgresql-doc-15
The following NEW packages will be installed:
  libpq5 postgresql postgresql-15 postgresql-client-15
0 upgraded, 7 newly installed, 0 to remove and 0 not upgraded.
```

Vérification du statut du service :

```bash
user@matrix$ sudo systemctl status postgresql
● postgresql.service - PostgreSQL RDBMS
     Loaded: loaded (/lib/systemd/system/postgresql.service; enabled)
     Active: active (exited)
```

---

## 3.2 Création de l'utilisateur et de la base pour Synapse

Nous nous sommes connectés à PostgreSQL avec l'utilisateur `postgres` pour créer l'utilisateur et la base :

```bash
user@matrix$ sudo -u postgres psql
```

### Création de l'utilisateur `matrix`

```sql
postgres=# CREATE USER matrix WITH PASSWORD 'motdepasse_securise';
CREATE ROLE
```

**Note :** Dans un environnement de production, nous utiliserions un mot de passe fort généré aléatoirement.

Vérification de la création :

```sql
postgres=# \du
                                   List of roles
 Role name |                         Attributes                         
-----------+------------------------------------------------------------
 matrix    |
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS
```

### Création de la base de données `matrix`

```sql
postgres=# CREATE DATABASE matrix
    ENCODING 'UTF8'
    LC_COLLATE='C'
    LC_CTYPE='C'
    TEMPLATE=template0
    OWNER matrix;
CREATE DATABASE
```

**Justifications :**
- `ENCODING 'UTF8'` : support complet des caractères Unicode
- `LC_COLLATE='C'` et `LC_CTYPE='C'` : tri et classement déterministes, recommandés par Synapse
- `TEMPLATE=template0` : garantit une base vierge sans contamination locale
- `OWNER matrix` : l'utilisateur matrix possède la base

### Vérification

Liste des bases de données :

```sql
postgres=# \l
                                  List of databases
   Name    |  Owner   | Encoding | Collate | Ctype |   Access privileges   
-----------+----------+----------+---------+-------+-----------------------
 matrix    | matrix   | UTF8     | C       | C     | 
 postgres  | postgres | UTF8     | C.UTF-8 | C.UTF-8 | 
 template0 | postgres | UTF8     | C.UTF-8 | C.UTF-8 | =c/postgres          +
           |          |          |         |       | postgres=CTc/postgres
 template1 | postgres | UTF8     | C.UTF-8 | C.UTF-8 | =c/postgres          +
           |          |          |         |       | postgres=CTc/postgres
```

Sortie de PostgreSQL :

```sql
postgres=# \q
```

---

## 3.3 Test de connexion

Nous avons testé la connexion à la base de données depuis l'utilisateur `user` :

```bash
user@matrix$ psql -h localhost -U matrix -d matrix
Password for user matrix:
psql (15.x)
Type "help" for help.

matrix=>
```

La connexion fonctionne correctement. Sortie :

```sql
matrix=> \q
```

---

# Notes techniques et difficultés rencontrées

## Changement du hostname

**Tentative initiale :** Utilisation de la commande `hostname matrix` directement.

**Problème :** Cette méthode n'est pas persistante. Après redémarrage, le nom revenait à `debian`.

**Solution adoptée :** Modification du fichier `/etc/hostname` pour rendre le changement permanent.

## Création de l'utilisateur PostgreSQL

**Premières tentatives :**

```bash
user@matrix$ sudo createuser matrix
```

**Problème :** Cette commande a échoué car `createuser` est un outil client PostgreSQL qui nécessite une connexion au serveur.

**Deuxième tentative :**

```bash
user@matrix$ sudo -u postgres createuser matrix
```

**Problème :** Cette commande a créé l'utilisateur, mais nous avons réalisé qu'il fallait également créer une base de données et configurer les permissions correctement.

**Solution finale :** Connexion directe à PostgreSQL via `psql` pour créer proprement l'utilisateur et la base avec les bonnes options, comme pour l'encodage.

---

La machine virtuelle est maintenant prête pour l'installation de Synapse : [Semaine 3 - Installation de Synapse](Procédures/Semaine%3%-%Installation%de%Synapse.md)