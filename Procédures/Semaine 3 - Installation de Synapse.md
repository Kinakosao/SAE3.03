---
title: "Semaine 3 - Installation et configuration de Synapse"
author:
  - LEMAIRE Mano
  - HANQUART Benjamin
---

# Contexte et objectifs

Cette procédure documente l'installation et la configuration du serveur Matrix Synapse, le cœur du système de messagerie.

## Travaux réalisés

- [x] Test d'accès HTTP depuis la machine physique
- [x] Installation de Synapse
- [x] Configuration de l'accès distant
- [x] Connexion de Synapse à PostgreSQL
- [x] Création d'utilisateurs Matrix
- [x] Test de connexion avec Element Web

---

# 1. Accès à un service HTTP sur la VM {#acces-http}

Avant d'installer Synapse, nous avons vérifié que nous pouvions accéder à un service HTTP sur la VM depuis la machine physique.

## 1.1 Installation d'un serveur web de test

Installation de nginx et curl :

```bash
user@matrix$ sudo apt install nginx curl
user@matrix$ systemctl status nginx
```

Le service s'est installé et est actif (**active (running)**).

Test depuis la VM :

```bash
user@matrix$ curl http://localhost
```

La page d'accueil par défaut de nginx s'affiche, confirmant que le service écoute bien sur la VM.

---

## 1.2 Configuration de l'accès depuis la machine physique

Pour accéder au service depuis la machine physique, nous avons utilisé un tunnel SSH.

Configuration dans `~/.ssh/config` :

```
Host virt
  HostName dattier.iutinfo.fr
  User prenom.nom.etu

Host matrix
  HostName dattier.iutinfo.fr
  LocalForward 8008 10.42.xx.1:8008
```

Utilisation :

```bash
login@phys$ ssh matrix
```

Puis accès à `http://localhost:8008` dans le navigateur. La page de test s'affiche correctement.

**Justification :** Cette méthode permet d'accéder aux services de la VM sans exposer directement les ports sur le réseau public.

---

# 2. Installation de Synapse {#installation-synapse}

## 2.1 Ajout du dépôt officiel et installation

Ajout du dépôt Matrix.org :

```bash
user@matrix$ sudo apt install -y lsb-release wget apt-transport-https
user@matrix$ sudo wget -O /usr/share/keyrings/matrix-org-archive-keyring.gpg \
    https://packages.matrix.org/debian/matrix-org-archive-keyring.gpg
user@matrix$ echo "deb [signed-by=/usr/share/keyrings/matrix-org-archive-keyring.gpg] \
    https://packages.matrix.org/debian/ $(lsb_release -cs) main" | \
    sudo tee /etc/apt/sources.list.d/matrix-org.list
user@matrix$ sudo apt update
user@matrix$ sudo apt install matrix-synapse-py3
```

Lors de l'installation, le système demande le nom du serveur. Nous avons saisi :

```
matrix.iutinfo.fr
```

Vérification du service :

```bash
user@matrix$ sudo systemctl status matrix-synapse
● matrix-synapse.service - Synapse Matrix homeserver
     Loaded: loaded (/lib/systemd/system/matrix-synapse.service; enabled)
     Active: active (running)
```

---

## 2.2 Configuration de l'accès distant

Par défaut, Synapse n'écoute que sur localhost. Modification de la configuration :

```bash
user@matrix$ sudo nano /etc/matrix-synapse/homeserver.yaml
```

Section `listeners` modifiée :

```yaml
listeners:
  - port: 8008
    tls: false
    type: http
    x_forwarded: true
    bind_addresses: ['0.0.0.0']
    
    resources:
      - names: [client, federation]
        compress: false
```

**Justification :** `bind_addresses: ['0.0.0.0']` permet au serveur d'écouter sur toutes les interfaces réseau.

Redémarrage du service :

```bash
user@matrix$ sudo systemctl restart matrix-synapse
user@matrix$ sudo systemctl status matrix-synapse
```

---

## 2.3 Configuration pour réseau privé

Notre VM étant dans un réseau privé, nous avons ajusté la configuration :

```bash
user@matrix$ sudo nano /etc/matrix-synapse/homeserver.yaml
```

Ajout :

```yaml
# Configuration pour réseau privé
public_baseurl: "http://10.42.xx.1:8008/"
```

**Justifications :**
- `public_baseurl` définit l'URL publique du serveur pour les clients
- La fédération est désactivée car notre serveur n'est pas accessible depuis Internet

Redémarrage :

```bash
user@matrix$ sudo systemctl restart matrix-synapse
```

---

## 2.4 Configuration de PostgreSQL

Modification de la configuration Synapse :

```bash
user@matrix$ sudo nano /etc/matrix-synapse/homeserver.yaml
```

Remplacement de la configuration SQLite par PostgreSQL :

