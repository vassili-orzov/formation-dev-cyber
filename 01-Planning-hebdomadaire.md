# Planning hebdomadaire (26 semaines)

Légende : Lun à Jeu = nouveau contenu · Ven = projet/challenges · Sam = révision + write-up · Dim = repos
Cochez les cases au fur et à mesure.

---
## PHASE 0 : Socle (S1)

### Semaine 1 : Linux, Git, réseau
- [ ] Lun : terminal Linux (navigation, fichiers, permissions). Installer une VM Ubuntu ou Kali. Ressource : Linux Journey
- [ ] Mar : bash (pipes, redirections, scripts simples), gestion des paquets
- [ ] Mer : Git et GitHub (init, commit, branches, pull request). Créer le dépôt de la formation
- [ ] Jeu : réseau (modèle TCP/IP, IP, ports, DNS, HTTP/HTTPS). Observer des requêtes avec les outils du navigateur
- [ ] Ven : mini-défi : script bash qui sauvegarde un dossier + commit sur GitHub
- [ ] Sam : révision, première page du journal de bord
- **Livrable** : dépôt GitHub créé, VM opérationnelle

---
## PHASE 1 : Développement web (S2 à S8)

### Semaine 2 : HTML et CSS
- [ ] Lun : HTML sémantique, formulaires, accessibilité de base
- [ ] Mar : CSS (sélecteurs, boîte, typographie)
- [ ] Mer : Flexbox
- [ ] Jeu : Grid et responsive design
- [ ] Ven : intégrer une page de portfolio statique
- [ ] Sam : révision + publier la page (GitHub Pages)
- **Livrable** : page de portfolio en ligne

### Semaine 3 : JavaScript, bases
- [ ] Lun : variables, types, conditions, boucles
- [ ] Mar : fonctions, tableaux, objets
- [ ] Mer : méthodes de tableaux (map, filter, reduce), ES6+
- [ ] Jeu : exercices (freeCodeCamp, exercism)
- [ ] Ven : petit jeu ou calculatrice en JS
- [ ] Sam : révision
- **Livrable** : mini-projet JS sur GitHub

### Semaine 4 : JavaScript dans le navigateur
- [ ] Lun : DOM (sélection, modification, événements)
- [ ] Mar : formulaires et validation côté client
- [ ] Mer : asynchrone (promesses, async/await)
- [ ] Jeu : `fetch` et consommation d'une API publique
- [ ] Ven : application météo ou liste de tâches avec API
- [ ] Sam : révision
- **Livrable** : application front-end consommant une API

