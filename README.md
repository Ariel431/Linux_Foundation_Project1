# Découverte de mon système Linux

## 1. Distribution Linux
Commande utilisée :
`lsb-release -a`

>Cette commande affiche certaines informations à propos des distributions linux . Avec l'option **-a**  on affiche toutes les informations relatives à la distributions linux utilisée qui est 
ici **EndeavourOS** .

## Version du noyau
Commande utilisée :
`uname -a`

>Cette commande renvoie le nom et des informations à propos du noyau comme sa version .
Rôle du kernel :
Le noyau ou kernel permet de gerer les processus , le materielle et la mémoire et la communication avec le système.

## Nom de la machine
Commande utilisée :
`hostnamectl`

## Environnement graphique
Commande utilisée:
`echo $XDG_CURRENT_DESKTOP`
>Le DE utilisé ici est GNOME (inspiré de MAC OS ) il existe d'autres DE comme **KDE** , **XFCE** , **Pantheon** ...

## Gestionnaire de pacquets 
Ma distribution utilise **pacman** comme gestionnaire de pacquet .

Pour installer un pacquet comme wget par exemple : 
`sudo pacman -S wget`   

## Ce que j'ai compris sur linux jusqu'ici
>Le noyau linux (kernel) a été ecrit par Linus Torvalds en 1991 . Son but etait de créer un SE libre que tout le monde peut utiliser .Pour ecrire ce noyau , il s'est inspiré de l'hierachie du système d'exploitation UNIX (payant) . Apres avoir fini d'ecrire le noyau il fallait d'autres outils comme 
les compilateurs , commandes , shells , interfaces graphiques etc ... c'est là que le projet GNU de Richard Stallman en fournissant ces differents elements a permis  de creer un systeme d'exploitation complet , libre et open-source.



 

