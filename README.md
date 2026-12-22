# TP1 Git — Git pour l'ingénierie logicielle

Dépôt GitHub : `https://github.com/lahsainiyassine/tp1-git`  
Cours 16 DevOps — Lab 1 (`labs/295`) : commits atomiques, historique, synchronisation GitHub, branches et fusion (`merge --no-ff`).

---

## Étape 1 — Vérification et configuration initiale de Git

![Configuration initiale de Git](screenshots/01-etape1-git-config.png)

## Étapes 2 & 3 — Création du dépôt local `sandwich` et fichier `burger.txt` non suivi

![Création du dépôt sandwich et fichier untracked](screenshots/02-etapes2-3-init-sandwich-untracked.png)

## Étape 4 — Workflow `git add` / `git diff --cached` / `git commit`

![Index et premier commit burger.txt](screenshots/03-etape4-add-diff-cached-commit.png)

## Étape 5 — Comparaison `git diff` vs `git diff --cached`

![Comparaison working directory vs index](screenshots/04-etape5-diff-vs-diff-cached.png)

## Étapes 6 & 7 — Commits atomiques (6+ commits) et visualisation de l'historique

![Historique des commits atomiques](screenshots/05-etapes6-7-commits-atomiques-log.png)

## Étape 8 — Annulation : `git reset <file>` et `git checkout -- <file>`

![Unstage avec reset et annulation avec checkout](screenshots/06-etape8-reset-et-checkout.png)

## Étapes 9 & 10 — Voyage dans le temps (`detached HEAD`) et retour sur `main`

![Mode detached HEAD et git log --all](screenshots/07-etapes9-10-detached-head-et-retour.png)

## Étapes 11 à 14 — Dépôt `TP_GiT` (`clone`, `description.txt` et `push`)

![Clonage, commits description.txt et push](screenshots/08-etapes11-14-tp-git-clone-commits-push.png)

## Étapes 15 & 16 — Seconde copie `tmp/TP_GiT`, `git pull` et restauration

![Seconde copie pull et restauration de fichier supprimé](screenshots/09-etapes15-16-tmp-clone-pull-restauration.png)

## Étapes 17 & 18.1–18.4 — Branche `fr-main` et 4 commits atomiques sur `Test.java`

![Branche fr-main et commits Test.java](screenshots/10-etapes17-18-branches-fr-main.png)

## Étape 18.5 — Compilation et exécution de `test.Test` (`1`, `2`, `3`)

![Compilation et exécution Java Test](screenshots/11-etape18-compilation-java-test.png)

## Étape 18.6 — Fusion (`merge --no-ff fr-main`) et graphe final

![Merge de fr-main dans main et graphe Git](screenshots/12-etape18-merge-et-graphe-final.png)

---

## Réponses aux Exercices (Q1 à Q29)

- **Q1 (Trois zones Git)** : *Working directory* (fichiers sur disque, `git diff`), *Staging area / Index* (préparé via `git add`, `git diff --cached`), *Repository* (historique des commits via `git log`).
- **Q2 (`burger.txt` untracked)** : Le fichier vient d'être créé et n'est pas encore suivi ; `git add burger.txt` l'ajoute à l'index.
- **Q3 (`git diff` vs `git diff --cached`)** : `git diff` compare le working directory avec l'index ; `git diff --cached` compare l'index avec `HEAD` afin de vérifier exactement ce qui va être committé.
- **Q4 (Entrée dans l'historique)** : La modification préparée dans l'index entre dans le dépôt au moment du `git commit`.
- **Q5 (Commit atomique)** : 1 commit = 1 création ou 1 modification ciblée, pour garder un historique clair et réversible.
- **Q6 (`hot_dog.txt`)** : Création du fichier, `git add hot_dog.txt`, puis `git commit -m "Ajout hot_dog.txt"`.
- **Q7 (`git diff` après ajout partiel)** : Les modifications déjà indexées (`staged`) n'apparaissent plus dans `git diff` mais dans `git diff --cached` ; les modifications suivantes non ajoutées apparaissent dans `git diff`.
- **Q8 (Relecture avant `git add`)** : `git diff` permet d'auditer les changements locaux avant de les placer dans l'index.
- **Q9 (`git log --graph --pretty=short`)** : Affiche l'arbre ASCII des commits et met en évidence les branches et les commits de fusion.
- **Q10 (`git reset burger.txt`)** : Retire `burger.txt` de l'index sans perdre les modifications présentes sur disque.
- **Q11 (`git checkout -- burger.txt`)** : Écrase les modifications locales non indexées par la version du dernier commit (perte irréversible du brouillon local).
- **Q12 (Retirer de l'index)** : `git reset <fichier>` remet le fichier à l'état *modified (unstaged)* dans `git status`.
- **Q13 (Annuler complètement une modification)** : `git reset <fichier>` (si indexé) suivi de `git checkout -- <fichier>`.
- **Q14 (`git checkout <COMMIT_ID>`)** : Replace les fichiers à l'état du commit ciblé ; `git log` n'affiche que les ancêtres de ce commit.
- **Q15 (`git log --all`)** : Permet de revoir l'ensemble des branches et des commits postérieurs même en mode `detached HEAD`.
- **Q16 (`detached HEAD`)** : `HEAD` pointe sur un commit et non sur une branche ; pour conserver de nouveaux commits faits dans cet état, il faut créer une branche (`git checkout -b <branche>`).
- **Q17 (Retour à l'état récent)** : `git checkout main` (ou `master`) suivi de `git status`.
- **Q18 (`git clone` et `remote`)** : Configure automatiquement le dépôt distant sous le nom `origin` (`git remote -v`).
- **Q19 (`commit` vs `push`)** : `git commit` reste local ; `git push` publie l'historique vers GitHub.
- **Q20 (`git push origin main/master`)** : Envoie les commits de la branche locale vers le dépôt distant `origin`.
- **Q21 (`git pull`)** : Récupère et fusionne les nouveaux commits distants dans la seconde copie (`tmp/TP_GiT`).
- **Q22 (Restauration de `description.txt` supprimé)** : Via `git checkout -- description.txt` ou `git restore description.txt`.
- **Q23 (Copie clonée avant un push)** : Elle ne contient pas les nouveaux commits tant qu'on n'a pas exécuté `git pull`.
- **Q24 (Branche active)** : Marquée par `*` dans `git branch` et affichée par `git status`.
- **Q25 (`git branch fr-main`)** : Crée la branche sans changer de branche active ; il faut `git checkout fr-main` pour basculer.
- **Q26 (`git checkout fr-main`)** : Place `HEAD` sur la branche `fr-main` (contrairement au checkout d'un hash qui place en `detached HEAD`).
- **Q27 (1 commit par `println`)** : Permet une granularité atomique (`Affiche 1`, `Affiche 2`, `Affiche 3`).
- **Q28 (Sens du `merge`)** : `git merge fr-main` exécuté depuis `main`/`master` intègre `fr-main` dans la branche courante.
- **Q29 (Commit de merge)** : Commit à 2 parents visible là où deux lignes se rejoignent dans `git log --graph --pretty=short`.
