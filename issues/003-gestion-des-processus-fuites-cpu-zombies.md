---
id: "ISSUE-003"
title: "Gestion des Processus (fuites, CPU, zombies)"
module: "M03-processes"
type: "performance"
severity: "high"
status: "open"
assignee: "Irles CORENTIN (@CorentinIrles)"
---

# ISSUE-003 — Gestion des Processus (fuites, CPU, zombies)

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** :Le module M03 a déployé deux processus dans /opt/tp-linux/76cea2/m03/ : un processus suspect nommé runaway_76cea2.sh et un processus légitime nommé worker_keep_76cea2.sh.
- **Symptome observe** :Le processus runaway fonctionnait en boucle et écrivait régulièrement des messages busy tick dans son fichier journal. Il fallait l'arrêter sans interrompre le worker légitime.

```bash
# Commande(s) d'observation et sortie brute
```

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — (Intitule de la premiere hypothese)

- **Commande(s) testee(s)** :ps -eo pid,ppid,ni,stat,%cpu,%mem,etime,args | grep -E '[r]unaway_76cea2|[w]orker_keep_76cea2'

```bash
# Commande(s) executee(s), y compris erreurs ou impasses
```
3601 1712 0 S 0.0 0.1 00:50 bash /opt/tp-linux/76cea2/m03/runaway_76cea2.sh /opt/tp-linux/76cea2/m03/runaway.log
3609 1712 0 S 0.0 0.1 00:49 bash /opt/tp-linux/76cea2/m03/worker_keep_76cea2.sh
- **Resultat & Conclusion** :Deux processus ont été identifiés. Le processus runaway_76cea2.sh possède le PID 3601 et le processus légitime worker_keep_76cea2.sh possède le PID 3609. L'hypothèse est confirmée, car les deux processus ont été clairement identifiés et différenciés.

### H2 — (Intitule de la deuxieme hypothese)

- **Commande(s) testee(s)** :pstree -ap 3601

```bash
# Commande(s) executee(s)
```
pstree -ap 3601
- **Resultat & Conclusion** :
bash,3601 /opt/tp-linux/76cea2/m03/runaway_76cea2.sh
  └─sleep,3864 2
Le processus runaway possède un processus enfant sleep (PID 3864). Il fonctionne donc avec un processus secondaire chargé de réaliser une attente de deux secondes.
## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).
La cause du problème est un script Bash contenant une boucle infinie (while true). Cette boucle ne possède aucune condition d'arrêt et continue donc à fonctionner tant que le processus n'est pas interrompu. À chaque passage, le script écrit un message dans runaway.log, puis attend deux secondes avec la commande sleep 2.

Le processus suspect devait être arrêté sans interrompre le worker légitime. Il était donc nécessaire d'identifier précisément son PID avant d'envoyer un signal d'arrêt.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bash
Commande utilisée pour arrêter le processus suspect :

sudo kill -TERM 3601

Création du compte rendu :

echo -e "PID=3601\nSIGNAL=SIGTERM" | sudo tee /opt/tp-linux/76cea2/m03/postmortem.txt
# Commandes / extraits de configuration appliques
```Contenu de postmortem.txt :

PID=3601
SIGNAL=SIGTERM

- **Justification technique** :Le signal SIGTERM demande au processus de s'arrêter proprement. Il est préférable à SIGKILL en première intention, car il laisse au processus la possibilité de terminer son exécution correctement. Le worker légitime (PID 3609) n'a pas été interrompu. Le PID arrêté et le signal utilisé ont été consignés dans postmortem.txt.

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
# Commandes de verification post-resolution et sorties
``Vérification des processus après l'arrêt :

ps -p 3601,3609 -o pid,stat,args

Résultat :

PID STAT COMMAND
3609 S bash /opt/tp-linux/76cea2/m03/worker_keep_76cea2.sh

Le processus 3601 n'apparaît plus, tandis que le processus légitime 3609 est toujours actif.

Vérification du compte rendu :

sudo cat /opt/tp-linux/76cea2/m03/postmortem.txt

Résultat :

PID=3601
SIGNAL=SIGTERM

Vérification automatique du module :

./tp-cli check M03

Résultat :

[PASS] M03 (3.0 pts)
Score technique indicatif : 3.0 / 3.0 pts
`

## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** :ChatGPT
- **Blocage soumis** :Identification du processus runaway, distinction avec le worker légitime et choix du signal adapté pour arrêter le processus.
- **Pistes proposees & validation sur VM** :Les commandes ps, pstree, tail, cat et kill ont été proposées pour diagnostiquer et résoudre le problème. Les commandes ont été exécutées dans la machine virtuelle et les résultats ont été vérifiés. L'arrêt avec SIGTERM a été confirmé par la disparition du PID 3601 et le maintien du PID 3609.

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Exemple : Documentation consulte pour la gestion des services [@man_systemd_service].
[@man_ps] : documentation de la commande ps.

[@man_pstree] : documentation de la commande pstree.

[@man_kill] : documentation de la commande kill.

