
Si vous avez un fichier script.py dans un dossier nommé src, utilisez son chemin relatif :
<pre>
1. Ajouter un fichier spécifique situé dans un sous-dossier
   git add src/script.py
</pre>
<pre>
2. Ajouter tout le contenu d'un répertoire
  Pour ajouter tous les fichiers d'un dossier d'un seul coup :
  git add nom_du_repertoire/
</pre>
<pre>
3. Ajouter tous les fichiers modifiés (la méthode "globale")
Si vous avez ajouté ou modifié plusieurs fichiers un peu partout, vous pouvez tout ajouter d'un coup avec :
  git add .
(Le point . signifie "ici et tous les sous-répertoires")
</pre>

Il ne suffit pas de faire git add pour que le fichier soit sur GitHub. Il faut suivre ces trois étapes :
<pre>
git add : Vous placez le fichier dans la "zone de transit" (Staging Area). C'est comme préparer un carton avant un déménagement.

git commit -m "votre message" : Vous validez les changements. C'est comme fermer le carton et y coller une étiquette.

git push : Vous envoyez le tout sur les serveurs de GitHub.
</pre>

<pre>
 Vérifier ce qui est prêt à être envoyé
À tout moment, vous pouvez taper cette commande pour voir quels fichiers sont suivis (en vert) ou non suivis (en rouge) : 
   git status
</PRE>

----------------------------------------------------------------------------------