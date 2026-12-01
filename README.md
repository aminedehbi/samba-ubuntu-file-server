# 🔐 Samba File Server – Ubuntu

## 📌 Présentation du projet

Ce projet consiste à mettre en place un serveur de partage de fichiers **Samba sous Ubuntu**, permettant à des utilisateurs Windows d'accéder à des dossiers partagés sur un serveur Linux.

L'objectif principal est de centraliser les fichiers de plusieurs services d'une entreprise tout en assurant une séparation des accès grâce aux groupes Linux, à l'authentification Samba et aux permissions du système de fichiers.

Trois services sont configurés :

- Facturation
- Client
- Produit

Chaque service dispose de son propre dossier partagé et de son propre groupe Linux. Les utilisateurs ne peuvent accéder qu'au dossier correspondant à leur service.

---

## 🎯 Objectifs

- Installer et configurer le service Samba sur Ubuntu.
- Comprendre le fonctionnement du protocole SMB.
- Créer des groupes Linux pour organiser les permissions.
- Créer des utilisateurs dédiés aux services.
- Configurer les permissions Linux avec `chown` et `chmod`.
- Configurer les partages dans `/etc/samba/smb.conf`.
- Autoriser l'accès uniquement aux groupes concernés.
- Accéder aux dossiers partagés depuis Windows.
- Vérifier l'isolation entre les différents utilisateurs.

---

## 🏗️ Architecture du projet

| Dossier Linux | Partage Samba | Groupe autorisé | Utilisateur |
|---|---|---|---|
| `/srv/samba/facturation` | Facturation | facturation | userfacture |
| `/srv/samba/client` | Client | client | userclient |
| `/srv/samba/produit` | Produit | produit | userproduit |

### Architecture logique

```text
                    Réseau local
                        |
                +-------------------+
                |   Ubuntu Server  |
                |      Samba       |
                |     SMB/CIFS      |
                +-------------------+
                  /       |       \
                 /        |        \
                v         v         v
         Facturation   Client    Produit
              |          |          |
          facturation  client    produit
              |          |          |
         userfacture userclient userproduit
