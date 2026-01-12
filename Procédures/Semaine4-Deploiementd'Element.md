---
title: "Semaine 4 - Déploiement et sécurisation via un reverse proxy"
author:
  - LEMAIRE Mano
  - HANQUART Benjamin
subtitle: "Installation du client web Element et configuration de Nginx"
---

# Contexte et objectifs

L'objectif de cette semaine est de déployer **Element Web**, le client de messagerie de référence pour l'écosystème Matrix. Ce déploiement s'accompagne de la mise en place d'un **reverse proxy avec Nginx**.

Cette étape est cruciale pour plusieurs raisons :
1.  **Centraliser l'accès** : Exposer plusieurs services (Synapse, Element, etc.) sur un port unique (typiquement le 80 ).
2.  **Sécuriser l'architecture** : Le reverse proxy agit comme un point de contrôle, masquant l'architecture interne et permettant de gérer le chiffrement (TLS/SSL) de manière centralisée.
3.  **Optimiser les performances** : Mise en cache du contenu statique, compression des données et répartition de charge.

## Travaux réalisés

- [x] Étude comparative et choix d'un serveur web (Nginx).
- [x] Installation et configuration de Nginx.
- [x] Déploiement de l'application web statique Element.
- [x] Configuration de Nginx en tant que reverse proxy pour le serveur Synapse.
- [x] Tests de validation de l'architecture complète.

---

# 1. Déploiement d'Element Web

Element Web est un client Matrix riche en fonctionnalités, entièrement basé sur des technologies web (HTML, CSS, JavaScript). Il communique avec le serveur Matrix (Synapse) via son API HTTP.

## 1.1 Choix du serveur web : Nginx, Apache et Caddy

Pour servir les fichiers statiques d'Element, un serveur web est nécessaire. Nous avons comparé les trois solutions les plus populaires.

| Critère | Nginx | Apache httpd | Caddy |
|---|---|---|---|
| **Performance (statique)** | ⭐⭐⭐⭐⭐ **Excellent**. Conçu pour servir des fichiers statiques avec une efficacité maximale. | ⭐⭐⭐⭐ **Très bon**, mais généralement moins performant que Nginx sous forte charge. | ⭐⭐⭐⭐⭐ **Excellent**. Très performant pour le contenu statique, similaire à Nginx. |
| **Consommation Mémoire**| ⭐⭐⭐⭐⭐ **Faible**. Architecture événementielle non bloquante, consomme peu de RAM par connexion. | ⭐⭐⭐ **Moyenne**. Crée des processus ou des threads pour chaque connexion, ce qui peut être gourmand. | ⭐⭐⭐⭐⭐ **Très faible**. Binaire unique écrit en Go, très économe en ressources. |
| **Configuration** | ⭐⭐⭐⭐ **Assez simple**. Syntaxe déclarative, claire et concise. | ⭐⭐⭐ **Complexe**. Utilise des fichiers `.htaccess` et une syntaxe plus verbeuse. | ⭐⭐⭐⭐⭐ **Extrêmement simple**. Caddyfile très intuitif et HTTPS automatique par défaut. |
| **Rôle de Reverse Proxy** | ⭐⭐⭐⭐⭐ **Natif et très performant**. C'est l'un de ses points forts. | ⭐⭐⭐⭐ **Bon**. Assuré par des modules comme `mod_proxy`, mais moins central à son design. | ⭐⭐⭐⭐⭐ **Natif et excellent**. Gestion TLS automatisée en faisant un choix de premier plan. |
| **Communauté/Docs** | Très active, excellente documentation. | Vénérable, communauté immense, très nombreuses ressources. | Communauté active, documentation moderne et claire. |

**Décision :** Bien que **Caddy** soit une alternative moderne très séduisante, notamment pour sa simplicité et son HTTPS automatique, nous choisissons **Nginx**. Sa maturité et sa présence massive dans les infrastructures existantes en font un choix plus conservateur et éprouvé. Ses performances pour le contenu statique, sa faible consommation de ressources et son excellente réputation en tant que reverse proxy en font le candidat idéal pour notre architecture.

---

## 1.2 Installation de Nginx

Installation standard via le gestionnaire de paquets `apt`.

