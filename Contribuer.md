Minotaure est un logiciel open source. Nous vous invitons à contribuer à ses futures versions à travers notamment du code, de la traduction, des tests et de la documentation. N'hésitez pas à nous avertir de bugs ou à nous proposer des évolutions en ouvrant des [tickets](https://github.com/uurshin/minotaure/issues).

## Installation des sources

Pour construire le projet, clonez le puis lancez les commandes suivantes (la commande npm doit être disponible) : npm ci

Ensuite, vous pouvez créer une build pour, au choix :

* un seul fichier .html auto-suffisant npm run build -- (le fichier index.html pourra être trouvé dans le dossier /dist/single)
* une arborescence de fichiers avec npm run build -- --mode=multiple (le fichier index.html pourra être trouvé dans le dossier /dist/multiple)

## Icônes de l'application

Les icônes utilisés dans ce projet sont injectés dans une webfont produite grâce à : [IcoMoon](https://icomoon.io/#faq) Si un de vos développements nécessite un nouvel icône, importez le fichier icomoon_minotaure.json, effectuez vos modifications puis exportez le projet et la police avant de soumettre vos modifications sur le dépôt. Assurez-vous de ne proposer que des icônes libres de droit.