Ce tutoriel explique comment installer Home Assistant Supervised sur Debian.

# Installer Debian
## Télécharger Debian
* Télécharger l'ISO de Debian depuis le [site officiel](https://www.debian.org/)

## Créer la machine virtuelle
* Créer une nouvelle machine virtuelle avec l'ISO que vous venez de télécharger.
* Les champs **Type**, **Subtype** et **Version** se rempliront automatiquement.
* Cocher la case Skip Unattended Installation
* Dans Hardware, choisissez la quantité de mémoire et de CPU que vous voulez donner à votre machine et cocher **Enable EFI**.
* Cliquer sur Finish

## Configurer la machine virtuelle
* Aller dans la configuration de la machine virtuelle (bouton Configuration / Settings)
* Aller dans l'onglet Expert puis Réseau / Network
* Changer le **mode d'accès réseau** / **Attached to** en **NAT**

## Installer Debian
* Démarrer la machine virtuelle
* Choisisser **Install** dans le menu

> [!WARNING]  
> Si **l'installateur ne se lance pas et que vous avez un écran gris**. Éteignez la machine virtuelle. 
> Allez dans les paramètres de la machine virtuelle puis dans ****System -> Acceleration**** et modifier **Paravirtualization Interface** en **None**.

* Choix de la langue : **Français**
* Choix de la situation géographique : **France**
* Configuration du clavier : **Français**
* Nom de machine : `homeassistant`
* Domaine : `local`
* Mot de passe root : `password` (la sécurité n'est pas importante et si on met tous le même mot de passe, cela simplifiera peut être l'automatisation plus tard)
* Identifiant pour le compte utilisateur : `homeassistant`
* Nom complet du nouvel utilisateur : `homeassistant`
* Mot de passe pour le nouvel utilisateur : `password`

## Partitionnement des disques
* Sélectionner **utiliser un disque entier**
* Sélectionner **le seul disque disponible**
* Sélectionner **Tout dans une seule partition**
* Sélectionner **Terminer le partitionnement et appliquer les changements**
* Sélectionner **Oui**

## Configurer l'outil de gestion des paquets
* Analyser d'autres supports d'installation : **Non**
* Pays du miroir de l'archive Debian : **France**
* Miroir de l'archive Debian : **deb.debian.org**
* Mandataire HTTP : laisser vide

## Sélection des logiciels
> [!NOTE]  
> Pour décocher des éléments lors de l'installation, vous pouvez utiliser la barre espace.

* Décocher **environnement de bureau Debian**
* Décocher **GNOME**
* Cocher **serveur ssh**

## Installation terminée
Debian est enfin installé ! Sélectionner Continuer pour redémarrer la machine virtuelle. Vous pourrez
ensuite vous connecter en tant que `root` pour la suite de ce tutoriel.