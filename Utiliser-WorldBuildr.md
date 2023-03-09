# Comment utiliser WorldBuildr
Au démarrage de WorldBuildr, l'interface suivant vous est présentée :
![image](https://user-images.githubusercontent.com/75910757/224047235-2240325f-b407-49b6-a57b-1492f3988bdf.png)

## Panneau d'action
A gauche, se trouve le panneau d'action. Celui-ci permet d'effectuer d'actions différentes dans l'éditeur comme l'ajout et la suppression d'une image.

### Gestion de fichier
![image](https://user-images.githubusercontent.com/75910757/224048075-d51781ba-6a13-42b3-b856-711ff58ce0ba.png)
1. Sauvegarder : Ouvre l'explorateur de fichier et demande de choisir un dossier de sauvegarde. Le niveau est sauvegardé dans le dossier choisi dans un fichier JSON.
2. Charger : Ouvre l'explorateur de fichier et demande de choisir un fichiers JSON. Le fichier est ensuite chargé dans l'éditeur. Ceci remplace l'état actuel de l'éditeur.
2. Importer : Ouvre l'explorateur de fichier et demande de choisir un fichiers JSON. Le fichier est ensuite chargé dans l'éditeur. Contrairement à l'action "Charger", celle-ci ajoute les données à l'editeur sans remplacer l'état actuel.

### Création et suppression
![image](https://user-images.githubusercontent.com/75910757/221505081-bd062541-d40f-4f46-ad02-860bc31184bd.png) 
1. Ajouter un sprite : Ouvre l'explorateur de fichier et demande de choisir une image. Si l'image est valide, elle est copié dans le dossier du projet actuel et ensuite ajouté à l'éditeur. (Raccourci Ctrl+N)
2. Dupliquer la sélection : Tout les images actuellement sélectionnées sont dupliqué. (Raccourci Ctrl+V)
3. Suppression de la sélection : Tout les images sélectionnées sont supprimé. Les fichier qui ensuite ne sont plus présent dans l'éditeur ne sont pas supprimé ! (Raccourci Delete)

### Historique
![image](https://user-images.githubusercontent.com/75910757/221506261-36ecb22b-394a-4143-a08c-00b1719ee1da.png) 
1. Annuler la dernière action : L'action précédente est annulé. L'éditeur mémorise les 100 dernières actions. (Raccourci Ctrl+Z)
2. Rétablir la dernière action annulée : L'action précédemment annulé et rétablit. (Raccourci Ctrl+Y)

### Séléction
![image](https://user-images.githubusercontent.com/75910757/221507008-595391a1-cb85-4d3f-a247-f3dfa83ec26d.png) 
1. Sélectionner tout les sprites : Sélectionne tout les images. (Raccourci Ctrl+A)
2. Désélectionner tout les sprites : Désélectionne tout les images. (Raccourcis : Clic droit || Clic gauche sur une zone vide de l'éditeur)

### Scène
![image](https://user-images.githubusercontent.com/75910757/224049851-4ec1a8b4-d5c6-4cc3-8b07-5c772f9de926.png)
1. Ajouter un arrière-plan : Ouvre l'explorateur de fichier et demande de choisir une image. Si l'image est valide, elle est copié dans le dossier du projet actuel et ensuite mis en arrière fond dans l'éditeur. Cette image est fixe et ne peut pas être modifié comme les autres. Si une image est déjà en arrière-fond, elle est remplacé.
2. Supprimer l'arrière-plan : Supprime l'image mis en arrière-fond dans l'éditeur. Cette action ne supprime pas le fichier depuis le dossier du projet.
3. Changer la taille : Ouvre un dialogue permettant de changer la taille de la scène.

### Options
![image](https://user-images.githubusercontent.com/75910757/224051989-ae3d8193-cae7-44a3-8206-04455af1bd8b.png)
1. Aligner aux sprites : Si cette case est coché, un sprite déplacé s'aligne aux autres sprites présents dans la scène
2. Utiliser la grille : Si cette case est coché, un sprite déplacé s'aligne sur une grille invisible.
3. Taille de la grille : Définit la taille des cellules de la grille activé par l'option precédante.

## Panneau de détails
En dessous de la scène, se trouve le menu de détails. Celui-ci permet de visionner et de modifier les détails de la dernière image sélectionnée.
Si aucune image n'est sélectionné, les champs d'édition sont désactivé.

### Options d'intervalles
![image](https://user-images.githubusercontent.com/75910757/221509242-9d058d96-1e5d-4e2b-a539-0d214deba940.png)
1. Position : Modifie la valeur des intervalles sur les champs de position.
2. Rotation : Modifie la valeur des intervalles sur le champ de rotation.

### Position
![image](https://user-images.githubusercontent.com/75910757/224054204-8cc49fc0-7305-4976-8ed1-c65b5b3ec344.png)
1. X : Affiche et modifie la position horizontale de l'image. Sa valeur est limité à ce que l'image ne sort pas de la scène. Ce champs ne peut que contenir que de nombres réel.
2. Y : Affiche et modifie la position verticale de l'image. Sa valeur est limité à ce que l'image ne sort pas de la scène. Ce champs ne peut que contenir que de nombres réel.
3. Z : Affiche et modifie le z-index de l'image. Limité entre 0 et 10000. Ce champs ne peut que contenir que de nombres réel.

### Taille
![image](https://user-images.githubusercontent.com/75910757/221510588-71f3a7c6-9e0d-45b1-ad40-5d934a163ff2.png) 

Affiche et modifie le multiplicateur de taille de l'image. Sa valeur est limité entre 0.05 et 5. Ce champs peut contenir un nombre à virgule.

### Rotation
![image](https://user-images.githubusercontent.com/75910757/221511414-a923e762-6f57-4dba-a125-99633a6d22bd.png) 

Affiche et modifie la rotation de l'image en degrés. Sa valeur est limité entre 0 et 360. Ce champs ne peut contenir que de nombres réel.

### Opacité
![image](https://user-images.githubusercontent.com/75910757/224054558-628cfd5f-6099-487c-8f17-35b8d5fc9e7a.png)

Affiche et modifie l'opacité de l'image. Sa valeur est un pourcentage. 

### Tags
![image](https://user-images.githubusercontent.com/75910757/224054686-639386b8-1b6b-44a6-9a71-2e23b219f2d9.png)

Ouvre un dialogue qui permet d'éditer la tag de l'image. Ce dialogue permet aussi d'utiliser des tag d'autres sprites

## Liste des raccourci
* Ctrl+S : Sauvegarder. Si le niveau a déjà été sauvegardé, l'explorateur de fichier n'est pas ouvert et la sauvegarde est effectué sur le fichier chargé
* Ctrl+Shift+S : Sauvegarder. Si shift est appuyé lors du Ctrl+S, l'explorateur de fichier est ouvert même si un chemin par défaut est défini.
* Ctrl+I : Importer.
* Ctrl+O : Charger.
* Ctrl+N : Ajouter une image.
* Ctrl+V : Dupliquer la selection.
* Ctrl+[Flèche]+V : Dupliquer la selection. Les images dupliqué sont aligné dans la direction de la flèche appuyée.
* Delete : Supprimer la selection.
* Ctrl+Z : Annuler la dernière action.
* Ctrl+Y : Rétablir la dernière action annulée.
* Ctrl+A : Tout sélectionner.
* Escape : Tout désélectionner.