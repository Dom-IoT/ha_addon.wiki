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

# Configuration SSH
SSH (Secure Shell) est un outils qui permet de se connecter à distance à un autre ordinateur (ou un serveur). Il permet d'exécuter des commandes mais aussi de transférer des fichiers via la commande `scp`.

## Configurer SSH
Pour pouvoir se connecter en ssh à notre serveur, il va falloir configurer `ssh`. La configuration du serveur ssh se trouve dans `/etc/ssh/sshd_config`. Editer le fichier de configuration (avec nano par exemple), en exécutant la commande suivante : 
```sh
nano /etc/ssh/sshd_config
```
Trouver la ligne
```conf
#PermitRootLogin prohibit-password
```

Changer la en
```conf
PermitRootLogin yes
```

Faites de même pour
```conf
#PasswordAuthentication yes
```
Et changer en
```conf
PasswordAuthentication yes
```

Enfin, il faut redémarrer le service ssh avec :
```sh
systemctl restart sshd
```

## Se connecter au ssh
Pour se connecter en ssh au serveur il faut utiliser dans votre terminal la commande en remplaçant
`user` par l'utilisateur auquel vous voulez vous connecter (dans notre cas `root`) et `ip_adress` par
l'adresse IP du serveur. Répondez yes à la question lors de la première connexion, puis renseigner le
mot de passe de l'utilisateur.

```sh
ssh user@ip_adress
```

Dans notre cas, la machine virtuelle se trouvant sur notre ordinateur, son adresse est `localhost` (ou `127.0.0.1`). Il va falloir exposer le port de SSH (le 22) pour pouvoir s'y connecter depuis notre ordinateur. Pour cela, aller dans les paramètres réseau de la machine et cliquer sur Port Forwarding. Ajouter une nouvelle entrée dans le tableau :

| **Name** | **Protocol** | **Host IP** | **Host Port** | **Guest IP** | **Guest Port** |
|:--------:|:------------:|:-----------:|:-------------:|:------------:|:--------------:|
|    ssh   |      TCP     |             |      2222     |              |       22       |

> [!NOTE]  
> On ne peut pas utiliser le port 22 pour notre machine car il faudrait donner les droits d'administrateur à Virtualbox pour utiliser tous les > ports inférieurs à 1024, ce qui est une très mauvaise idée. À la place, on utilisera le port 2222.

Maintenant le port 2222 de votre ordinateur redirige vers le port 22 de la machine virtuelle et vous
pouvez vous connecté en SSH avec la commande suivante :

```sh
ssh root@localhost -p 2222
```

Si tous fonctionne correctement (on croise les doigts), vous devriez être connecté en SSH ! Pour le reste du tutoriel, je vous conseille d'utiliser SSH plutôt l'interface de la machine virtuelle. Cela vous permettra notamment de faire des copier-coller des commandes.

# Installer Home Assistant Supervised
## Installation des dépendances
```sh
apt install \
  apparmor \
  bluez \
  cifs-utils \
  curl \
  dbus \
  jq \
  libglib2.0-bin \
  lsb-release \
  network-manager \
  nfs-common \
  systemd-journal-remote \
  systemd-resolved \
  udisks2 \
  wget -y
```

L'installation de network-manager va casser la configuration réseau. Pour la réparer, il faut éditer le fichier `/etc/network/interfaces` et de commenter (ajouter un # au début des lignes) toutes les lignes contenant `enp0s3`. Vous pouvez éditer le fichier avec la commande :
```sh
nano /etc/network/interfaces
```

Une fois les changements faits redémarrer la machine virtuelle (`reboot`). Vous pouvez testez si internet fonctionne avec la commande :
```sh
ping google.com
```
Si la dernière commande affiche une ligne similaire à celle décrite ci-dessous (elle va se répéter indéfiniment) alors internet fonctionne. Vous pouvez arrêter la commande avec `Ctrl+C`.
```sh
64 bytes from lhr25s13-in-f78.1e100.net (216.58.204.78): icmp_seq=1 ttl=255 time=21.0 ms
```

Si la machine virtuelle est configurée en **Bridged Adapter**, l'adresse IP de la machine peut changer. Pensez à vérifier si vous n'arriver plus à vous connecter en SSH.

## Installer Docker
Télécharger et installer docker :
```sh
curl -fsSL get.docker.com | sh
```

Vous pouvez vérifier si docker est bien installer avec :
```sh
docker --version
```

## Installer OS-Agent
Télécharger OS-Agent :
```sh
wget https://github.com/home-assistant/os-agent/releases/download/1.6.0/os-agent_1.6.0_linux_x86_64.deb
```
Installer OS-Agent :
```sh
dpkg -i os-agent_1.6.0_linux_x86_64.deb
```
Installer le paquet de Home Assistant Supervised
```sh
wget -O homeassistant-supervised.deb https://github.com/home-assistant/supervised-installer/releases/latest/download/homeassistant-supervised.deb
apt install ./homeassistant-supervised.deb
```

Pour terminer l'installation, il faut redémarrer la machine virtuelle :
```sh
reboot
```
> L'installation de Home Assistant peut prendre un peu de temps, soyer patient.

Pendant ce temps, on va ajouter le port de Home Assistant :
| **Name** | **Protocol** | **Host IP** | **Host Port** | **Guest IP** | **Guest Port** |
|:--------:|:------------:|:-----------:|:-------------:|:------------:|:--------------:|
|    ha    |      TCP     |             |      8123     |              |      8123      |

# Félicitation :tada: 
L'installation est normalement terminée. Home Assistant est disponible sur l'url [http://localhost:8123](http://localhost:8123) en NAT.

# Sources
* [Site de VirtualBox](https://www.virtualbox.org/)
* [Tutoriel d'intallation d'Home Assistant](https://www.home-assistant.io/installation/linux)
* [Site de Debian](https://www.debian.org/index.fr.html)
* [Documentation SSH de Debian](https://wiki.debian.org/fr/SSH#Introduction)
* [Install Home Assistant Supervised](https://github.com/home-assistant/supervised-installer)
* [Install OS-Agent](https://github.com/home-assistant/os-agent/tree/main#using-home-assistant-supervised-on-debian)
* [Debian 12 UEFI Installer Problem solved](https://forums.virtualbox.org/viewtopic.php?t=110897)
