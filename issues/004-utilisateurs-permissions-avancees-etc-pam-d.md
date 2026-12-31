---
id: "ISSUE-004"
title: "Utilisateurs, Permissions avancees Utilisateurs, Permissions avancees Titre court et precis /etc/pam.d/ de l'incident ou du sous-probleme /etc/pam.d/"
module: "M04-users-pam"
type: "security-pam"
severity: "high"
status: "open"
assignee: "Irles CORENTIN (@CorentinIrles)"
---

# ISSUE-004 — Utilisateurs, Permissions avancees Titre court et precis /etc/pam.d/

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** :Le module M04 consiste à auditer et sécuriser les permissions de plusieurs fichiers et dossiers, puis à corriger une règle bloquante dans la configuration PAM.
- **Symptome observe** :Plusieurs permissions étaient trop ouvertes ou dangereuses. Le dossier shared_drop autorisait tous les utilisateurs à accéder à son contenu, le fichier helper_tool possédait le bit SUID et le fichier vault.key était accessible en lecture aux autres utilisateurs. La configuration PAM contenait également une règle qui refusait systématiquement l'authentification.

```bash
# Commande(s) d'observation et sortie brute
```
sudo ls -lR /opt/tp-linux/76cea2/m04/
sudo cat /etc/pam.d/tp-gate-76cea2

Les permissions initiales observées étaient :

shared_drop : 777

helper_tool : 4755

vault.key : 0644

La configuration PAM contenait notamment :

auth requisite pam_deny.so
auth sufficient pam_unix.so
## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — (Intitule de la premiere hypothese)

- **Commande(s) testee(s)** :
sudo ls -lR /opt/tp-linux/76cea2/m04/
```bash
# Commande(s) executee(s), y compris erreurs ou impasses
```
sudo ls -lR /opt/tp-linux/76cea2/m04/
- **Resultat & Conclusion** :L'hypothèse est confirmée. Les permissions initiales ne respectaient pas les règles de sécurité demandées. Le dossier partagé était en 777, le programme possédait le bit SUID et le fichier secret était en 0644.

### H2 — (Intitule de la deuxieme hypothese)

- **Commande(s) testee(s)** :sudo cat /etc/pam.d/tp-gate-76cea2

```bash
# Commande(s) executee(s)
```
sudo cat /etc/pam.d/tp-gate-76cea2
- **Resultat & Conclusion** :L'hypothèse est confirmée. La règle auth requisite pam_deny.so bloquait immédiatement l'authentification. Il fallait la remplacer par une règle permettant la vérification normale du mot de passe.

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

La panne provenait de permissions trop permissives et d'une configuration PAM incorrecte. Le bit SUID sur helper_tool pouvait entraîner une exécution avec les privilèges du propriétaire du fichier. Le dossier shared_drop ne respectait pas les restrictions d'accès demandées et le fichier vault.key était insuffisamment protégé.

Dans PAM, la règle pam_deny.so avec le contrôle requisite provoquait un refus immédiat de l'authentification.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
# Commandes / extraits de configuration appliques
```
Corrections des permissions

sudo chmod 3770 /opt/tp-linux/76cea2/m04/shared_drop

sudo chmod 0750 /opt/tp-linux/76cea2/m04/bin/helper_tool

sudo chmod 0640 /opt/tp-linux/76cea2/m04/secrets/vault.key

Correction de PAM

Une sauvegarde du fichier a été réalisée avant modification :

sudo cp /etc/pam.d/tp-gate-76cea2 /etc/pam.d/tp-gate-76cea2.bak
sudo nano /etc/pam.d/tp-gate-76cea2

Configuration finale :

#%PAM-1.0
# Service PAM dedie au TP (equipe 76cea2) — NE PAS modifier common-auth
auth required pam_unix.so
account required pam_permit.so
session required pam_unix.so
- **Justification technique** :Le mode 3770 active les bits SGID et Sticky tout en interdisant l'accès aux autres utilisateurs. Le mode 0750 retire le bit SUID et limite les droits d'exécution. Le mode 0640 protège le fichier secret en limitant sa lecture au propriétaire et à son groupe. Enfin, la règle PAM utilise pam_unix.so pour effectuer l'authentification sans passer par une règle de refus systématique. Le fichier common-auth n'a pas été modifié.

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
# Commandes de verification post-resolution et sorties
```Les permissions ont été vérifiées avec les commandes suivantes :

ls -ld /opt/tp-linux/76cea2/m04/shared_drop

ls -l /opt/tp-linux/76cea2/m04/bin/helper_tool

ls -l /opt/tp-linux/76cea2/m04/secrets/vault.key

Résultats obtenus :

shared_drop : drwxrws--T

helper_tool : -rwxr-x---

vault.key : -rw-r-----

La configuration PAM finale a également été vérifiée :

sudo cat /etc/pam.d/tp-gate-76cea2

Enfin, le contrôle du module a été exécuté :

./tp-cli check M04

Résultat :

[PASS] M04 (4.5 pts)
----------------------------------------
Score technique indicatif : 4.5 / 4.5 pts (1/1 modules valides)

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** :ChatGPT
- **Blocage soumis** : Identification des permissions incorrectes et correction de la règle bloquante dans la configuration PAM.
- **Pistes proposees & validation sur VM** :ChatGPT a proposé les commandes chmod, la sauvegarde du fichier PAM et la correction de la règle d'authentification. Les commandes ont été exécutées et les résultats vérifiés directement sur la machine virtuelle. Une première proposition de configuration PAM a été corrigée avant la validation finale.

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Exemple : Documentation consulte pour la gestion des services [@man_systemd_service].
La gestion des permissions Linux s'appuie sur la documentation de chmod [@man_chmod]. La configuration de l'authentification repose sur le module PAM Unix [@pam_unix].
