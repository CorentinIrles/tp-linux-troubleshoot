---
id:# ISSUE-006 — Analyse des journaux et configuration de Logrotate
title:# ISSUE-006 — Analyse des journaux et configuration de Logrotate
module: "M06-logs-rotate"
type: "incident"
severity: "high"
status: "open"
assignee: "Irles CORENTIN (@CorentinIrles)"
---

# ISSUE-006 — Analyse des journaux et configuration de Logrotate

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** :le module M06 a déployé un journal volumineux dans /var/log/tp-noisy-76ce/app.log.
- **Symptome observe** :le fichier contenait de nombreuses entrées de niveau DEBUG et une erreur critique indiquant une croissance excessive du journal.

```bash
# Commande(s) d'observation et sortie brute
```sudo wc -l -c /var/log/tp-noisy-76ce/app.log
sudo grep -oE '\[(DEBUG|INFO|WARN|ERROR|CRITICAL)\]' /var/log/tp-noisy-76ce/app.log | sort | uniq -c
sudo grep -n "CRITICAL" /var/log/tp-noisy-76ce/app.log

Résultats observés :

601 lignes et 54 116 octets.

600 entrées DEBUG.

1 entrée CRITICAL.

Code d'erreur : ERR_DISK_FLOOD_76cea2.

## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — (Intitule de la premiere hypothese)

- **Commande(s) testee(s)** :
sudo wc -l -c /var/log/tp-noisy-76ce/app.log
sudo grep -oE '\[(DEBUG|INFO|WARN|ERROR|CRITICAL)\]' /var/log/tp-noisy-76ce/app.log | sort | uniq -c
```bash
# Commande(s) executee(s), y compris erreurs ou impasses
```

- **Resultat & Conclusion** :l'hypothèse est confirmée. Le journal contient 600 entrées DEBUG et une entrée CRITICAL. Le volume important de messages provoque une croissance excessive du fichier.

### H2 — (Intitule de la deuxieme hypothese)

- **Commande(s) testee(s)** :sudo grep -n "CRITICAL" /var/log/tp-noisy-76ce/app.log

```bash
# Commande(s) executee(s)
```l'erreur suivante a été identifiée :

ERR_DISK_FLOOD_76cea2

- **Resultat & Conclusion** :Le message associé est Unbounded log growth detected. Le code d'erreur a été enregistré dans le fichier de diagnostic demandé.

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

La cause racine est une croissance non maîtrisée du fichier de journalisation. Celui-ci accumulait de nombreuses entrées DEBUG sans mécanisme de rotation adapté. Cette situation pouvait progressivement occuper l'espace disque disponible.

L'erreur critique ERR_DISK_FLOOD_76cea2 confirme ce problème.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bashLe fichier /opt/tp-linux/76cea2/m06/diagnosis.txt contient :

ERR_DISK_FLOOD_76cea2

Création de la règle Logrotate

Fichier : /etc/logrotate.d/tp-noisy-76ce

/var/log/tp-noisy-76ce/app.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    copytruncate
}
# Commandes / extraits de configuration appliques
```

- **Justification technique** :daily : effectue une rotation quotidienne.

rotate 7 : conserve les sept dernières rotations.

compress : compresse les anciens journaux.

missingok : évite une erreur si le fichier est absent.

notifempty : évite de tourner un fichier vide.

copytruncate : copie le journal puis vide le fichier original sans arrêter le service qui écrit dedans.

Cette configuration permet de limiter l'utilisation de l'espace disque et de conserver les anciens journaux.

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
# Commandes de verification post-resolution et sorties
```
Vérification de la configuration

sudo logrotate -d /etc/logrotate.d/tp-noisy-76ce

La simulation a été effectuée sans erreur de configuration. Le message indiquant que le journal ne nécessitait pas de rotation était normal, car une rotation récente avait déjà été enregistrée.

Test réel de rotation

sudo logrotate -f /etc/logrotate.d/tp-noisy-76ce
sudo ls -lh /var/log/tp-noisy-76ce/

Résultat observé :

app.log       0 octet
app.log.1.gz  3,1 Ko

L'ancien journal a bien été compressé et le fichier actif a été vidé.

Validation du module

./tp-cli check M06

Résultat :

[PASS] M06 (3.0 pts)
Score technique indicatif : 3.0 / 3.0 pts
## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** :ChatGPT
- **Blocage soumis** :identifier l'erreur critique dans un journal volumineux et mettre en place une configuration Logrotate adaptée.
- **Pistes proposees & validation sur VM** :les commandes de diagnostic, la création du fichier de diagnostic et la configuration Logrotate ont été proposées avec assistance. Les commandes ont été exécutées et les résultats vérifiés directement sur la machine virtuelle.

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Exemple : Documentation consulte pour la gestion des services [@man_systemd_service].
La documentation Ubuntu concernant Logrotate a été utilisée pour comprendre et configurer la rotation des journaux [@ubuntu_logrotate].
