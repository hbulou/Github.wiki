# Divergence entre le dépôt local (sur la machine pc-hervecal par exemple ) et le dépôt GitHub
```bulou@pc-hervecal:~/src/ATOMOD$ git pull
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
hint: your next pull:
hint: 
hint:   git config pull.rebase false  # merge
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
hint: 
hint: You can replace "git config" with "git config --global" to set a default
hint: preference for all repositories. You can also pass --rebase, --no-rebase,
hint: or --ff-only on the command line to override the configured default per
hint: invocation.
fatal: Need to specify how to reconcile divergent branches.
```

Git refuse de faire le pull tant qu'on ne lui dit pas comment fusionner ces deux historiques divergents.
Il y a 3 options pour débloquer la situation, de la plus simple à la plus propre :
## Option 1 : La méthode classique (Le "Merge") — Recommandé si vous débutez
Git va créer un commit spécial (un "commit de merge") qui va lier votre travail et celui de GitHub.

1. Autorisez le merge pour ce pull :

```Bash
git pull --no-rebase
```
2. Votre éditeur (Nano) va probablement s'ouvrir pour vous demander un message de commit (par défaut : "Merge branch 'main' of..."). Enregistrez (`Ctrl+O`, `Entrée`, `Ctrl+X`).

3. Pour que Git s'en souvienne et ne vous pose plus la question à l'avenir sur cette machine, tapez :

```Bash
git config --global pull.rebase false
```

## Option 2 : La méthode propre (Le "Rebase") — Historique linéaire
Au lieu de créer un commit de fusion, Git va prendre vos commits locaux, les mettre de côté temporairement, télécharger les commits de GitHub, puis réappliquer vos commits par-dessus. L'historique reste parfaitement droit.

1. Tentez le rebase :

```Bash
git pull --rebase
```
2. Pour définir ce comportement par défaut pour tous vos projets :

```Bash
git config --global pull.rebase true
```
⚠️ Attention : Si vous avez modifié exactement les mêmes lignes de code que vos collaborateurs sur GitHub, Git s'arrêtera et vous demandera de régler les conflits commit par commit.

## Option 3 : Vous voulez abandonner vos commits locaux ?
Si vous vous moquez de ce que vous avez commité localement sur votre PC et que vous voulez juste avoir la copie exacte de GitHub :

```Bash
git fetch origin
git reset --hard origin/main
```
## Que faire maintenant ?
Je vous conseille de taper git pull --no-rebase. C'est la méthode la plus sûre pour fusionner le projet ATOMOD sans risquer de réécrire l'historique par erreur.

Si des conflits apparaissent dans vos scripts Python, Git vous dira quels fichiers ouvrir pour choisir quelles lignes garder !