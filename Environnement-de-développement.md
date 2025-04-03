Ce tutoriel explique comment mettre en place votre environnement de développement pour pouvoir concevoir votre application avec du "hot reload".

# Prérequis
* Avoir réalisé le [Tutoriel 1](Installer-Home-Assistant-avec-Debian)
* Avoir SSH de configuré
* Avoir Git de configuré avec son terminal

# Installer ansible
Ansible va nous permettre de faire un script pour automatiser la mise à jour de notre code afin de nous permettre de voir nos modifications en temps réel, ce que l'on appelle le "hot reload".

## Télécharger Ansible
Si vous utilisez une distributation basée sur Debian (eg Debian, Ubuntu, Mint, etc.), tapez :
```sh
sudo apt install ansible
```

Sinon, allez voir le guide d'installation Ansible ou la façon de l'installer en fonction de votre distribution linux.

## Configuration de Ansible
Après l'installation d'Ansible, on veut copier la clé publique SSH sur le client :
```sh
ssh-copy-id -p 2222 root@localhost
```
si vous êtes en NAT sur votre machine virtuelle, sinon, si vous êtes en bridge adapter :

```sh
ssh-copy-id root@adresseIP
```