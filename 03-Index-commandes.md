# Index des commandes (Linux / Git Bash / Kali)

Légende : **[Git Bash + Kali]** = fonctionne dans les deux · **[Kali]** = seulement sous Linux (la VM)

Règle d'or : Linux distingue les majuscules et les minuscules (`Desktop` ≠ `desktop`). Utilisez la touche **Tab** pour compléter les noms.

---

## 1. Savoir où l'on est et se déplacer

| Commande | Utilité | Exemple |
|---|---|---|
| `pwd` | Affiche le dossier actuel (« print working directory ») | `pwd` → `/c/Users/remim` |
| `ls` | Liste les fichiers et dossiers | `ls` |
| `ls -l` | Liste détaillée (permissions, propriétaire, taille, date) | `ls -l` |
| `ls -a` | Affiche aussi les fichiers cachés (commençant par un point) | `ls -a` |
| `ls -la` | Les deux combinés | `ls -la` |
| `ls -R` | Liste récursivement tous les sous-dossiers | `ls -R tp1` |
| `ls -d nom` | Vérifie qu'un dossier existe, sans lister son contenu | `ls -d curseforge` |
| `cd dossier` | Entre dans un dossier | `cd Desktop` |
| `cd ..` | Remonte au dossier parent | `cd ..` |
| `cd ~` ou `cd` | Retourne au dossier personnel | `cd ~` |
| `cd -` | Retourne au dossier précédent | `cd -` |

Raccourcis de chemins : `~` = dossier personnel · `.` = dossier actuel · `..` = dossier parent · `/` = racine.

---

## 2. Créer, copier, déplacer, supprimer

| Commande | Utilité | Exemple |
|---|---|---|
| `mkdir nom` | Crée un dossier | `mkdir tp1` |
| `mkdir -p a/b/c` | Crée toute l'arborescence d'un coup | `mkdir -p docs/notes` |
| `touch fichier` | Crée un fichier vide (ou met à jour sa date) | `touch a.txt` |
| `cp source dest` | Copie un fichier | `cp a.txt copie.txt` |
| `cp -r dossier dest` | Copie un dossier et son contenu | `cp -r tp1 tp1-sauvegarde` |
| `mv source dest` | Déplace **ou renomme** | `mv a.txt docs/` · `mv a.txt z.txt` |
| `rm fichier` | Supprime un fichier (définitif, pas de corbeille) | `rm a.txt` |
| `rm -r dossier` | Supprime un dossier et son contenu | `rm -r tp1` |
| `rm -rf dossier` | Idem, sans demander confirmation (**dangereux**) | `rm -rf curseforge` |
| `rmdir dossier` | Supprime un dossier **vide** (plus sûr) | `rmdir docs/notes` |

Prudence : `rm` n'a pas de corbeille. Vérifiez toujours le nom avec `ls` avant de supprimer.

---

## 3. Lire et écrire dans des fichiers