```bash
# Installation de Nginx
user@matrix$ sudo apt update && sudo apt install nginx
```

Vérification que le service est bien démarré :

```bash
user@matrix$ sudo systemctl status nginx
● nginx.service - A high performance web server and reverse proxy
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2026-01-12 10:00:00 UTC; 1h ago
```

Un test avec `curl` sur l'adresse locale confirme que Nginx est fonctionnel.

```bash
user@matrix$ curl http://localhost
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
[...]
```

---

## 1.3 Déploiement d'Element Web

Nous téléchargeons la dernière version "release" d'Element depuis son dépôt GitHub.

```bash
# Se placer dans le répertoire temporaire
user@matrix$ cd /tmp

# Télécharger l'archive (remplacer par la dernière version stable)
user@matrix$ wget https://github.com/element-hq/element-web/releases/download/v1.11.50/element-v1.11.50.tar.gz
```

Nous extrayons ensuite l'archive dans le répertoire `/var/www`, qui est le répertoire standard pour le contenu web servi par Nginx.

```bash
# Extraire les fichiers dans /var/www
user@matrix$ sudo tar -xzf element-v1.11.50.tar.gz -C /var/www/

# Renommer pour une gestion plus simple
user@matrix$ sudo mv /var/www/element-v1.11.50 /var/www/element
```

---

## 1.4 Configuration d'Element Web

Element a besoin de savoir à quel serveur Matrix (homeserver) se connecter.

```bash
# Créer le fichier de configuration à partir de l'exemple fourni
user@matrix$ sudo cp /var/www/element/config.sample.json /var/www/element/config.json
```

Modification du fichier `config.json` pour pointer vers notre instance Synapse.

```json
{
    "default_server_config": {
        "m.homeserver": {
            "base_url": "http://10.42.xx.1:8008",
            "server_name": "matrix.iutinfo.fr"
        }
    },
    "brand": "Messagerie de l'IUT",
    "showLabsSettings": true
}
```

- **`base_url`** : C'est l'adresse technique que le client Element (dans son navigateur) utilisera pour contacter l'API de Synapse.
- **`server_name`** : C'est l'identifiant logique du serveur, utilisé dans les identifiants Matrix (ex: `@utilisateur:matrix.iutinfo.fr`).

---

# 2. Configuration de Nginx en Reverse Proxy

Nous allons maintenant configurer Nginx pour servir Element et rediriger les requêtes de l'API Matrix vers Synapse.

## 2.1 Principes du Reverse Proxy

Le reverse proxy agira comme un **guichet unique**. Toutes les requêtes arriveront sur Nginx (port 80), qui les redirigera ensuite vers le bon service en interne :
- Les requêtes pour l'application web (`/`) iront vers le dossier `/var/www/element`.
- Les requêtes pour l'API Matrix (`/_matrix`) iront vers le service Synapse (port 8008).


## 2.2 Configuration unifiée pour Nginx

Nous créons un seul fichier de configuration Nginx qui gère à la fois Element et Synapse.

```bash
user@matrix$ sudo nano /etc/nginx/sites-available/matrix
```

Contenu de `/etc/nginx/sites-available/matrix` :

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    
    server_name matrix.iutinfo.fr;

    # === Servir Element Web ===
    # Racine du site : là où se trouvent les fichiers d'Element
    root /var/www/element;
    index index.html;

    # Bloc "location" principal pour les fichiers d'Element
    # try_files est crucial pour les applications web modernes (Single Page Application)
    # Il essaie de trouver le fichier demandé, sinon renvoie sur index.html
    # pour que le routage côté client prenne le relais.
    location / {
        try_files $uri $uri/ /index.html;
    }

    # === Reverse Proxy pour l'API Synapse ===
    # Toutes les URLs commençant par /_matrix sont des appels à l'API
    location /_matrix {
        # Redirection vers le service Synapse qui écoute sur le port 8008
        proxy_pass http://localhost:8008;
        
        # Headers pour transmettre les informations du client original à Synapse
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $host;
        
        # Support nécessaire pour les WebSockets (utilisés pour la synchronisation temps réel)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        # Augmenter le timeout pour les requêtes longues (initial sync)
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;
    }
}
```

### Activation de la configuration

```bash
# Supprimer le site par défaut pour éviter les conflits
user@matrix$ sudo rm /etc/nginx/sites-enabled/default

