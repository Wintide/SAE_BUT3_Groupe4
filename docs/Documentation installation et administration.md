# Documentation installation et administration


## 1. Plan du cluster

Ce document décrit l’installation, la configuration, le démarrage, la maintenance, la sauvegarde et le dépannage du cluster. Le cluster compte 5 Raspberry Pi 5 aux caractéristiques identiques (8 Go de RAM, microSD de 16 Go) : 1 frontal et 4 workers, soit 16 cœurs de calcul. Un Raspberry Pi 4 héberge en plus l’interface web de pilotage (sections 8 et 9). Chaque compte utilisateur porte le nom de sa machine, d’où le format SSH frontal@frontal, worker1@worker1, etc.

| Machine | Compte | IP | Rôle |
| --- | --- | --- | --- |
| `frontal` | `frontal` | 192.168.25.30 | Serveur NFS, lance `mpirun` |
| `worker1` | `worker1` | 192.168.25.31 | Calcul |
| `worker2` | `worker2` | 192.168.25.32 | Calcul |
| `worker3` | `worker3` | 192.168.25.33 | Calcul |
| `worker4` | `worker4` | 192.168.25.34 | Calcul |
| Raspberry Pi 4 | `www-data` (service Apache) | 192.168.25.24 | Interface web PHP, passerelle SSH vers le frontal |

Dossier partagé : `saeshare` dans le dossier personnel du frontal (`/home/frontal/saeshare`), monté dans le dossier personnel de chaque worker. Il contient le fichier `hostfile` et le dossier `script/` (`prime.py`…).

Règle d’or : **tous les nœuds ont la même version de Debian, d’OpenMPI et de Python**, le même `/etc/hosts` et le dossier partagé monté au **même emplacement dans le dossier personnel** de chaque nœud (`~/saeshare`).

## 2. Installation des systèmes

Sur **chaque** Pi :

1. Flasher la microSD avec Raspberry Pi Imager : Debian 13 (Trixie) 64 bits.
2. Dans les options de l’Imager : nom d’hôte (`frontal`, `worker2`…), compte utilisateur du même nom, mot de passe, activation de SSH.
3. Démarrer le Pi, le brancher en Ethernet, puis mettre à jour :

```bash
sudo apt update && sudo apt full-upgrade
sudo reboot
```

4. Vérifier le système :

```bash
cat /etc/os-release      # Debian 13 sur tous les nœuds
cat /proc/device-tree/model
```

## 3. Configuration réseau

### 3.1 IP fixes

Sur chaque Pi, lancer `sudo nmtui` : *Modifier une connexion*, choisir la connexion Ethernet, passer IPv4 en **Manuel**, renseigner l’adresse (`192.168.25.30/24`…), la passerelle et les DNS, puis valider.

### 3.2 Désactiver le Wi-Fi

Avec deux interfaces actives, OpenMPI peut choisir la mauvaise et rester bloqué. Sur chaque Pi, **depuis une session ouverte en Ethernet** :

```bash
sudo nmcli radio wifi off
nmcli radio wifi        # doit afficher : disabled / down
ip -br a                # seule l’interface Ethernet a une IP
```


### 3.3 Fichier `/etc/hosts` et cloud-init

Sur certains Pi, cloud-init réécrit `/etc/hosts` à chaque démarrage à partir d’un modèle : les modifications faites directement dans le fichier sont alors perdues. Tous les workers ne sont pas concernés. Pour le savoir, afficher l’en-tête du fichier :

```bash
head -3 /etc/hosts
```

- **Si le message indique que `manage_etc_hosts` est à `True`** (cloud-init gère le fichier) : modifier le **modèle** utilisé pour la réécriture, et non `/etc/hosts`.

```bash
sudo nano /etc/cloud/templates/hosts.debian.tmpl
```

- **Sinon** : éditer directement `/etc/hosts`.

```bash
sudo nano /etc/hosts
```

Dans les deux cas, le contenu à obtenir est identique sur tous les nœuds. Supprimer (ou commenter) la ligne qui commence par `127.0.1.1` pour éviter qu’un nœud annonce une adresse de bouclage, puis ajouter à la fin du fichier ou du modèle les 5 machines :

```
127.0.0.1       localhost
::1             localhost ip6-localhost ip6-loopback
ff02::1         ip6-allnodes
ff02::2         ip6-allrouters

192.168.25.30   frontal
192.168.25.31   worker1
192.168.25.32   worker2
192.168.25.33   worker3
192.168.25.34   worker4
```

Redémarrer, puis vérifier que le contenu est conservé : `cat /etc/hosts` et `getent hosts $(hostname)` (doit renvoyer l’IP réelle, pas `127.0.1.1`).

## 4. Installation de MPI

Sur **tous** les nœuds, frontal compris :

```bash
sudo apt install openmpi-bin libopenmpi-dev python3-mpi4py
```

Vérifier que les versions sont **identiques** partout :

```bash
mpirun --version
python3 -c "from mpi4py import MPI; print(MPI.Get_library_version())"
```

