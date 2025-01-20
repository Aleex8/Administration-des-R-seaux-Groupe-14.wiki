## Étudiants ayant participé à ce laboratoire : 
- Guillaume Delferiere 
- Alexandre Brugger
- Lucien Vervaeren 

## Prérequis 
Pour réaliser le laboratoire 5, il faut que nos 2 hyperviseurs "hyp-stu-141" et "hyp-stu-141" soient actifs et joignables. 

## Création et configuration d'une nouvelle machine 
### Création de la machine virtuelle 
La procédure pour la création de machine virtuelle a été abordée dans le point 8 du [Laboratoire 1](https://github.com/Aleex8/Administration-des-R-seaux-Groupe-14/wiki/Laboratoire-1). 

La procédure pour la configuration d'une machine virtuelle a été abordée au point 9 du [Laboratoire 1](https://github.com/Aleex8/Administration-des-R-seaux-Groupe-14/wiki/Laboratoire-1).

Nous avons installé une interface graphique (Xfce) afin de rendre l'utilisation plus facile. Voici la commande à effectuer pour installer cette interface graphique : 

    sudo apt install -y xfce4 xfce4-goodies xorg dbus-x11 lightdm

Voici le détail de cette commande : 
- xfce4 : Interface que l'on veut installer
- xfce4-goodies : Les outils nécessaire pour Xfce
- xorg : Serveur graphique nécessaire pour exécuter l'interface graphique 
- bus-x11 : Nécessaire pour certaines applications graphiques 
- lightdm : Gestionnaire de session graphique 

Une fois l'installation terminée, nous pouvons redémarrer la VM avec la commande suivante : 

    sudo reboot 

Nous avons aussi installé Firefox sur notre VM. Voici la commande à exécuter : 

    sudo apt install -y firefox-esr

Nous allons ensuite dans l'onglet "Paramètres" et dans l'onglet "Application par défaut" afin de définir le navigateur FireFox comme navigateur par défaut.

## Configuration d'un serveur de monitoring LibreNMS 
### Mise à jour des packages
Pour mettre à jour nos packages, nous utilisons la commande : 

    apt update 

Voici une erreur que nous pourrions rencontrer : 

![Erreur APT](https://github.com/user-attachments/assets/2060ba5d-8c11-49cc-ad50-10861325694d)

Si cette erreur se produit, nous devons modifier le fichier source d'APT pour y ajouter les dépôts nécessaires. Nous devons donc aller dans le fichier "/etc/apt/sources.list" avec la commande : 

    nano /etc/apt/sources.list

Nous remplaçons le contenu du fichier par : 

    deb http://deb.debian.org/debian bookworm main contrib non-free
    deb http://security.debian.org/debian-security bookworm-security main contrib non-free
    deb http://deb.debian.org/debian bookworm-updates main contrib non-free

![nano :etc:apt:sources list](https://github.com/user-attachments/assets/327976ce-1e03-43fe-864a-8e21be59a52b)

Nous pouvons maintenant mettre à jour nos packages avec la commande mentionnée ci-dessus
### Installation des packages requis
Nous allons maintenant installer les différents packages dont nous aurons besoin pour créer et configurer un serveur de monitoring LibreNMS avec la commande suivante : 

    apt install apt-transport-https lsb-release ca-certificates wget acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny 
    nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-dotenv python3-pymysql python3- 
    redis python3-setuptools python3-systemd python3-pip rrdtool snmp snmpd unzip whois

### Création d'un utilisateur pour Libre NMS 
Voici la commande a effectué pour créer un nouvel utilisateur dédié à LibreNMS : 

    useradd librenms -d /opt/librenms -M -r -s "$(which bash)"

### Téléchargement de LibreNMS 
Voici la commande qui nous permettra de clôner le dépôt Github dans le répertoire "/opt" : 

    cd /opt
    git clone https://github.com/librenms/librenms.git

![git clone librenms](https://github.com/user-attachments/assets/4da26962-bd8a-4848-91e1-c889dfac7f7b)

### Configuration des permissions 
Voici les commandes à utiliser pour faire en sorte que LibreNMS puisse accéder et gérer les fichiers correctement : 

    chown -R librenms:librenms /opt/librenms
    chmod 771 /opt/librenms
    setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
    setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/

### Installation des dépendances PHP 
Voici les commandes à exécuter sous l'utilisateur "librenms" afin d'installer les dépendances PHP requise pour LibreNMS : 

    su - librenms
    ./scripts/composer_wrapper.php install --no-dev

### Configuration du fuseau horaire 
Nous allons reconfigurer le fuseau horaire du système ainsi que dans les fichiers PHP afin de garantir que toutes les opérations liés à la date et à l'heure utilisent le même fuseau horaire. 
Voici la commande à exécuter pour configurer le fuseau horaire : 

    timedatectl set-timezone Europe/Brussels

Voici les commandes à exécuter pour configurer le fuseau horaire dans les fichiers PHP ("/etc/php/8.2/fpm/php.ini" et "/etc/php/8.2/cli/php.ini") : 

    nano /etc/php/8.2/fpm/php.ini
    nano /etc/php/8.2/cli/php.ini

Nous pouvons remplacer dans chaque fichier, le fuseau horaire en remplaçant la ligne 'date.timezone' dans la section [Date] par ceci : 

    date.timezone = "Europe/Brussels"

![fuseau horaire](https://github.com/user-attachments/assets/7c854764-2148-4a60-9bc4-5ddddb349377)

Attention, il ne faut pas oublier d'enlever le ; devant pour décommenter la ligne

## Configuration de MariaDB
Nous allons utiliser MariaDB pour avoir une base de données qui fonctionne correctement avec LibreNMS. 
Voici la commande à exécuter dans le fichier de configuration de MariaDB : 

    nano /etc/mysql/mariadb.conf.d/50-server.cnf

Voici les lignes à ajouter dans la section [mysqld] pour régler certaines options de MariaDB : 

    innodb_file_per_table=1
    lower_case_table_names=0

![config mariadb](https://github.com/user-attachments/assets/2ce19e88-65ee-4c7a-a910-7c50bbee6bc9)

Voici les commandes à exécuter pour redémarrer afin d'appliquer les changements : 

    systemctl enable mariadb
    systemctl restart mariadb

Nous pouvons maintenant nous connecter MariaDB afin de créer une base de données pour LibreNMS. Voici la commande à exécuter pour nous connecter avec l'utilisateur root : 

    mysql -u root

Voici les lignes SQL à exécuter afin de créer la base de données et l'utilisateur associé : 

    CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
    CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
    GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
    FLUSH PRIVILEGES;

### Configuration de PHP-FPM
Nous allons maintenant passer à la configuration de PHP-FPM pour l'utilisateur et le groupe LibreNMS. 
Voici les commandes pour faire une copie du fichier de base, le mettre dans un nouveau fichier "librenms.conf" et ouvrir ce fichier : 

    cp /etc/php/8.2/fpm/pool.d/www.conf /etc/php/8.2/fpm/pool.d/librenms.conf
    nano /etc/php/8.2/fpm/pool.d/librenms.conf

Nous allons maintenant modifié ce fichier en apportant les modifications suivantes : 
- remplacer la section [www] par [librenms]
- Configurer les paramètres suivants : 

    user = librenms 
    group = librenms 
    listen = /run/php-fpm-librenms.sock

![php-fpm](https://github.com/user-attachments/assets/8a0018ad-fc12-440f-bf17-743cd88ad1f4)

### Configuration de nginx 
Nous allons configurer le serveur web nginx pour pouvoir utiliser facilement l'interface graphique de LibreNMS. 
Voici la commande à exécuter pour créer un virtual host pour LibreNMS dans un nouveau fichier : 

    nano /etc/nginx/sites-enabled/librenms.vhost

Nous ajoutons au fichier, la configuration suivante : 

    server {
     listen      80;
     server_name librenms.example.com;
     root        /opt/librenms/html;
     index       index.php;

     charset utf-8;
     gzip on;
     gzip_types text/css application/javascript text/javascript application/x-javascript image/svg+xml text/plain text/xsd text/xsl text/xml image/x- 
     icon;
     location / {
     try_files $uri $uri/ /index.php?$query_string;
     }
     location ~ [^/]\.php(/|$) {
     fastcgi_pass unix:/run/php-fpm-librenms.sock;
     fastcgi_split_path_info ^(.+\.php)(/.+)$;
     include fastcgi.conf;
     }
     location ~ /\.(?!well-known).* {
     deny all;
     }
    }

![librenms vhost](https://github.com/user-attachments/assets/528d47a4-d796-4d3f-a439-6dc48f8e6296)

Nous allons maintenant conserver uniquement la configuration faite pour LibreNMS en supprimant la configuration par défaut de nginx : 

     rm /etc/nginx/sites-enabled/default

Voici les commandes pour redémarrer nginx afin d'appliquer les changements : 

    systemctl reload nginx
    systemctl restart php8.2-fpm

### Activation de la tabulation pour les commandes Inms
Voici les commandes à exécuter afin d'activer la tabulation qui va nous permettre de compléter les commandes Inms pour faciliter l'utilisation : 

    ln -s /opt/librenms/lnms /usr/bin/lnms
    cp /opt/librenms/misc/lnms-completion.bash /etc/bash_completion.d/

### Configuration de snmpd
Le protocole SNMP est le protocole qui va permettre au serveur LibreNMS de récupérer les données auprès des nodes, ce qui nous permettra de faire du monitoring. 
Voici les commandes à effectuer afin de créer un nouveau fichier de configuration "snmpd.conf" à partir du fichier d'exemple déjà existant et d'ouvrir ce nouveau fichier : 

    cp /opt/librenms/snmpd.conf.example /etc/snmp/snmpd.conf
    nano /etc/snmp/snmpd.conf

Dans ce fichier, nous allons modifier le "RANDOMSTRINGGOESHERE" et allons l'appeler "monitoring"

![snmpd con](https://github.com/user-attachments/assets/b93eb6b0-2493-444e-a673-9b08866ea576)

Voici les commandes pour ajouter le script nécessaire pour détecter la distribution du système d'exploitation : 

    curl -o /usr/bin/distro https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/distro
    chmod +x /usr/bin/distro

Voici les commandes à faire pour redémarrer snmpd afin d'appliquer les changements réalisés : 

    systemctl enable snmpd
    systemctl restart snmpd

### Configuration d'un Cron job
Cron job va nous permettre d'exécuter automatiquement les scripts de maintenance de LibreNMS, comme les vérifications régulières et la suppression de données obselètes. 
Voici la commande pour copier le fichier de configuration pour le cron dans le fichier dédié au librenms : 

    cp /opt/librenms/dist/librenms.cron /etc/cron.d/librenms

### Activation du Scheduler
Le Scheduler est utilisé pour exécuter automatiquement les tâches régulières de LibreNMS, comme les mises à jour ou les vérifications de données. 
Voici la commande à exécuter pour copier le fichier du service et du timer pour le Scheduler dans le système de la machine virtuelle : 

    cp /opt/librenms/dist/librenms-scheduler.service /opt/librenms/dist/librenms-scheduler.timer /etc/systemd/system/

Nous allons ensuite redémarrer le Scheduler afin d'appliquer les changements effectués 

   systemctl enable librenms-scheduler.timer
   systemctl start librenms-scheduler.timer

### Configuration du Logrotate
Le fichier de configuration Logrotate configure une rotation automatique des journaux, limitant leur taille en supprimant les fichiers obsolètes. Ce fichier va être utile car LibreNMS génère des journaux dans le fichier "/opt/librenms/logs" qui peut devenir volumineux avec le temps. 
Nous allons copier le fichier de configuration pour logrotate : 

    cp /opt/librenms/misc/librenms.logrotate /etc/logrotate.d/librenms

## Installation de LibreNMS via son interface graphique 
### Accéder à l'interface d'installation
Nous allons accéder à l'interface web de LibreNMS depuis un navigateur sur notre machine virtuelle via l'URL suivante : http://lnms-monitoring.stu14.lab/install

### Vérification des prérequis
Nous vérifions que nous avons bien les prérequis et cliquons sur l'icône de base de données pour continuer 

### Connexion à la base de données
Pour connecter LibreNMS à la base de données, nous entrons les informations de connexion suivantes : 
- Host : localhost
- Port : 3306
- User : librenms
- Password : notre mot de passe 
- Database Name : librenms 

![infos db](https://github.com/user-attachments/assets/f54800d6-48e0-4016-a504-672de4844cbf)

Nous pouvons ensuite lancer la construction de la base de données. 

![build db reussi](https://github.com/user-attachments/assets/693b7fb3-179b-4629-b227-3079bbbfeab3)

### Création de l'utilisateur administrateur 
Nous allons créer et configurer l'utilisateur administrateur qui permettra de gérer LibreNMS. Nous entrons donc le nom de l'utilisateur admin, nous lui attribuons un mot de passer et nous indiquons une adresse mail. 

![creation user admin](https://github.com/user-attachments/assets/e4c78796-d9c6-4e54-991e-12ee43d4d94c)

Nous pouvons vérifier que l'utilisateur admin a été correctement créé

![user admin reussi](https://github.com/user-attachments/assets/26c2f9a5-1e53-4af7-bc48-ee73d85f2b31)

### Finalisation de l'installation
Lorsque l'utilisateur admin est créé, nous cliquons sur l'icône de validation, nous gardons les paramètres par défaut et cliquons sur le bouton "Finish Install"

![finir installation librnms](https://github.com/user-attachments/assets/cf1eada2-583f-4611-8268-6ec6a181ea1a)

Pour terminer l'installation, nous cliquons sur le bouton "Validate Install"

![validation installation](https://github.com/user-attachments/assets/3c08cfba-616e-4138-badd-887594cb5db0)

Une fois l'installation terminée, nous arrivons sur un menu et nous allons pouvoir ajouter les nodes à monitorer. 

![validate](https://github.com/user-attachments/assets/bfb4de7f-1f97-4fa6-bae2-85d2f3444845)

## Ajout des nodes à monitorer
### Connexion à LibreNMS
Nous nous connectons à LibreNMS avec l'identifiant et le mot de passer de l'utilisateur administrateur créé ci-dessus. 

### Ajout d'un node à monitorer
Les nodes que nous voulons monitorer sont nos hyperviseurs "hyp-stu-141" et "hyp-stu-142". Nous allons donc les ajouter en cliquant sur "devices" et ensuite "add device". 

![add devices](https://github.com/user-attachments/assets/23223246-42e0-416f-99a0-d395a3f74f9f)

Nous encodons les informations demandées concernant l'hyperviseur "hyp-stu-141" : 
- Hostname ou IP : 172.16.0.14
- SNMP Port : 161
- Community : public

Nous appuyons ensuite sur le bouton "Add device" afin d'ajouter le node.

![infos hyp1](https://github.com/user-attachments/assets/8ae4ab27-c17b-46ba-8a1e-19269be87b0a)

Si un message d'erreur apparait lié à SNMP, il s'agit simplement de notre SNMP qui n'est pas activé sur l'hyperviseur. Nous devons donc procéder à l'installation et la configuration de SNMP sur l'hyperviseur. 

![porblem snmp](https://github.com/user-attachments/assets/7cbbd987-9b1b-4f3d-9641-11775a0dfb55)

### Installation et configuration de SNMP sur l'hyperviseur
Voici la commande à exécuter sur l'hyperviseur pour installer SNMP : 

    apt install snmpd

Nous devons ensuite ajouter les paramètres nécessaires dans le fichier "/etc/snmp/snmp.conf" qui vont nous servir à avoir un accès SNMP depuis la machine de monitoring par exemple. 
Nous devons donc remplacer les lignes "agentAdress" et "rocommunity" par ceci : 

    agentAddress udp:161
    rocommunity public default -V systemonly

![reglages snmp](https://github.com/user-attachments/assets/e36c5fba-7d7a-4d66-9ee3-6aacf7aff216)

Nous devons ensuite redémarrer le service SNMPD pour appliquer les changements : 

    systemctl restart snmpd

Nous pouvons maintenant retourner sur notre page d'ajout de nodes pour rentrer les informations nécessaires et ajoutons l'hyperviseur en cliquant sur le bouton "Add Device". 
Notre hyperviseur a bin été installé : 

![hyp1 reussi](https://github.com/user-attachments/assets/e4eb3d6b-4090-4eb7-a886-76055bf11cf4)

Nous répétons les mêmes étapes pour ajouter notre deuxième hyperviseur.
Nous pouvons ensuite voir tous les nodes qui ont été ajoutés. Nous pouvons maintenant monitorer nos hyperviseurs : 
 
![monitoring](https://github.com/user-attachments/assets/7f75ad61-84fe-4bdd-a20d-13e432f8f1b4)

## Synthèse SNMP

### Qu'est-ce que le SNMP et à quoi sert-il ?

SNMP (Simple Network Management Protocol) est un protocole de la famille TCP/IP (et plus précisément de la couche application) qui permet la transmission et la récupération de données de gestion entre les dispositifs réseau.

Pour le reformuler plus simplement on utilise principalement ce protocole lorsqu'on doit faire du monitoring de plusieurs dispositifs au sein de notre réseau.

Le principe de base d'SNMP dit que les systèmes de gestion de réseau sont basés sur ces éléments principaux :
- Un superviseur (manager)
- Des noeuds (nodes)
- Des agents SNMP
- MIB
- OID SNMP

#### Base de données d'informatique de gestion
Une MIB décrit la manière dont les informations sont échangés dans le système SNMP. Chaque agent SNMP possède sa propre base de données qui contient les informations concernant l'appareil qui est monitoré. Elle sert de base de données partagées entre l'agent et le gestionnaire SNMP (manager).

#### OID SNMP
L'OID SNMP veut dire Object ID, son rôle est de fournir une adresse à des composants afin qu'ils soient identifiable par le système. On dit que les objets définis par une et une seule instance sont qualifiés de scalaires contrairement à ceux qui sont définis par plusieurs instances qui sont regroupés dans des tables MIB. On les appelle les tableaux.

#### Community strings
Les community strings en SNMP agissent comme une forme d'authentification pour les appareils utilisant SNMPv1 et SNMPv2 entre les agents et le manager.
On peut le voir comme une paire d'utilisateur/mot de passe qui nous permet de nous connecter à un agent SNMP.
Cependant cette méthode a été abandonnée depuis l'arrivée d'SNMPv3.

#### SNMPv3
La version 3 d'SNMP est fournie avec une méthode d'authentification par user et des protocoles de chiffrage. On dit qu'elle est plus sécurisée, selon IBM la version 3 d'SNMP permet aussi de :

- Vérifier l'intégrité des données (pour vérifier qu'elles ne soient modifiées pendant un MIM par exemple).
- Vérifier l'origine des données pour s'assurer que la demande ou la réponse provient bien de la source attendue (Authentification).
- Vérifier l'actualité des messages/la confidentialité des données pour protéger contre les MIM.

#### User-Based Security Model (USM)
Depuis l'arrivée d'SNMP 3 on n'utilise plus les commmunity strings mais une méthode d'authentification par utilisateur. Dorénavant on vérifie l'agent/manager SNMP qui envoie une requête. Les managers et agents se partagent les utilisateurs et pour chaque utilisateur on a une clé définie.

Lorsque un appareil utilisant SNMP3 envoie une message, cette clé créer un hash à partir du message envoyé et cet hash sera ajouté à la fin du message pour vérifier si le destinataire est bien l'appareil attendue. Si le destinataire arrive a recrée le même hash, alors le message est qualifié de valide venant d'une source (utilisateur) authentifiée.

#### SNMP Trap
SNMP Trap est un protocole data unit (PDU) qui permet à un agent de faire une requête pour notifier le manager d'un événement important.

De manière générale les traps sont caractérisée par :

- Un élément déclencheur
- Une configuration côté périphérique
- Requêtes asynchrone

Il existe 2 types de SNMP Traps:

- Standard/generic trap : Elles sont définies ppar le RFC 1215, il y en a 6 : coldStart, warmStart, linkDown, linkUp, authenticationFailure et egpNeighborLoss.
- Enterprise-specific trap : Ce sont des traps personnalisables pour différents tâches.
