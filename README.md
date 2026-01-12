# SAÉ 3.3 - Déploiement d'un serveur Matrix/Synapse

**Auteurs :** LEMAIRE Mano - HANQUART Benjamin

## Description du projet

Ce dépôt contient l'ensemble des procédures de déploiement d'un serveur de communication basé sur Matrix (implémentation Synapse) avec le client Element Web.

**Note importante :** Ces procédures utilisent des placeholders génériques :
- `prenom.nom.etu` : remplacer par votre login étudiant
- `10.42.xx.1` : remplacer par vos adresses IP attribuées

## Architecture finale

Le projet déploie une architecture distribuée sur 3 machines virtuelles :

- **VM matrix** (10.42.xx.1) : Serveur Synapse
- **VM db** (10.42.xx.2) : Base de données PostgreSQL
- **VM web** (10.42.xx.3) : Client Element Web + nginx (reverse proxy)

## Procédures

- [Semaine 1 - Mise en place](Procédures/Semaine1-Miseenplace.md)
- [Semaine 2 - Configuration PostgreSQL](Procédures/Semaine2-ConfigurationPostgreSQL.md)
- [Semaine 3 - Installation de Synapse](Procédures/Semaine3-InstallationdeSynapse.md)
- [Semaine 4 - Déploiement d'Element](Procédures/Semaine4-Deploiementd'Element.md)
- [Semaine 5 - Architecture finale](Procédures/Semaine5-Architecturefinale.md   )

## Technologies utilisées

- **Virtualisation** : VirtualBox via `vmiut`
- **Système d'exploitation** : Debian 12 (Bookworm)
- **Base de données** : PostgreSQL 15
- **Serveur Matrix** : Synapse
- **Client Web** : Element Web
- **Serveur Web** : nginx
- **Protocole** : SSH, HTTP

## Notes

Toutes les procédures sont rédigées en Markdown (Pandoc's Markdown) et peuvent être converties en PDF via :

```bash
pandoc "Procédures/Semaine X - Titre.md" -o semaine_X.pdf
```
   