# Activer notre nouvelle configuration
user@matrix$ sudo ln -s /etc/nginx/sites-available/matrix /etc/nginx/sites-enabled/

# Tester la syntaxe de la configuration
user@matrix$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful

# Appliquer la nouvelle configuration
user@matrix$ sudo systemctl reload nginx
```

---

## 2.3 Ajustements de configuration

### Element : Utiliser le Reverse Proxy

Le client Element doit maintenant contacter Nginx (port 80) et non plus Synapse directement.

```bash
user@matrix$ sudo nano /var/www/element/config.json
```

```json
{
    "default_server_config": {
        "m.homeserver": {
            // On retire le port :8008, la requête se fera sur le port par défaut (80)
            "base_url": "http://10.42.xx.1", 
            "server_name": "matrix.iutinfo.fr"
        }
    },
    ...
}
```

### Synapse : Écouter localement

Pour des raisons de sécurité, Synapse ne doit plus être accessible depuis l'extérieur, seul Nginx doit pouvoir lui parler.

```bash
user@matrix$ sudo nano /etc/matrix-synapse/homeserver.yaml
```

```yaml
listeners:
  - port: 8008
    tls: false
    type: http
    # Indique à Synapse de faire confiance aux headers X-Forwarded-* de Nginx
    x_forwarded: true
    # Synapse n'écoute que sur l'interface locale (localhost)
    bind_addresses: ['127.0.0.1']
    
    resources:
      - names: [client, federation]
        compress: false
```

- **`x_forwarded: true`** : Indispensable. Permet à Synapse de connaître la véritable adresse IP du client.
- **`bind_addresses: ['127.0.0.1']`** : Mesure de sécurité. Le port 8008 n'est plus exposé sur le réseau, seul Nginx (tournant sur la même machine) peut y accéder.

Redémarrage de Synapse pour appliquer les changements :
```bash
user@matrix$ sudo systemctl restart matrix-synapse
```

---

# 3. Tests et validation

La dernière étape consiste à vérifier que l'ensemble de l'architecture est fonctionnel.

### Test de connexion

Nous utilisons un tunnel SSH pour accéder au serveur depuis notre machine locale. La commande est légèrement différente car on vise le port 80 (Nginx) et non plus 8080.

```bash
# Tunnel SSH : le port local 8080 est redirigé vers le port 80 du serveur distant
login@phys$ ssh -L 8080:10.42.xx.1:80 dattier.iutinfo.fr
```

En accédant à `http://localhost:8080` dans un navigateur :
- **Element Web se charge** : Nginx sert correctement les fichiers statiques.
- **La page de connexion s'affiche** : Le routage interne d'Element fonctionne.
- **La connexion au compte `@user:matrix.iutinfo.fr` réussit** : Nginx redirige bien les appels API vers Synapse.
- **L'envoi et la réception de messages sont instantanés** : Les WebSockets fonctionnent à travers le proxy.

### Vérification des logs

Les logs de Nginx (`/var/log/nginx/access.log`) montrent bien les requêtes `/` et `/_matrix`.

---

# Synthèse de la semaine

| Composant | Statut | Détails |
|---|---|---|
| **Nginx** | ✅ **Opérationnel** | Installé, configuré et actif. |
| **Element Web**| ✅ **Déployé** | Servi par Nginx sur le port 80. |
| **Reverse Proxy** | ✅ **Fonctionnel** | Nginx redirige les appels `/` vers Element et `/_matrix` vers Synapse. |
| **Sécurité**| 👍 **Améliorée** | Synapse n'est plus exposé directement. L'accès est centralisé via Nginx. |

Cette semaine, nous avons mis en place une architecture web robuste et standard. Le reverse proxy Nginx est une brique essentielle qui nous servira de base pour les futures évolutions, notamment l'ajout du chiffrement TLS (HTTPS).

Nous avons maintenant toutes les clés en main pour réaliser l'architecture finale : [Semaine 5 - Architecture finale](Semaine5-Architecturefinale.md)