| Commande | Utilité | Exemple |
|---|---|---|
| `cat fichier` | Affiche tout le contenu | `cat journal.md` |
| `less fichier` | Lit page par page (`q` pour quitter, `/mot` pour chercher) | `less journal.md` |
| `head -n 10 fichier` | Affiche les 10 premières lignes | `head -n 10 journal.md` |
| `tail -n 10 fichier` | Affiche les 10 dernières lignes | `tail -n 10 journal.md` |
| `tail -f fichier` | Suit un fichier en direct (utile pour les logs) | `tail -f /var/log/syslog` |
| `echo "texte"` | Affiche du texte | `echo "bonjour"` |
| `echo "texte" > fichier` | Écrit dans un fichier (**écrase** l'ancien contenu) | `echo "salut" > a.txt` |
| `echo "texte" >> fichier` | Ajoute à la fin du fichier | `echo "suite" >> a.txt` |
| `nano fichier` | Éditeur simple (`Ctrl+O` sauver, `Ctrl+X` quitter) | `nano a.txt` |
| `wc -l fichier` | Compte les lignes | `wc -l journal.md` |

---

## 4. Chercher

| Commande | Utilité | Exemple |
|---|---|---|
| `find . -name "*.txt"` | Cherche des fichiers par nom à partir d'ici | `find . -name "*.md"` |
| `grep "mot" fichier` | Cherche un mot dans un fichier | `grep "git" journal.md` |
| `grep -r "mot" .` | Cherche un mot dans tous les fichiers du dossier | `grep -r "TODO" .` |
| `grep -i "mot" fichier` | Ignore majuscules/minuscules | `grep -i "Linux" a.txt` |
| `which commande` | Indique où est installée une commande | `which git` |

---

## 5. Permissions et propriétaires

Lire une ligne de `ls -l` :
```
drwxr-xr-x 1 remim 197609 0 Sep 11 20:46 curseforge/
```
- 1er caractère : `d` = dossier, `-` = fichier, `l` = lien
- ensuite trois groupes de 3 : **propriétaire / groupe / autres**
- `r` = lecture (4) · `w` = écriture (2) · `x` = exécution (1)

| Commande | Utilité | Exemple |
|---|---|---|
| `chmod 755 fichier` | Change les permissions (755 = rwxr-xr-x) | `chmod 755 script.sh` |
| `chmod +x fichier` | Rend un fichier exécutable | `chmod +x script.sh` |
| `chown user fichier` | Change le propriétaire | `sudo chown kali fichier` |
| `sudo commande` | Exécute avec les droits administrateur **[Kali]** | `sudo apt update` |
| `whoami` | Affiche l'utilisateur courant | `whoami` |
| `id` | Affiche l'utilisateur et ses groupes | `id` |

---

## 6. Système et processus

| Commande | Utilité | Exemple |
|---|---|---|
| `uname -a` | Infos sur le système | `uname -a` |
| `df -h` | Espace disque libre/utilisé | `df -h` |
| `du -sh dossier` | Taille d'un dossier | `du -sh curseforge` |
| `free -h` | Mémoire (RAM) utilisée | `free -h` **[Kali]** |
| `ps aux` | Liste les processus en cours | `ps aux` |
| `top` / `htop` | Suivi des processus en direct (`q` pour quitter) | `top` **[Kali]** |
| `kill PID` | Arrête un processus | `kill 1234` |
| `date` | Date et heure | `date` |
| `history` | Historique des commandes tapées | `history` |
| `clear` ou `Ctrl+L` | Efface l'écran | `clear` |

---

## 7. Réseau (utile dès la semaine 1, jeudi)

| Commande | Utilité | Exemple |
|---|---|---|
| `ip a` | Affiche les adresses IP de la machine **[Kali]** | `ip a` |
| `ping hôte` | Teste si une machine répond (`Ctrl+C` pour arrêter) | `ping google.com` |
| `nslookup domaine` | Interroge le DNS | `nslookup github.com` |
| `curl URL` | Récupère une page web / appelle une API | `curl https://example.com` |
| `curl -I URL` | N'affiche que les en-têtes HTTP | `curl -I https://example.com` |
| `ssh user@hôte` | Connexion à distance | `ssh kali@192.168.1.10` |

---

## 8. Installer des logiciels (Kali / Debian)

| Commande | Utilité |
|---|---|
| `sudo apt update` | Met à jour la liste des paquets disponibles |
| `sudo apt full-upgrade -y` | Met à jour tous les paquets installés |
| `sudo apt install nom` | Installe un logiciel |
| `sudo apt remove nom` | Désinstalle un logiciel |
| `apt search mot` | Cherche un paquet |

---

## 9. Combiner les commandes

| Symbole | Utilité | Exemple |
|---|---|---|
| `\|` (pipe) | Envoie le résultat d'une commande à la suivante | `ls -la \| grep "txt"` |
| `>` | Redirige vers un fichier (écrase) | `ls > liste.txt` |
| `>>` | Redirige vers un fichier (ajoute) | `date >> log.txt` |
| `&&` | Lance la commande suivante seulement si la première réussit | `mkdir a && cd a` |
| `;` | Enchaîne sans condition | `cd a ; ls` |
| `*` | Joker : n'importe quels caractères | `rm *.txt` |

---

## 10. Obtenir de l'aide

| Commande | Utilité | Exemple |
|---|---|---|
| `commande --help` | Résumé rapide des options | `ls --help` |
| `man commande` | Manuel complet (`q` pour quitter) | `man ls` |
| `Tab` | Complète automatiquement un nom | `cd Des` + Tab |
| Flèche haut ↑ | Rappelle la commande précédente | |
| `Ctrl+C` | Interrompt la commande en cours | |
| `Ctrl+R` | Cherche dans l'historique des commandes | |

---

## 11. Git (semaine 1, mercredi)

| Commande | Utilité |
|---|---|
| `git init` | Transforme le dossier en dépôt Git |
| `git status` | Montre ce qui a changé |
| `git add .` | Prépare tous les fichiers modifiés pour le commit |
| `git commit -m "message"` | Enregistre une version avec un message |
| `git log` | Historique des commits |
| `git push` | Envoie les commits vers GitHub |
| `git pull` | Récupère les modifications de GitHub |
| `git config --global --list` | Affiche votre configuration |

---

## Exercice du jour, expliqué ligne par ligne

```bash
cd ~/Desktop/"Formation web dev"   # on va dans le dossier (les guillemets car le nom contient des espaces)
mkdir tp1                          # crée le dossier tp1
cd tp1                             # on entre dedans
mkdir -p docs/notes                # crée docs, puis notes à l'intérieur
touch a.txt b.txt                  # crée deux fichiers vides
ls -R                              # liste tout, y compris les sous-dossiers
```

Résultat attendu :
```
.:
a.txt  b.txt  docs

./docs:
notes

./docs/notes:
```

**À essayer pour comprendre** (dans `tp1`) :
```bash
echo "bonjour" > a.txt     # écrit dans a.txt
cat a.txt                  # lit le fichier : affiche bonjour
mv b.txt docs/notes/       # déplace b.txt dans docs/notes
ls -R                      # constatez le changement
cp a.txt docs/copie.txt    # copie
cd ..                      # on remonte
rm -r tp1                  # on supprime tout le dossier d'exercice
```
