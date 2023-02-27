# Comment utiliser WorldBuildr
Au démarrage de WorldBuildr, l'interface suivant vous est présentée :
![image](https://user-images.githubusercontent.com/75910757/221498256-5908e8cb-0b23-4218-b832-72088efeae87.png)

## Panneau d'action
A gauche, se trouve le panneau d'action. Celui-ci permet d'effectuer d'actions différentes dans l'éditeur comme l'ajout et la suppression d'une image.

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

### Autres actions
![image](https://user-images.githubusercontent.com/75910757/221507572-dcaa8493-f51b-4b27-b478-ca20aac0a80e.png) 
1. Ajouter un arrière-plan : Ouvre l'explorateur de fichier et demande de choisir une image. Si l'image est valide, elle est copié dans le dossier du projet actuel et ensuite mis en arrière fond dans l'éditeur. Cette image est fixe et ne peut pas être modifié comme les autres. Si une image est déjà en arrière-fond, elle est remplacé.
2. Supprimer l'arrière-plan : Supprime l'image mis en arrière-fond dans l'éditeur. Cette action ne supprime pas le fichier depuis le dossier du projet.

## Panneau de détails
En dessous de la scène, se trouve le menu de détails. Celui-ci permet de visionner et de modifier les détails de la dernière image sélectionnée.
Si aucune image n'est sélectionné, les champs d'édition sont désactivé.

### Options d'intervalles
![image](https://user-images.githubusercontent.com/75910757/221509242-9d058d96-1e5d-4e2b-a539-0d214deba940.png)
1. Position : Modifie la valeur des intervalles sur les champs de position.
2. Rotation : Modifie la valeur des intervalles sur le champ de rotation.

### Position
![image](https://user-images.githubusercontent.com/75910757/221509750-aa83ed3c-7ea5-4961-ad97-e429bb9bc344.png)
1. X : Affiche et modifie la position horizontale de l'image. Sa valeur est limité à ce que l'image ne sort pas de la scène. Ce champs ne peut que contenir que de nombres réel.
2. Y : Affiche et modifie la position verticale de l'image. Sa valeur est limité à ce que l'image ne sort pas de la scène. Ce champs ne peut que contenir que de nombres réel.

### Taille
![image](https://user-images.githubusercontent.com/75910757/221510588-71f3a7c6-9e0d-45b1-ad40-5d934a163ff2.png) 

Affiche et modifie le multiplicateur de taille de l'image. Sa valeur est limité entre 0.05 et 10. Ce champs peut contenir un nombre à virgule.

### Rotation
![image](https://user-images.githubusercontent.com/75910757/221511414-a923e762-6f57-4dba-a125-99633a6d22bd.png) 

Affiche et modifie la rotation de l'image en degrés. Sa valeur est limité entre 0 et 360. Ce champs ne peut contenir que de nombres réel.