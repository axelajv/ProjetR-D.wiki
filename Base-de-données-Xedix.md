## Les pré-requis

Xedix étant une base de données développé et conçu pour fonctionner dans un environnement Linux, il vous faudra au préalable installer une version de ce dernier.

Nous vous conseillons si vous n'en posséder pas déjà une d'installer Ubuntu disponible [ici](http://www.ubuntu-fr.org/telechargement)

## Le téléchargement de Xedix

L'archive XediX:  http://dl.free.fr/h6qe7LV2M 

Dans cet archive au format "rar" une archive au format "tar.bz" qui contient la solution Xedix et le fichier Install qui contient toute les instructions pour son installation.


Nous appellerons INSTALL_DIR le chemin absolu menant au dossier d'installation de Xedix, dans la suite des documents.

## L'utilisation de Xedix

Pour lancer la base XediX, faites en ligne de commande:

cd INSTALL_DIR/bin/lance

Ici LOW est le nom de la base XediX que vous allez lancer. Par la suite, si vous avez d'autres bases, vous pouvez remplacer le nom LOW par celui de la base voulu. LOW est la base à utiliser si vous utilisez XediX avec une machine virtuelle Linux. Elle a été paramétré pour fonctionner avec les ressources limitées offertes par la virtualisation.

./lance_xedix LOW start

Pour lancer le serveur web correspondant:

./lance_web LOW start

Ici on démarre la base et le serveur, donc nous faisons "start". Pour les arrêter, remplacez "start" par "stop".

Vous pourrez trouver une documentation plus détaillée dans l'arborescence du dossier d'installation de Xedix.

## L'utilisation dans le cas de SVEDI

Nous avons créer une petite base de test contenant seulement quelques éléments de la base utilisateurs. La base de données et le fichier DTD l'accompagnant se trouve dans le dossier SVEDI_Xedix/Base de données. Pour plus d'informations sur l'organisation du dépôt GitHub cliquer [ici](https://github.com/axelajv/ProjetR-D/wiki/Organisation-du-d%C3%A9p%C3%B4t-GitHub)

## Astuce

Afin de créer une base de données, le fichier XML doit obligatoirement être accompagné de sa DTD. Sous Linux il est possible de créer la DTD rapidement avec la commande : 

*mkdtdskel inputfileXML > outputfileDTD









