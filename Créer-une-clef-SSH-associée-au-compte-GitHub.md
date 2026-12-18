La procédure consiste à d'abord créer localement, sur votre ordinateur, une clef SSH, puis à copier sa partie publique dans les paramètres GitHub.

Procédure sous linux en ligne de commande :

1. **Générer une nouvelle clé SSH (Ed25519)** (si vous n'en avez pas encore une existante)
   ```bash
   ssh-keygen -t ed25519 -C "bulou@lawrence"
   ```
   * Appuyez sur `Entrée` à chaque question pour accepter l'emplacement par défaut (`~/.ssh/id_ed25519`) et définir (ou laisser vide) une phrase de passe (*passphrase*).
   * *Vérification :* la commande doit se terminer en affichant un petit motif graphique (*randomart*) et les chemins des fichiers créés (`id_ed25519` et `id_ed25519.pub`).

2. **Démarrer l'agent SSH et lui ajouter votre clé**
   ```bash
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519
   ```
   * *Vérification :* le terminal doit répondre `Identity added: /home/bulou/.ssh/id_ed25519 (bulou@lawrence)`.

3. **Afficher et copier votre clé publique**
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
   * Sélectionnez et copiez l'intégralité de la ligne affichée (elle commence par `ssh-ed25519` et se termine par `bulou@lawrence`).
   * *Vérification :* assurez-vous d'avoir bien copié le fichier `.pub` (clé publique) et non `id_ed25519` (clé privée).

4. **Ajouter la clé sur votre compte GitHub**
   * Dans votre navigateur, connectez-vous à GitHub et allez dans **Settings** (en cliquant sur votre photo de profil en haut à droite).
   * Dans le menu de gauche, cliquez sur **SSH and GPG keys**.
   * Cliquez sur le bouton vert **New SSH key**.
   * Donnez-lui un titre explicite (ex. `lawrence - Debian 13`), laissez le type sur **Authentication Key**, collez le contenu dans le champ **Key**, puis cliquez sur **Add SSH key**.
   * *Vérification :* la clé `lawrence - Debian 13` doit maintenant apparaître dans la liste de vos clés SSH sur GitHub.

5. **Tester la connexion SSH**
   De retour dans votre terminal :
   ```bash
   ssh -T git@github.com
   ```
   * *Vérification :* GitHub doit répondre `Hi hbulou! You've successfully authenticated, but GitHub does not provide shell access.`

6. **Cloner le dépôt ATOMOD**
   ```bash
   cd ~/src
   git clone git@github.com:hbulou/ATOMOD.git
   ```
   * *Vérification :* le dossier `~/src/ATOMOD` est créé et le téléchargement se termine sans erreur de permission.