Versions installées sur le cluster : OpenMPI 5.0.7, Python 3.13.5 et mpi4py 4.0.3. Les 5 machines doivent afficher exactement les mêmes.

Test local sur un worker : `mpirun -n 4 python3 -c "from mpi4py import MPI; print(MPI.COMM_WORLD.Get_rank())"`.

## 5. Configuration SSH

Chaque nœud doit pouvoir se connecter à **chacun des autres** sans mot de passe, y compris de worker à worker. Chaque machine possède sa **propre paire de clés** et sa clé publique est copiée sur toutes les autres : aucune clé privée ne circule entre les nœuds.

Sur **chaque** machine (frontal et les 4 workers), créer la paire de clés avec le nom de la machine en commentaire. Laisser la phrase de passe vide (Entrée), sinon `mpirun` s’arrête pour la demander :

```bash
ssh-keygen -t ed25519 -C "worker1"     # adapter au nom de la machine
```

Puis copier la clé publique vers chacune des 4 autres machines (le mot de passe du compte distant n’est demandé qu’à cette étape). Exemple depuis `worker1` :

```bash
ssh-copy-id frontal@frontal
ssh-copy-id worker2@worker2
ssh-copy-id worker3@worker3
ssh-copy-id worker4@worker4
```

À la première connexion vers une machine, répondre `yes` pour accepter son empreinte : cela évite une question bloquante au premier lancement de `mpirun`. Répéter depuis le frontal et depuis chaque worker, soit 5 × 4 = 20 copies de clés au total.

À la fin, `~/.ssh/authorized_keys` de chaque machine contient les clés des 4 autres, chacune avec en commentaire le nom de la machine d’origine :

```bash
cat ~/.ssh/authorized_keys
```

**Test à lancer sur chaque nœud** (chaque commande doit afficher un nom, sans question ni mot de passe ; ignorer la ligne de la machine elle-même, dont la clé n’est pas autorisée sur elle-même) :

```bash
ssh frontal@frontal hostname
ssh worker1@worker1 hostname
ssh worker2@worker2 hostname
ssh worker3@worker3 hostname
ssh worker4@worker4 hostname
```

## 6. Dossier partagé NFS

**Sur le frontal** (serveur) :

```bash
sudo apt install -y nfs-kernel-server
mkdir -p ~/saeshare/script
echo "/home/frontal/saeshare 192.168.25.0/24(rw,sync,no_subtree_check)" | sudo tee -a /etc/exports
sudo exportfs -ra
```

**Sur chaque worker**, monter le partage dans le dossier personnel du worker (`~/saeshare`). Les calculs sont lancés depuis le dossier personnel du frontal avec des chemins **relatifs** (`saeshare/...`) : chaque nœud retrouve ainsi les fichiers dans son propre dossier personnel :

```bash
sudo apt install -y nfs-common #Si non installer
sudo mkdir -p ~/saeshare
sudo mount frontal:/home/frontal/saeshare ~/saeshare
ls ~/saeshare
```

Montage permanent, dans `/etc/fstab` de chaque worker :

```
frontal:/home/frontal/saeshare  /home/worker1/saeshare  nfs  defaults,_netdev,nofail,x-systemd.automount  0  0
```

## 7. Hostfile et premiers tests

Contenu de `~/saeshare/hostfile` (sur le frontal). Le format `utilisateur@hôte` est **indispensable** car les comptes diffèrent d’une machine à l’autre :

```
worker1@worker1 slots=4
worker2@worker2 slots=4
worker3@worker3 slots=4
worker4@worker4 slots=4
```

Tests, du plus simple au plus complet, depuis le dossier personnel du frontal (chemins relatifs) :

```bash
# 1. MPI lance une commande de base sur tous les workers (16 processus)
cd ~
mpirun --hostfile saeshare/hostfile -n 16 hostname

# 2. Le script de calcul
mpirun --hostfile saeshare/hostfile -n 16 python3 saeshare/script/prime.py 100000
```

Utiliser `prime.py` sur le cluster.

## 8. Raspberry Pi 4 : serveur web

### 8.1 Spécifications

| Élément | Valeur |
| --- | --- |
| Modèle | Raspberry Pi 4 Model B, révision 1.1 |
| Processeur | ARM Cortex-A72, 4 cœurs, jusqu’à 1,5 GHz |
| RAM | 4 Go |
| Stockage | Carte microSD de 16 Go |
| Système | Debian 13 (Trixie), architecture ARM64 |
| Adresse IP | `192.168.1.87` |
| Rôle | Interface web (Apache, PHP). Ne participe pas au calcul, absent du hostfile |

Commandes système utiles :

| Commande | Fonction |
| --- | --- |
| `cat /etc/os-release` | Voir la version du système |
| `lscpu` | Afficher les informations CPU |
| `free -h` | Consulter la RAM et le swap |
| `lsblk` | Afficher les disques et partitions |

### 8.2 Système et réseau

