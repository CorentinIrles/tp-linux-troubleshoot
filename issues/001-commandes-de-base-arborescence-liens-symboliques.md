---
id: "ISSUE-001"
title: "Commandes de base, Arborescence Commandes de base, Arborescence Titre court et precis Liens symboliques de l'incident ou du sous-probleme Liens symboliques"
module: "M01-fs-links"
type: "incident"
severity: "high"
status: "open"
assignee: "Irles CORENTIN (@CorentinIrles)"
---

# ISSUE-001 — Commandes de base, Arborescence Titre court et precis Liens symboliques

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** :Lors du module M01, je devias vérifier et corriger les liens symboliques présents dans le dossier /opt/tp-linux/76cea2/m01/, puis nettoyer le dossier staging/
- **Symptome observe** :Le lien current pointait vers un dossier inexistant (releases/v99-missing).Le lien etc_link pointait vers un fichier inexistant (/nonexistent/legacy/app.conf).Le dossier staging/ contenait également deux fichiers temporaires .tmp

```bash
# Commande(s) d'observation et sortie brute
```ls -la
ls -la staging/
find . -name "app.conf"
ls -l current etc_link

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.
current -> releases/v99-missing
etc_link -> /nonexistent/legacy/app.conf

staging/
keep.conf
orphan_1.tmp
orphan_2.tmp

./releases/v2/app.conf
./releases/v1/app.conf

### H1 — (Intitule de la premiere hypothese)

- **Commande(s) testee(s)** : Les deux fichiers app.conf existaient bien dans les versions v1 et v2

```bash
# Commande(s) executee(s), y compris erreurs ou impasses
```ls -l current etc_link
find . -name "app.conf"

- **Resultat & Conclusion** : Hypothèse confirmée. Les deux liens symboliques pointaient vers des chemins inexistants.J'ai identifié les bons emplacements des fichiers dans releases/v2, ce qui m'a permis de déterminer les corrections à effectuer.

### H2 — (Intitule de la deuxieme hypothese)

- **Commande(s) testee(s)** :ln -sfn releases/v2 current
ln -sfn releases/v2/app.conf etc_link

```bash
# Commande(s) executee(s)
```

- **Resultat & Conclusion** :Les commandes ont échoué avec un message "Permission non accordée".Le dossier appartenant a root, j'ai utilisé sudo pour éffectuer les modifications avec les droits administrateur.

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

La panne povenait ded deux liens configurés avec des destinations incorrectes.Le lien current pointait vers une version inexistante du dossier releases,tandis que etc_link pointait vers un ancien chemin qui n'existait plus. De plus,des fichiers temporaires inutiles étaient présents dans le dossier staging/. Les permissions du dossier nécessitaient également l'ulisation des droits administrateurs pour effectuer les corrections.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
# Commandes / extraits de configuration appliques
```sudo ln -sfn releases/v2 current
sudo ln -sfn releases/v2/app.conf etc_link
sudo rm staging/*.tmp

- **Justification technique** :La commande ln -sfn permet de créer ou de remplacer un lien symbolique.J'ai fait pointer current vers releases/v2 et etc_link vers releases/v2/app.conf.L'utilisation de sudo était nécessaire car les fichiers appartenaient à root.

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.
ls -la current etc_link
readlink current
readlink etc_link
test -e current && test -e etc_link && echo "Vérification réussie"
ls -la staging/
```bash
# Commandes de verification post-resolution et sorties
```
current -> releases/v2
etc_link -> releases/V2/app.conf
Vérifications -> Vérfication réussie
## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket
L'ia ma aider a comprendre l'utilité de certaine commande et comment les utiliser et dans quelle cas,cela ma aussi aider comprendre la panne 
> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** : ChaGPT
- **Blocage soumis** : identifier les liens symboliques,les chemins
- **Pistes proposees & validation sur VM** :ls find ln -sfn sudo readlink

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Exemple : Documentation consulte pour la gestion des services [@man_systemd_service].
