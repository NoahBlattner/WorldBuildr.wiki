# Importer des niveau dans votre projet
Cette page explique comment vous pouvez importer les niveaux créé dans votre projet.

## Fichiers
Transfert des fichier depuis WorldBuildr vers votre projet.

1. Copiez le fichier de sauvegarde de votre niveau dans votre projet.
2. Copiez les images depuis la dossier "res/images" dans les dossiers de WorldBuildr dans le dossier "res/images" de votre projet.
3. Importez la classe LevelLoader dans votre projet. Vous pouvez trouvez ces classes dans le dossier "exportFiles" de ce GitHub.

## Code
Génération de niveau.

1. Instanciez un nouveau LevelLoader en lui passant les paramètres suivants : 
![image](https://user-images.githubusercontent.com/75910757/224105246-517a00b7-195d-4c26-82c4-6b2f2a1b6cd9.png)
    * La GameScene dans laquelle les niveaux sont généré.
    * Le chemin du dossier dans lequel se trouvent les fichier de niveaux JSON
2. Pour ensuite générer un niveau, appelez la fonction "loadLevel" avec en paramètre le nom du niveau (le nom du fichier). L'extension ".json" n'est pas obligatoire. Cette fonction prend en charge la lecture du fichier et la génération des images. 
![image](https://user-images.githubusercontent.com/75910757/224104941-d6f9b4e0-6d3c-45db-86de-0fb19a0f15ad.png)
3. Vous pouvez ensuite générer de nouveau niveau avec la même instance de LevelLoader. 

Si vous avez appliqué des tags sur vos images, il est nécessaire d'adapter la classe LevelLoader à prendre ceci en compte. Il sera ainsi possible par exemple, de générer une sous-classe spécifique selon le tag (générer un Player au lieu d'un Sprite si le tag est "player").
