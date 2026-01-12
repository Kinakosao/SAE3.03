---
title: "Semaine 5 - Migration vers l'architecture finale distribuée"
author:
  - LEMAIRE Mano
  - HANQUART Benjamin
subtitle: "Déploiement sur 4 VMs avec reverse proxy et base de données externalisée"
---

# Contexte et objectifs

Cette semaine, nous procédons à une refonte majeure de l'architecture pour la faire évoluer vers un modèle distribué, plus robuste et sécurisé. L'objectif est de **séparer chaque service sur sa propre machine virtuelle (VM)**, conformément aux bonnes pratiques de production.

Cette migration est motivée par les limites de notre architecture précédente (mono-VM), notamment en termes de sécurité (pas d'isolation), de maintenance et de scalabilité.

## Travaux réalisés

- [x] Conception d'une architecture cible sur 4 VMs.
- [x] Création et configuration réseau des nouvelles VMs (`db`, `element`, `rproxy`).
- [x] Réinstallation de Synapse sur une VM vierge (`matrix`).
- [x] Migration de la base de données PostgreSQL vers une VM dédiée (`db`).
- [x] Déploiement d'Element sur une VM dédiée (`element`).
- [x] Configuration d'un reverse proxy Nginx sur une VM dédiée (`rproxy`) avec routage par nom d'hôte.
- [x] Tests de validation de l'architecture complète.

---

# 1. Description de l'architecture cible

L'architecture finale est distribuée sur **quatre machines virtuelles** distinctes, chacune avec un rôle unique.

| VM | Hostname | IP (exemple) | Services | Rôle |
|---|---|---|---|---|
| **VM 1** | `db` | `10.42.xx.2` | PostgreSQL | Base de données dédiée. |
| **VM 2** | `matrix`| `10.42.xx.1` | Synapse | Serveur homeserver Matrix. |
| **VM 3** | `element`| `10.42.xx.4` | Nginx | Serveur web pour les fichiers statiques d'Element. |
| **VM 4** | `rproxy` | `10.42.xx.5` | Nginx | Reverse Proxy, point d'entrée unique de l'infrastructure. |

![Schéma de l'architecture finale](final.svg)

### Flux de communication

1.  Le **client** (navigateur) contacte le **reverse proxy** (`rproxy`) sur le port 9090.
2.  Si l'URL est `element.dattier.iutinfo.fr`, `rproxy` redirige la requête vers la VM `element`.
3.  Si l'URL est `matrix.dattier.iutinfo.fr`, `rproxy` redirige la requête vers la VM `matrix`.
4.  La VM `matrix` (Synapse) contacte la VM `db` pour lire/écrire en base de données.

---

# 2. Mise en œuvre de l'architecture

## 2.1 Préparation des VMs et du réseau

### 2.1.1 Nettoyage et création des VMs

Pour garantir un environnement propre, nous commençons par supprimer toute machine virtuelle existante qui pourrait entrer en conflit avec la nouvelle architecture. Ensuite, nous créons les quatre VMs nécessaires.

```bash
# Se connecter sur la machine de virtualisation (ex: dattier)
# Remplacer "phys" par le nom de la machine physique (ex: acajou)
login@phys$ vmiut supprimer db matrix element rproxy
login@phys$ vmiut creer matrix rproxy db element
login@phys$ vmiut demarrer db matrix element rproxy
```

### 2.1.2 Configuration de base (post-installation)

Sur chaque VM, une fois démarrée, nous réalisons les configurations de base :
1.  **Mise à jour du système** : `sudo apt update && sudo apt full-upgrade -y`
2.  **Configuration du nom d'hôte** : `sudo hostnamectl set-hostname <nom_vm>` (ex: `db`).
3.  **Configuration d'une adresse IP statique**.

Voici un exemple pour la VM `db` :

```bash
# /etc/network/interfaces sur la VM "db"
auto enp0s3
iface enp0s3 inet static
    address 10.42.xx.3 # 1 = matrix, 2 = rproxy , 3 = db , 4 = element
    netmask 255.255.0.0
    gateway 10.42.0.1
```

### 2.1.3 Résolution de noms inter-VMs

Pour que les VMs communiquent par leur nom, nous éditons le fichier `/etc/hosts` **sur chacune des 4 VMs**. Cela simplifie la configuration des services qui n'ont plus besoin de connaître les adresses IP des autres.

```bash
# Contenu à ajouter dans /etc/hosts sur les 4 VMs
10.42.xx.1    matrix
10.42.xx.2    db
10.42.xx.4    element
10.42.xx.5    rproxy
```

### 2.1.4 Accès SSH simplifié et sécurisé

Pour faciliter l'administration, nous configurons notre client SSH local (sur la machine physique) afin de nous connecter directement aux VMs par leur nom, via la machine de virtualisation.

Le fichier `~/.ssh/config` sur la machine physique est modifié comme ceci :
```
Host dattier
    User <votre_login_iut>
    Hostname dattier.iutinfo.fr

Host matrix
    User <votre_login_vm>
    Hostname 10.42.xx.1 
    ProxyJump dattier

Host rproxy
    User <votre_login_vm>
    Hostname 10.42.xx.5
    ProxyJump dattier

Host db
    User <votre_login_vm>
    Hostname 10.42.xx.2
    ProxyJump dattier

Host element
    User <votre_login_vm>
    Hostname 10.42.xx.4
    ProxyJump dattier
```

Une fois cette configuration en place, nous déployons notre clé SSH publique sur chaque VM pour une authentification sans mot de passe :
```bash
ssh-copy-id matrix
ssh-copy-id db
ssh-copy-id rproxy
ssh-copy-id element
```

---

## 2.2 Déploiement du serveur de base de données (`db`)

La procédure est similaire à celle du document précédent, mais il faut s'assurer que PostgreSQL écoute sur toutes les interfaces pour être joignable par la VM `matrix`.

1.  **Installation** : `apt install postgresql`
2.  **Configuration `postgresql.conf`** : `listen_addresses = '*'`
3.  **Configuration `pg_hba.conf`** : Ajouter une ligne pour autoriser la connexion depuis l'IP de la VM `matrix`.
    ```
    # TYPE  DATABASE        USER            ADDRESS                 METHOD
    host    matrix          matrix          10.42.xx.1/32           scram-sha-256
    ```
4.  **Création de l'utilisateur et de la base** : Un utilisateur et une base de données nommés `matrix` sont créés. L'utilisateur doit avoir un mot de passe sécurisé qui sera utilisé dans la configuration de Synapse.
    ```bash
    # Se connecter en tant que postgres
    sudo -u postgres psql
    
    # Créer l'utilisateur avec un mot de passe
    CREATE USER matrix WITH PASSWORD 'motdepasse_securise';
    
    # Créer la base de données avec les bons encodage et propriétaire
    CREATE DATABASE matrix
        ENCODING 'UTF8'
        LC_COLLATE='C'
        LC_CTYPE='C'
        TEMPLATE=template0
        OWNER matrix;
    ```
5.  **Restauration de la sauvegarde** (si migration, sinon inutile) : `psql matrix < backup.sql`

---

## 2.3 Déploiement de Synapse (`matrix`)

La VM `matrix` est vierge.

1.  **Installation** : Installation de Synapse en suivant la [documentation officielle](https://matrix-org.github.io/synapse/latest/setup/installation.html#matrixorg-packages).
2.  **Configuration `homeserver.yaml`** : C'est une étape critique.
    ```yaml
    # Le nom public du serveur, incluant le port du reverse proxy
    server_name: "matrix.dattier.iutinfo.fr:9090"

    # Configuration de la base de données externalisée
    database:
      name: psycopg2
      args:
        host: "db" # On utilise le nom d'hôte !
        port: 5432
        user: matrix
        password: "motdepasse_securise"
        database: matrix

    # Le listener n'écoute que sur son IP privée, sur le port 8008
    listeners:
      - port: 8008
        tls: false
        type: http
        x_forwarded: true # Crucial pour le reverse proxy
        bind_addresses: ['10.42.xx.1'] # IP de la VM matrix
        resources:
          - names: [client, federation]
    ```
3.  **Démarrage** : `systemctl start matrix-synapse`

---

## 2.4 Déploiement d'Element (`element`)

Cette VM ne fait que servir des fichiers statiques.

1.  **Installation** : `apt install nginx`
2.  **Déploiement des fichiers** : Copier les fichiers d'Element dans `/var/www/element`.
3.  **Configuration `config.json`** : Le client Element doit savoir comment joindre le homeserver via son nom **public**.
    ```json
    {
        "default_server_config": {
            "m.homeserver": {
                "base_url": "http://matrix.dattier.iutinfo.fr:9090",
                "server_name": "matrix.dattier.iutinfo.fr:9090"
            }
        },
        "brand": "Messagerie IUT"
    }
    ```
4.  **Configuration Nginx** : Un serveur Nginx très simple qui sert les fichiers sur le port 80.
    ```nginx
    # /etc/nginx/sites-available/default sur la VM "element"
    server {
        listen 80 default_server;
        root /var/www/element;
        index index.html;

        location / {
            try_files $uri $uri/ /index.html;
        }
    }
    ```

---

## 2.5 Déploiement du Reverse Proxy (`rproxy`)

C'est le chef d'orchestre de l'architecture.

1.  **Installation** : `apt install nginx`
2.  **Configuration Nginx avec Virtual Hosts** : Nous créons un fichier de configuration qui écoute sur le port `9090` et route les requêtes en fonction du nom d'hôte (`Host` header).

    ```nginx
    # /etc/nginx/sites-available/matrix-services sur la VM "rproxy"

    # Paramètres communs au reverse proxy
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
   
    # --- Element ---
    server {
        listen 9090;
        server_name element.dattier.iutinfo.fr;

        location / {
            proxy_pass http://element:80;
        }
    }

    # --- Synapse (Matrix) ---
    server {
        listen 9090;
        server_name matrix.dattier.iutinfo.fr;

        location / {
            proxy_pass http://matrix:8008;

            # WebSocket obligatoire pour Matrix
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }
    }
    ```
3.  **Activation** : On active le nouveau fichier de configuration et on désactive le site par défaut pour éviter les conflits.
    ```bash
    # Activer notre configuration
    sudo ln -s /etc/nginx/sites-available/matrix-services /etc/nginx/sites-enabled/matrix-services
    
    # Désactiver la configuration par défaut
    sudo rm /etc/nginx/sites-enabled/default
    
    # Tester la configuration et recharger Nginx
    sudo nginx -t && sudo systemctl reload nginx
    ```

---

# 3. Tests et validation

### Configuration du poste client

Pour que les tests fonctionnent depuis notre machine physique, il faut que celle-ci puisse résoudre les noms `matrix.dattier.iutinfo.fr` et `element.dattier.iutinfo.fr`. Nous modifions notre fichier `/etc/hosts` local (sur la machine physique, pas les VMs).

```
# /etc/hosts sur la machine physique de test
10.42.0.1    dattier # IP de la machine de virtualisation
10.42.xx.5   matrix.dattier.iutinfo.fr element.dattier.iutinfo.fr # IP de la VM rproxy
```
**Note** : Une redirection de port doit être faite sur la machine `dattier` pour que le port 9090 soit accessible depuis l'extérieur.

### Validation

1.  Accéder à `http://element.dattier.iutinfo.fr:9090`.
    - **Résultat attendu** : La page d'accueil d'Element s'affiche.
2.  Se connecter avec un utilisateur.
    - **Résultat attendu** : La connexion réussit. Les requêtes (`/_matrix/...`) sont correctement redirigées par `rproxy` vers `matrix` et Synapse répond.
3.  Envoyer un message.
    - **Résultat attendu** : Le message s'envoie et s'affiche. Synapse a bien écrit dans la base de données sur la VM `db`.

### Vérification des logs

- Les logs Nginx sur `rproxy` doivent montrer des requêtes arrivant sur le port 9090.
- Les logs Nginx sur `element` doivent montrer les requêtes redirigées par `rproxy`.
- Les logs de Synapse sur `matrix` doivent montrer les appels à l'API.
- Les logs de PostgreSQL sur `db` doivent montrer les requêtes de Synapse.

---

# 4. Synthèse

Nous avons réussi la migration vers une architecture distribuée, robuste et sécurisée. Chaque service est isolé dans sa propre VM, ce qui respecte les standards de production et facilite grandement la maintenance et les futures évolutions.

Cette nouvelle architecture, bien que plus complexe à mettre en place, offre une base saine pour l'ajout de nouvelles fonctionnalités comme la haute disponibilité, le monitoring ou le chiffrement HTTPS.