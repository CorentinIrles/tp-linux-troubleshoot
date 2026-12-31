---
id: "ISSUE-007"
title: "Scripting Bash defensif et automatisation Cron"
module: "M07-bash-cron"
type: "automation"
severity: "high"
status: "resolved"
assignee: "Irles CORENTIN (@CorentinIrles)"
---

# ISSUE-007 — Scripting Bash défensif et automatisation Cron

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** :Le module M07 demande de créer un script Bash permettant de sauvegarder automatiquement le dossier source_data/ dans une archive compressée .tar.gz, avec une journalisation dans backup.log et une planification avec Cron.
- **Symptome observe** :La sauvegarde fonctionnait et les archives étaient créées, mais le contrôle automatique refusait de valider le module.

```bash
# Commande(s) d'observation et sortie brute
```
Premières vérifications :

sudo ls -lh /opt/tp-linux/76cea2/m07/backups/
sudo cat /opt/tp-linux/76cea2/m07/backup.log

Résultats :

Archive .tar.gz créée correctement.

Journal indiquant SUCCES : sauvegarde créée.

Les fichiers config.ini et state.dat étaient présents dans l'archive.
## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — (Intitule de la premiere hypothese)

- **Commande(s) testee(s)** :sudo /opt/tp-linux/76cea2/m07/tp-backup-76ce.sh
sudo ls -lh /opt/tp-linux/76cea2/m07/backups/
sudo tar -tzf /opt/tp-linux/76cea2/m07/backups/backup_20261231_105354.tar.gz


```bash
# Commande(s) executee(s), y compris erreurs ou impasses
```

- **Resultat & Conclusion** :Hypothèse écartée. L'archive était créée et contenait bien les deux fichiers attendus.

### H2 — (Intitule de la deuxieme hypothese)

- **Commande(s) testee(s)** :sudo cat /etc/cron.d/tp-backup-76ce
sudo ls -l /etc/cron.d/tp-backup-76ce

```bash
# Commande(s) executee(s)
```

- **Resultat & Conclusion** :Hypothèse écartée. La tâche Cron était correctement configurée pour lancer le script toutes les cinq minutes. Les sauvegardes automatiques étaient bien créées.

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

La cause du problème était une permission de lecture insuffisante sur le script de sauvegarde.

Le fichier possédait initialement les permissions 0750 et appartenait à root:root. Le correcteur automatique, exécuté avec un utilisateur différent, ne pouvait donc pas lire son contenu.

Le script était pourtant fonctionnel et les sauvegardes étaient correctement réalisées. Le problème concernait uniquement les droits d'accès au fichier.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
Correction des permissions du script :

sudo chmod 0755 /opt/tp-linux/76cea2/m07/tp-backup-76ce.sh

Script de sauvegarde créé :

#!/usr/bin/env bash
set -euo pipefail

PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
export PATH

BASE_DIR="/opt/tp-linux/76cea2/m07"
SOURCE_DIR="${BASE_DIR}/source_data"
BACKUP_DIR="${BASE_DIR}/backups"
LOG_FILE="${BASE_DIR}/backup.log"

TIMESTAMP="$(date '+%Y%m%d_%H%M%S')"
ARCHIVE="${BACKUP_DIR}/backup_${TIMESTAMP}.tar.gz"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" >> "$LOG_FILE"
}

if [[ ! -d "$SOURCE_DIR" ]]; then
    log "ERREUR : dossier source introuvable"
    exit 1
fi

mkdir -p "$BACKUP_DIR"

if tar -czf "$ARCHIVE" -C "$BASE_DIR" source_data; then
    log "SUCCES : sauvegarde créée dans $ARCHIVE"
else
    log "ERREUR : échec de la sauvegarde"
    exit 1
fi

Configuration Cron :

SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

*/5 * * * * root /opt/tp-linux/76cea2/m07/tp-backup-76ce.sh

Permissions du fichier Cron :

sudo chmod 0644 /etc/cron.d/tp-backup-76ce
# Commandes / extraits de configuration appliques
```

- **Justification technique** :Les permissions 0755 permettent à tous les utilisateurs de lire et d'exécuter le script, sans leur donner le droit de le modifier. Le script utilise set -euo pipefail pour renforcer la sécurité d'exécution et un chemin PATH explicite. Cron permet d'automatiser les sauvegardes régulièrement.

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
Vérification des permissions :

ls -l /opt/tp-linux/76cea2/m07/tp-backup-76ce.sh

Résultat : -rwxr-xr-x.

Vérification de la tâche Cron :

ls -l /etc/cron.d/tp-backup-76ce

Résultat : -rw-r--r--.

Vérification du contenu de l'archive :

sudo tar -tzf /opt/tp-linux/76cea2/m07/backups/backup_20261231_105354.tar.gz

Résultat :

source_data/
source_data/config.ini
source_data/state.dat

Vérification du contrôle automatique :

./tp-cli check M07

Résultat :

[PASS] M07 (3.0 pts)
Score technique indicatif : 3.0 / 3.0 pts
(1/1 modules valides)
# Commandes de verification post-resolution et sorties
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** :ChatGPT
- **Blocage soumis** :Création d'un script Bash défensif, configuration d'une tâche Cron et résolution de l'échec du contrôle automatique M07.
- **Pistes proposees & validation sur VM** :Les commandes et configurations proposées ont été testées sur la machine virtuelle. Plusieurs vérifications ont permis d'identifier une erreur de permissions EACCES. La correction avec chmod 0755 a été appliquée puis validée par le contrôle automatique, qui a renvoyé [PASS] M07.

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Exemple : Documentation consulte pour la gestion des services [@man_systemd_service].
Le script utilise les mécanismes de gestion des erreurs et des variables de Bash [@bash_manual].