### Semaine 5 : Back-end, introduction
Choisir UN langage : Node.js/Express ou Python/Flask. (À partir d'ici, adapter les exemples à votre choix.)
- [ ] Lun : installation, premier serveur, routes
- [ ] Mar : requêtes et réponses HTTP (GET, POST, codes de statut, en-têtes)
- [ ] Mer : gabarits/templating ou API JSON
- [ ] Jeu : formulaires côté serveur, validation des entrées
- [ ] Ven : début du projet fil rouge (structure, routes)
- [ ] Sam : révision
- **Livrable** : serveur avec plusieurs routes

### Semaine 6 : Authentification et sessions
- [ ] Lun : cookies et sessions
- [ ] Mar : hash de mots de passe (bcrypt/argon2), inscription et connexion
- [ ] Mer : JWT et différences avec les sessions
- [ ] Jeu : rôles et autorisations (utilisateur/admin)
- [ ] Ven : intégrer l'authentification dans le projet fil rouge
- [ ] Sam : révision
- **Livrable** : comptes utilisateurs fonctionnels

### Semaine 7 : Bases de données SQL
- [ ] Lun : SQL (SELECT, INSERT, UPDATE, DELETE), SQLite ou PostgreSQL
- [ ] Mar : jointures, clés étrangères, modélisation
- [ ] Mer : requêtes préparées, connexion depuis le back-end
- [ ] Jeu : migrations, ORM (optionnel)
- [ ] Ven : brancher la base dans le projet fil rouge
- [ ] Sam : révision
- **Livrable** : projet fil rouge avec base de données

### Semaine 8 : Finalisation du projet fil rouge
- [ ] Lun à Mer : fonctionnalités manquantes (CRUD complet, tableau de bord, API)
- [ ] Jeu : tests manuels, README, déploiement (Render, Railway ou VPS)
- [ ] Ven : relecture du code
- [ ] Sam : bilan de phase, mise à jour du journal
- **Jalon 1** : application web avec authentification + BDD, sur GitHub

---
## PHASE 2 : Cybersécurité (S9 à S18)

### Semaine 9 : Fondamentaux de la sécurité et cryptographie
- [ ] Lun : triade CIA, menaces, vocabulaire. MOOC SecNumacademie (ANSSI, en français)
- [ ] Mar : cryptographie (hash, chiffrement symétrique/asymétrique, signatures)
- [ ] Mer : TLS/HTTPS, certificats
- [ ] Jeu : gestion des mots de passe, MFA
- [ ] Ven : TryHackMe : parcours Pre-Security (début)
- [ ] Sam : révision
- **Livrable** : fiche de synthèse sur la cryptographie

### Semaine 10 : Réseau offensif et défensif
- [ ] Lun : Wireshark : capturer et lire des paquets
- [ ] Mar : Nmap : découverte et scan de ports (sur votre VM ou TryHackMe)
- [ ] Mer : services courants (SSH, FTP, SMB, DNS)
- [ ] Jeu : pare-feu et segmentation
- [ ] Ven : TryHackMe : Pre-Security (fin)
- [ ] Sam : révision + write-up
- **Livrable** : write-up d'une analyse Nmap + Wireshark

### Semaine 11 : Burp Suite et injections SQL
- [ ] Lun : installer Burp Suite Community, proxy et interception
- [ ] Mar : PortSwigger : SQL injection (premiers labs)
- [ ] Mer : PortSwigger : SQL injection (suite)
- [ ] Jeu : comprendre comment prévenir (requêtes préparées)
- [ ] Ven : Root-Me ou TryHackMe : challenges d'injection
- [ ] Sam : révision + write-up
- **Livrable** : au moins 5 labs PortSwigger terminés

### Semaine 12 : XSS
- [ ] Lun : XSS réfléchi et stocké
- [ ] Mar : XSS basé sur le DOM
- [ ] Mer : contournements de filtres, CSP
- [ ] Jeu : PortSwigger : labs XSS
- [ ] Ven : tester et corriger les XSS dans le projet fil rouge
- [ ] Sam : révision + write-up
- **Livrable** : projet fil rouge protégé contre XSS

### Semaine 13 : Authentification, contrôle d'accès, CSRF
- [ ] Lun : failles d'authentification (force brute, réinitialisation de mot de passe)
- [ ] Mar : contrôle d'accès défaillant et IDOR
- [ ] Mer : CSRF et cookies SameSite
- [ ] Jeu : PortSwigger : labs correspondants
- [ ] Ven : auditer l'authentification du projet fil rouge
- [ ] Sam : révision + write-up
- **Livrable** : liste de failles trouvées et corrigées dans votre projet

### Semaine 14 : SSRF, traversée de chemins, uploads, désérialisation
- [ ] Lun : SSRF
- [ ] Mar : path traversal et inclusion de fichiers
- [ ] Mer : failles d'upload de fichiers
- [ ] Jeu : injection de commandes, désérialisation non sûre
- [ ] Ven : PortSwigger : labs
- [ ] Sam : révision + write-up
- **Livrable** : cumul d'au moins 30 labs PortSwigger

### Semaine 15 : Linux offensif
- [ ] Lun : énumération (processus, SUID, cron, services)
- [ ] Mar : élévation de privilèges Linux
- [ ] Mer : reverse shells, transfert de fichiers (en environnement de lab uniquement)
- [ ] Jeu : TryHackMe : Jr Penetration Tester (module 1)
- [ ] Ven : machine TryHackMe n°1
- [ ] Sam : révision + write-up
- **Livrable** : write-up de la première machine

### Semaine 16 : Défense, logs et durcissement
- [ ] Lun : logs, journalisation, détection (SIEM : notions)
- [ ] Mar : durcissement de serveur (SSH, utilisateurs, mises à jour)
- [ ] Mer : durcissement d'une application web (en-têtes de sécurité, rate limiting)
- [ ] Jeu : gestion des dépendances et vulnérabilités (npm audit, pip-audit, Dependabot)
- [ ] Ven : machine TryHackMe n°2
- [ ] Sam : révision + write-up
- **Livrable** : checklist de durcissement personnelle

### Semaine 17 : Audit complet du projet fil rouge
- [ ] Lun à Mer : audit de l'application selon l'OWASP Top 10 (outils : Burp, ZAP)
- [ ] Jeu : corrections et retest
- [ ] Ven : machine TryHackMe ou HackTheBox n°3
- [ ] Sam : rapport d'audit (format professionnel : constat, risque, recommandation)
- **Livrable** : rapport d'audit de votre propre application

### Semaine 18 : Tampon et consolidation
- [ ] Lun à Jeu : rattraper les retards, refaire les sujets difficiles, finir Jr Penetration Tester
- [ ] Ven : challenges Root-Me variés
- [ ] Sam : bilan de phase
- **Jalon 2** : au moins 30 labs PortSwigger + 3 machines résolues

---
## PHASE 3 : OSINT (S19 à S22)

### Semaine 19 : Méthodologie OSINT
- [ ] Lun : cycle du renseignement, définir un besoin, périmètre
- [ ] Mar : cadre légal (RGPD, vie privée), éthique, sécurité opérationnelle (profils d'enquête, VM)
- [ ] Mer : vérification des sources, biais, traçabilité (captures, archivage)
- [ ] Jeu : recherche avancée (dorks Google, opérateurs)
- [ ] Ven : exercices (quiz Sector035)
- [ ] Sam : révision
- **Livrable** : fiche méthodologique personnelle

### Semaine 20 : Images, géolocalisation, médias
- [ ] Lun : recherche d'image inversée, métadonnées (EXIF)
- [ ] Mar : géolocalisation (indices visuels, cartes, imagerie satellite)
- [ ] Mer : vérification d'images et de vidéos
- [ ] Jeu : guides et exercices Bellingcat
- [ ] Ven : défis de géolocalisation
- [ ] Sam : révision + write-up
- **Livrable** : write-up d'une géolocalisation

### Semaine 21 : Infrastructure, domaines, entreprises
- [ ] Lun : DNS, WHOIS, certificats (crt.sh), sous-domaines
- [ ] Mar : Shodan, Censys (exposition de services)
- [ ] Mer : Wayback Machine, archives
- [ ] Jeu : registres d'entreprises, sources publiques (organisations seulement)
- [ ] Ven : reconnaissance OSINT sur un domaine dont vous avez l'autorisation (le vôtre ou un cadre de lab)
- [ ] Sam : révision + write-up
- **Livrable** : rapport de reconnaissance

### Semaine 22 : Projet OSINT et tampon
- [ ] Lun à Mer : enquête complète sur un cas fictif ou public (organisation, événement)
- [ ] Jeu : rédaction du rapport (sources, niveau de confiance, chronologie)
- [ ] Ven : CTF OSINT (Trace Labs ou équivalent)
- [ ] Sam : bilan de phase
- **Jalon 3** : rapport OSINT complet

---
## PHASE 4 : Consolidation (S23 à S26)

### Semaine 23 : CTF
- [ ] Lun à Jeu : CTF réguliers (picoCTF, HackTheBox, CTFtime)
- [ ] Ven : rejoindre un CTF en direct
- [ ] Sam : write-ups

### Semaine 24 : Portfolio
- [ ] Lun à Mer : mettre en forme les write-ups (blog ou GitHub Pages)
- [ ] Jeu : README du projet fil rouge, rapport d'audit propre
- [ ] Ven : profil GitHub et LinkedIn
- [ ] Sam : relecture

### Semaine 25 : Préparation de certification (optionnelle)
- [ ] Lun à Jeu : choisir : CompTIA Security+ (généraliste), eJPT ou PNPT (pentest)
- [ ] Ven : examen blanc
- [ ] Sam : points faibles à retravailler

### Semaine 26 : Bilan et suite
- [ ] Lun à Mer : combler les lacunes
- [ ] Jeu : définir la spécialisation (pentest, SOC/blue team, dev sécurisé, OSINT/CTI)
- [ ] Ven : plan des 3 mois suivants
- [ ] Sam : bilan final
- **Jalon 4** : portfolio avec 5 à 10 write-ups