```yaml
listeners:
  - port: 8008
    tls: false
    type: http
    x_forwarded: true
    bind_addresses: ['::1', '127.0.0.1', '10.42.xx.1']
    resources:
      - names: [client, federation]
        compress: false
database:
  name: psycopg2
  args:
    user: matrix
    password: matrix
    dbname: matrix
    host: localhost
    cp_min: 5
    cp_max: 10
log_config: "/etc/matrix-synapse/log.yaml"
media_store_path: /var/lib/matrix-synapse/media
signing_key_path: "/etc/matrix-synapse/homeserver.signing.key"
trusted_key_servers: []
registration_shared_secret: "motdepasse"
```

**Justifications :**
- `user: matrix` et `database: matrix` : créés lors de la semaine 2
- `cp_min` et `cp_max` : gestion du pool de connexions pour optimiser les performances
- PostgreSQL offre de meilleures performances que SQLite

Redémarrage et vérification :

```bash
user@matrix$ sudo systemctl restart matrix-synapse
user@matrix$ sudo systemctl status matrix-synapse
user@matrix$ sudo journalctl -u matrix-synapse -n 50 | grep PostgreSQL
[...] Using PostgreSQL database matrix on host localhost
```

Test d'accès local :

```bash
user@matrix$ curl http://localhost:8008
```

Le serveur répond correctement.

---

# 3. Création d'utilisateurs et tests {#utilisateurs-tests}

## 3.1 Création d'utilisateurs

Création d'un premier utilisateur :

```bash
user@matrix$ sudo register_new_matrix_user -c /etc/matrix-synapse/homeserver.yaml http://localhost:8008
```

Interaction :

```
New user localpart [root]: prenom
Password:
Confirm password:
Make admin [no]: no
Sending registration request...
Success!
```

Utilisateur créé : `@prenom:matrix.iutinfo.fr`

Création d'un deuxième utilisateur :

```bash
user@matrix$ sudo register_new_matrix_user -c /etc/matrix-synapse/homeserver.yaml http://localhost:8008
New user localpart [root]: nom
Password:
Make admin [no]: no
Success!
```

Utilisateur créé : `@nom:matrix.iutinfo.fr`

---

## 3.2 Test de connexion avec Element Web

Depuis la machine physique, création d'un tunnel SSH :

```bash
login@phys$ ssh -L 8008:10.42.xx.1:8008 dattier.iutinfo.fr
```

Navigation vers `https://element.iut.info.fr/` (Element Web officiel).

Configuration de connexion :
1. Clic sur "Sign in"
2. Clic sur "Edit" pour changer de serveur
3. Saisie de l'URL du homeserver : `http://localhost:8008`
4. Connexion avec `@prenom:matrix.iutinfo.fr` et le mot de passe

**Résultat :** Connexion réussie, l'interface Element s'est affichée.

Test de messagerie : nous avons créé un salon et envoyé des messages entre les deux utilisateurs pour valider le fonctionnement.

---

## 3.3 Activation de l'enregistrement

Pour permettre la création de comptes via l'interface web :

```bash
user@matrix$ sudo nano /etc/matrix-synapse/homeserver.yaml
```

Modification :

```yaml
enable_registration: true
enable_registration_without_verification: true
```

**Avertissement :** Cette configuration est uniquement pour les tests. En production, il faut activer la vérification par email ou autre

Redémarrage :

```bash
user@matrix$ sudo systemctl restart matrix-synapse
```

Un bouton "Create Account" apparaît maintenant sur la page de connexion d'Element.

---

# 4. Chiffrement de bout en bout {#chiffrement}

Matrix/Synapse supporte le chiffrement de bout en bout (E2EE) via le protocole Olm/Megolm. Ce chiffrement est activé par défaut pour les conversations privées.

**Points importants :**
- Les clés de chiffrement sont gérées côté client (Element)
- Le serveur Synapse ne peut pas déchiffrer les messages E2EE
- La sauvegarde des clés est essentielle pour ne pas perdre l'accès à l'historique

Lors de notre test, Element a proposé de configurer une "Security Key" pour sauvegarder les clés de chiffrement.

---

# Notes techniques et tunnel SSH persistant

## Configuration SSH pour changement de machine physique

En cas de changement de machine physique, configuration dans `~/.ssh/config` :

```
Host virt
    HostName dattier.iutinfo.fr
    User prenom.nom.etu

Host matrix
    HostName dattier.iutinfo.fr
    LocalForward 8008 10.42.xx.1:8008
```

Usage :

```bash
login@phys$ ssh matrix
```

Puis accès à `http://localhost:8008` dans le navigateur.

---

Le serveur Matrix est maintenant opérationnel et prêt pour le déploiement d'Element Web. : [Semaine 4 - Déploiement d'Element](Procédures/Semaine 4 - Deploiement d'Element.md)