* **Créer la branche `dev` avec ses modifs locales et la pousser sur GitHub :**
  ```bash
  git checkout -b dev
  git add .
  git commit -m "Description des modifications"
  git push --set-upstream origin dev
  ```
* **Récupérer la branche `dev` sur un autre ordinateur :**
  * *Dépôt déjà présent :*
    ```bash
    git fetch origin
    git checkout dev
    ```
  * *Dépôt non encore installé :*
    ```bash
    git clone -b dev https://github.com/hbulou/ATOMOD.git
    ```
* **Vérifier et changer de branche :**
  ```bash
  git branch          # Affiche la branche active (*)
  git checkout main   # Bascule sur la version stable
  git checkout dev    # Bascule sur la version en développement
  ```

---

### 4. Fusionner les branches (`Merge`)
* **Intégrer `dev` dans `main` (publier le développement) :**
  ```bash
  git checkout dev && git add . && git commit -m "Finalisation" && git push origin dev
  git checkout main
  git pull origin main
  git merge dev
  git push origin main
  ```
  *(Optionnel pour nettoyer ensuite : `git branch -d dev` puis `git push origin --delete dev`)*

* **Répercuter une mise à jour de `main` vers `dev` :**
  ```bash
  git checkout main && git pull origin main
  git checkout dev
  git merge main
  git push origin dev
  ```