1. Installer le système comme en section 2 (Debian 13 64 bits, SSH activé, mise à jour complète).
2. Fixer l’adresse IP avec `sudo nmtui` : *Modifier une connexion*, IPv4 en **Manuel**, adresse `192.168.1.87`, passerelle et DNS, puis **Valider**.
3. Le Pi 4 ne fait pas de MPI : la désactivation du Wi-Fi (section 3.2) n’est pas nécessaire.
4. Le Pi 4 doit pouvoir joindre le frontal (`192.168.25.30`) : même réseau, routage entre les deux sous-réseaux ou seconde interface réseau. Vérifier :

```bash
ping -c 2 192.168.25.30
```

### 8.3 Paquets

```bash
sudo apt update
sudo apt install apache2 php libapache2-mod-php
php -v
systemctl status apache2
```

### 8.4 Tests locaux MPI (facultatif)

Le Pi 4 peut servir à tester les scripts seul, hors cluster. Installer MPI comme en section 4, puis :

```bash
mpirun -np 4 python3 prime.py 20000
mpirun -n 1 python3 prime.py 50000
mpirun -n 2 python3 prime.py 50000
mpirun -n 4 python3 prime.py 50000
```

## 9. Interface web (PHP)

### 9.1 Fichiers

| Fichier | Rôle |
| --- | --- |
| `config.php` | Configuration unique et fonctions communes |
| `index.php` | Test ping, port TCP et connexion SSH vers le frontal |
| `scripts.php` | Liste des scripts, lancement avec `mpirun`, suivi en direct, arrêt, historique |
| `upload.php` | Envoi d’un script vers le frontal |

### 9.2 Déploiement sur le Pi 4

```bash
sudo cp config.php index.php scripts.php upload.php /var/www/html/
```

### 9.3 Clé SSH de `www-data` (connexion au frontal sans mot de passe)

Apache exécute PHP avec l’utilisateur `www-data`, dont le dossier personnel est `/var/www`. C’est **sa** clé qui doit être autorisée sur le frontal, pas celle de votre compte sur le Pi 4. Toutes les commandes suivantes se lancent **sur le Pi 4**.

**1. Créer le dossier et la paire de clés** (phrase de passe vide, sinon PHP ne peut pas l’utiliser) :

```bash
sudo mkdir -p /var/www/.ssh
sudo chown www-data:www-data /var/www/.ssh
sudo chmod 700 /var/www/.ssh
sudo ssh-keygen -t ed25519 -f /var/www/.ssh/id_ed25519
```

**2. Copier la clé publique sur le frontal avec `ssh-copy-id`.** Le mot de passe du compte du frontal est demandé cette fois-ci seulement. Répondre `yes` à la question sur l’empreinte :

```bash
sudo ssh-copy-id -i /var/www/.ssh/id_ed25519.pub frontal@192.168.25.30
```

### 9.4 Configuration de `config.php`

Les valeurs à adapter se trouvent en tête du fichier :

```php
$targets = [
    'frontal' => ['label' => 'frontal', 'host' => '192.168.25.30', 'user' => 'frontal', 'port' => 22],
];
$cluster = [
    'target'      => 'frontal',
    'scripts_dir' => 'saeshare/script',
    'hostfile'    => 'saeshare/hostfile',
];
$maxProcs   = 16;     // -n maximum : 4 workers x 4 cœurs
$maxSeconds = 600;    // durée maximale d’un calcul
```

- `host` et `user` : adresse du frontal **telle que le Pi 4 la joint** et compte utilisateur du frontal.
- `$maxProcs` : doit correspondre aux `slots` du hostfile (16 ici).
- Les chemins `scripts_dir` et `hostfile` sont **relatifs** au dossier personnel du frontal.

### 9.5 Préparation du frontal

```bash
mkdir -p ~/saeshare/script
cp prime.py ~/saeshare/script/
```

### 9.6 Tests depuis un navigateur

1. `http://192.168.1.87/index.php` : choisir le frontal puis **Tester**. Les trois étapes (ping, port TCP 22, connexion SSH) doivent être au vert. Le ping peut échouer s’il est filtré, ce qui n’empêche pas le reste.
2. `http://192.168.1.87/scripts.php` : la liste doit afficher `prime.py`. Lancer avec `-n 16` et le paramètre `100000` : le journal s’affiche en direct.
3. `http://192.168.1.87/upload.php` : envoyer un petit script `.py`, puis le retrouver dans `scripts.php`.

### 9.7 Utilisation

- **Lancer** : choisir `-n` (1 à 16) et des paramètres facultatifs (guillemets acceptés pour une valeur avec espaces), puis **Lancer**. La commande envoyée au frontal est affichée dans la page.
- **Arrêter** : bouton **Arrêter** pendant l’exécution.
- **Historique** : les 8 derniers calculs sont listés, avec leur statut (en cours, terminé OK, terminé avec un code, interrompu).
- **Envoyer un script** : `.py` ou `.sh`, 1 Mo maximum ; cocher « Écraser » pour remplacer un fichier existant.


