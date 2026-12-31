---
id: "ISSUE-005"
title: "Construction : Service Web Nginx Construction : Service Web Nginx Titre court et precis VirtualHost de l'incident ou du sous-probleme VirtualHost"
module: "M05-web-nginx"
type: "build-deployment"
severity: "high"
status: "open"
assignee: "Irles CORENTIN (@CorentinIrles)"
---

# ISSUE-005 — Construction : Service Web Nginx Titre court et precis VirtualHost

## 1. Problemes constates & Symptomes (Observation / Instrumentation)

> Regle d'or : ne jamais deviner, toujours mesurer. Collez les messages d'erreur exacts et les sorties brutes des premieres commandes de diagnostic (`systemctl status`, `journalctl`, `ps`, `ls -la`, `ss`, etc.).

- **Contexte** :Le module M05 consiste à installer et configurer un serveur Web Nginx pour l'équipe 76cea2, avec un VirtualHost utilisant le port 8114.
- **Symptome observe** :Nginx n'était pas installé sur la machine. Le dossier Web /var/www/tp-76cea2 possédait également des permissions trop permissives (777).

```bash
# Commande(s) d'observation et sortie brute
```
nginx -v
ls -laR /var/www/tp-76cea2

Résultats :

La commande nginx était introuvable.

Le dossier possédait les droits 777.

Le fichier index.html possédait également les droits 666.
## 2. Hypotheses & Journal d'investigation (Impasses incluses !)

> Listez chronologiquement chaque hypothese testee (`H1`, `H2`, ...), y compris les commandes qui ont echoue ou mene a une fausse piste. Expliquez pourquoi chaque piste a ete ecartee ou retenue.

### H1 — (Intitule de la premiere hypothese)

- **Commande(s) testee(s)** :
nginx -v
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
systemctl status nginx --no-pager
```bash
# Commande(s) executee(s), y compris erreurs ou impasses
```

- **Resultat & Conclusion** : Hypothèse confirmée. Nginx n'était pas installé. Après son installation, le service a démarré correctement avec l'état active (running)

### H2 — (Intitule de la deuxieme hypothese)

- **Commande(s) testee(s)** :
ls -laR /var/www/tp-76cea2
sudo chmod 0755 /var/www/tp-76cea2
sudo chmod 0644 /var/www/tp-76cea2/index.html
```bash
# Commande(s) executee(s)
```

- **Resultat & Conclusion** :Hypothèse confirmée. Les permissions étaient trop ouvertes. Elles ont été corrigées conformément aux exigences du TP.

## 3. Cause racine identifiee (Root Cause Analysis)

> Expliquez techniquement et precisement pourquoi la panne se produisait (ou les contraintes architecturales pour un module de construction).

Le module avait été déployé avec un serveur Nginx absent et des permissions incorrectes sur la racine Web. Le dossier et le fichier HTML autorisaient l'écriture à tous les utilisateurs. Il fallait donc installer le service, sécuriser les permissions et créer un VirtualHost dédié au port 8114.

## 4. Solution appliquee & Justification

> Indiquez les commandes exactes, extraits de configuration ou diffs appliques, et justifiez la proprete et la perennite du choix (respect des bonnes pratiques Linux, pas de `chmod 777`).

```bashInstallation et démarrage de Nginx :

sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx

Correction des permissions :

sudo chmod 0755 /var/www/tp-76cea2
sudo chmod 0644 /var/www/tp-76cea2/index.html

Création du fichier /etc/nginx/sites-available/tp-76cea2.conf :

server {
    listen 8114;
    listen [::]:8114;

    server_name localhost;

    root /var/www/tp-76cea2;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

Activation du VirtualHost et rechargement du service :

sudo ln -s /etc/nginx/sites-available/tp-76cea2.conf /etc/nginx/sites-enabled/tp-76cea2.conf
sudo nginx -t
sudo systemctl reload nginx
# Commandes / extraits de configuration appliques
```

- **Justification technique** :Les permissions 0755 pour le dossier et 0644 pour le fichier permettent la lecture du contenu Web sans autoriser les autres utilisateurs à le modifier. Le VirtualHost utilise un port dédié et une racine Web spécifique à l'équipe.

## 5. Verification & Tests de non-recurrence

> Prouvez par des commandes concretes que le probleme est resolu et survit a un rechargement ou redemarrage.

```bash
# Commandes de verification post-resolution et sorties
```
Vérification des permissions :

ls -ld /var/www/tp-76cea2
ls -l /var/www/tp-76cea2/index.html

Résultats :

Dossier : drwxr-xr-x (0755)

Fichier : -rw-r--r-- (0644)

Vérification de la configuration :

sudo nginx -t

Résultat :

nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful

Test HTTP :

curl -i http://localhost:8114

Résultat :

HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/html
Content-Length: 201

Le contenu HTML de l'équipe 76cea2 a bien été retourné par le serveur.

Vérification finale du module :

./tp-cli check M05

Résultat :

[PASS] M05 (3.0 pts)
Score technique indicatif : 3.0 / 3.0 pts
## 6. Divulgation IA & References (Pandoc)

### Usage de l'IA sur ce ticket

> Indiquez soit `Aucun LLM utilise sur ce ticket`, soit le modele utilise, le blocage exact soumis, les pistes proposees (meme erronees) et comment vous les avez validees sur votre VM.

- **Modele utilise** : ChatGPT
- **Blocage soumis** :Aide à l'installation et à la configuration de Nginx, correction des permissions du dossier Web et création du VirtualHost.
- **Pistes proposees & validation sur VM** :Les commandes proposées ont été exécutées et vérifiées sur la machine virtuelle. La configuration a été validée avec nginx -t, puis testée avec curl. Le résultat HTTP 200 OK et le contrôle ./tp-cli check M05 confirment le bon fonctionnement.

### References bibliographiques (`references.bib`)

> Citez toute documentation utilisee avec la syntaxe Pandoc `[@cle_citation]` et declarez chaque cle dans `references.bib` a la racine du depot.

- Exemple : Documentation consulte pour la gestion des services [@man_systemd_service].
Documentation relative à Nginx, aux permissions Linux et à la gestion des services systemd : [@man_nginx], [@man_chmod], [@man_systemd_service].
