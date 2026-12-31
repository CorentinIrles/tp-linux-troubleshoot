---
id: "ISSUE-002"
title: "Ligne de commande avancee, Pipes, Variables Ligne de commande avancee, Pipes, Variables Titre court et precis Nested Commands de l'incident ou du sous-probleme Nested Commands"
module: "M02-pipes-vars"
type: "automation"
severity: "high"
status: "open"
assignee: "Irles CORENTIN (@CorentinIrles)"
---

# ISSUE-002 — Ligne de commande avancee, Pipes, Variables Titre court et precis Nested Commands

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** :Le module M02 demande d'analyser le journal /opt/tp-linux/76cea2/m02/raw_events.log à l'aide de commandes Linux avancées, de pipelines, de variables et de substitutions de commandes.
- **Symptome observe** :Le journal contient plusieurs événements de différents niveaux (ERROR, WARN et INFO). Il est nécessaire d'isoler les erreurs, de compter leur nombre par serveur et de générer automatiquement deux fichiers de résultats.

```bash
# Commande(s) d'observation et sortie brute
```sudo cat /opt/tp-linux/76cea2/m02/raw_events.log

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.
Le journal contient 32 événements répartis entre trois serveurs :

srv-alpha-76

srv-beta-ce

srv-gamma-a2
### H1 — (Intitule de la premiere hypothese)

- **Commande(s) testee(s)** :grep 'LEVEL=ERROR' /opt/tp-linux/76cea2/m02/raw_events.log | wc -l
grep -c 'LEVEL=ERROR' /opt/tp-linux/76cea2/m02/raw_events.log

```bash
# Commande(s) executee(s), y compris erreurs ou impasses
```

- **Resultat & Conclusion** :Les deux commandes donnent le résultat 14. Il y a donc 14 événements de niveau ERROR dans le journal. Cette hypothèse est confirmée.

### H2 — (Intitule de la deuxieme hypothese)

- **Commande(s) testee(s)** :grep 'LEVEL=ERROR' /opt/tp-linux/76cea2/m02/raw_events.log | awk '{for(i=1;i<=NF;i++) if($i ~ /^HOST=/) print $i}' | sort | uniq -c

```bash
# Commande(s) executee(s)
```grep 'LEVEL=ERROR' /opt/tp-linux/76cea2/m02/raw_events.log | awk '{for(i=1;i<=NF;i++) if($i ~ /^HOST=/) print $i}' | sort | uniq -c

- **Resultat & Conclusion** :Le serveur srv-alpha-76 possède le plus grand nombre d'erreurs avec 7 occurrences. Les trois serveurs totalisent bien 14 erreurs. L'hypothèse est confirmée.
7 HOST=srv-alpha-76
4 HOST=srv-beta-ce
3 HOST=srv-gamma-a2

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

Il ne s'agit pas d'une panne de service, mais d'un exercice de traitement automatisé de données. Le problème à résoudre était l'exploitation du journal brut afin d'extraire uniquement les erreurs et de produire un classement fiable.

L'utilisation de commandes isolées ne permettait pas de générer directement les fichiers attendus. Il fallait combiner plusieurs commandes avec des pipelines, des variables Bash et des substitutions de commandes pour automatiser le traitement.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).
sudo bash -c 'LOG="/opt/tp-linux/76cea2/m02/raw_events.log"; grep "LEVEL=ERROR" "$LOG" | awk "{for(i=1;i<=NF;i++) if(\$i ~ /^HOST=/) print \$i}" | sort | uniq -c | sort -rn > /opt/tp-linux/76cea2/m02/top_errors.txt'
sudo bash -c 'LOG="/opt/tp-linux/76cea2/m02/raw_events.log"; TOTAL_ERRORS=$(grep -c "LEVEL=ERROR" "$LOG"); TOP_HOST=$(grep "LEVEL=ERROR" "$LOG" | awk "{for(i=1;i<=NF;i++) if(\$i ~ /^HOST=/) {sub(/^HOST=/, \"\", \$i); print \$i}}" | sort | uniq -c | sort -rn | head -n 1 | awk "{print \$2}"); printf "TOTAL_ERRORS=%s\nTOP_HOST=%s\nTEAM_TAG=76cea2\n" "$TOTAL_ERRORS" "$TOP_HOST" > /opt/tp-linux/76cea2/m02/summary.env'
Les commandes grep, awk, sort, uniq et head permettent de filtrer, extraire, trier et compter les informations. Les variables Bash et les substitutions $(...) permettent d'automatiser les calculs. Cette méthode évite les modifications manuelles et permet de reproduire facilement le traitement.
```bash
# Commandes / extraits de configuration appliques
```

- **Justification technique**: Les commandes utilisées permettent d'automatiser l'analyse du journal sans modifier le fichier d'origine. `grep` filtre les lignes contenant les erreurs, `awk` extrait les noms des serveurs, `sort` organise les résultats et `uniq -c` compte les occurrences. Enfin, les variables et les substitutions de commandes permettent de calculer automatiquement le nombre total d'erreurs et d'identifier le serveur le plus concerné.

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.
Vérification du nombre d'événements :
wc -l < /opt/tp-linux/76cea2/m02/raw_events.log
Résultat : 32.
Vérification du classement :
sudo cat /opt/tp-linux/76cea2/m02/top_errors.txt
Résultat :
7 HOST=srv-alpha-76
4 HOST=srv-beta-ce
3 HOST=srv-gamma-a2
Vérification du résumé :
sudo cat /opt/tp-linux/76cea2/m02/summary.env
Résultat :
TOTAL_ERRORS=14
TOP_HOST=srv-alpha-76
TEAM_TAG=76cea2
Vérification finale du module :
./tp-cli check M02
Résultat :
[PASS] M02 (3.0 pts)
Score technique indicatif : 3.0 / 3.0 pts (1/1 modules valides)
```bash
# Commandes de verification post-resolution et sorties
```

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** :ChatGPT
- **Blocage soumis** :Comprendre comment exploiter un journal Linux avec des pipelines, des variables et des commandes imbriquées afin de générer automatiquement les fichiers demandés par le TP.
- **Pistes proposees & validation sur VM** :ChatGPT a proposé des commandes utilisant grep, awk, sort, uniq, wc, des variables et des substitutions $(...). Chaque commande a été exécutée dans la machine virtuelle Elementary OS. Les résultats ont été vérifiés avec le contenu des fichiers et le contrôle ./tp-cli check M02

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.
Documentation de grep : [@man_grep].

Documentation de awk : [@man_awk].

Documentation de sort : [@man_sort].

Documentation de uniq : [@man_uniq].

Documentation de Bash : [@bash_manual].
- Exemple : Documentation consulte pour la gestion des services [@man_systemd_service].
