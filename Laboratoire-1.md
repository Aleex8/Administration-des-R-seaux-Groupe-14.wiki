
- Voici notre rapport concernant le premier laboratoire du cours d'administration des réseaux. 
***

# Notre infrastructure
![schema_labo1](https://github.com/user-attachments/assets/18864b73-b403-406d-a14f-9565f134aa36)

### Explication du schéma 

Notre infrastructure est composé d'un hyperviseur (HYP-01) lié par un routeur vers l'extérieur. Pour parvenir de l'extérieur à notre hyperviseur, il faut passer par un Firewall, mais pour l'éviter il est possible, pour l'instant nous passons par un Jump, cela permet d'éviter les restrictions du Firewall.
Dans notre hyperviseur, nous avons créer la VM102, qui est lié vers l'extérieur, ainsi que les VM100 et VM101, qui sont chacune liée à la VM102, qui fait office de routeur pour accéder à Internet.

# Fonctionnement de Proxmox dans notre infrastructure 
- Proxmox va nous servir à interconnecter les machines virtuelles entre elles mais aussi avec le réseau extérieur. Dans le cadre de ce laboratoire, nous allons seulement utiliser un Linux Bridge qui correspond à un switch virtuel. 

# Étapes 
## 1.La connexion à l'hyperviseur 
- La connexion à l'hyperviseur se fait via le site https://hyp-01.lssystem.be

## 2. Nom d'utilisateur et mot de passe 
- Pour nous connecter, nous utilisons comme nom d'utilisateur "st14" basé sur numéro de groupe et le mot de passe par défaut "Test123"

## 3. Changement de mot de passe 
- Pour des raisons de sécurité, nous avons changé notre mot de passe. 

## 4. Installation de Proxmox
- Nous n'avons accès qu'à une seule machine virtuelle. Nous allons donc aller dessus pour accéder à la console et commencer l'installation GUI afin d'installer la GUI de Proxmox
- Nous choisissons d'utiliser 4Go du disque pour l'installation
- L'adresse IP de notre Proxmox sera 172.16.0.14 qui est basée sur notre numéro de groupe. 
- Notre passerelle par défaut aura comme adresse IP 172.16.0.1

![Passerelle par défaut](https://github.com/user-attachments/assets/d80c60f8-b84f-4e8e-8de6-5d0a270cffdc)

- L'adresse IP de notre DNS sera 1.1.1.1

![Config DNS](https://github.com/user-attachments/assets/ec883a89-eb81-4ce5-8cad-f316d6cfa180)

- Le nom de domaine sera formation.lab

![Config Nom de domaine](https://github.com/user-attachments/assets/3295b502-5b9c-484c-8c0a-d2f5781c8321)


- Nous mettons le FQDN hop-stu-141.ephec.lab => revoir la tournure de phrase parce que je sais pas trop comment le formuler 
- L'avertissement d'espace faible est à ignorer
 
## 5. Connexion RDP
Depuis la machine de Lucien Vervaeren, nous nous connectons à distance, grâce à une connexion RDP, à une machine dans le LAN du laboratoire. Comme nous sommes le groupe 1X, nous tapons l'adresse 193.190.65.82 :33891 dans la barre de recherche pour se connecter à la machine. 

## 6. Connexion GUI Proxmox
Depuis la machine distante, nous nous connectons au GUI dans notre Proxmox installé au point 4. 

## 7. Création des Linux Bridges
Il faut savoir qu'il existe déjà un Linux Bridge par défaut qui lie la VM qu'on veut à notre hyperviseur, c'est la vmbr0. Il faut donc créer des Linux Bridge qui lieront nos 3 futures VMs entre elles.

### Création de la vmbr1
Cette vmbr1 permettra de lier la future VM100 à la VM102 (fonction de routeur).
En allant dans l'hyperviseur, dans l'onglet Network et en appuyant sur le bouton Créer, nous pouvons choisir de créer un Linux Bridge.
- Nom : vmbr1
![Création Linux Bridge](https://github.com/user-attachments/assets/41811538-8446-4561-bd33-fe7d3ec18335)

Le bouton Appliquer la configuration permet de sauvegarder les modifications.

![Sauvegarde config Linux Bridge](https://github.com/user-attachments/assets/40318055-7e48-4c1a-83db-fabae3482568)

### Création de la vmbr2
Cette vmbr2 permettra de lier la future VM101 à la VM102.
Mêmes configurations que pour la vmbr1 sauf que le nom est vmbr2

### Création d'un volume ZFS en RAID 1
=>  explication RAID 1 requise 

![création volume ZFS](https://github.com/user-attachments/assets/8ce19e49-2157-4cee-836a-a40c16f852d1)

### Téléchargement d'une image Linux
Télécharger l'image Linux sur notre proxmox va pouvoir installer Linux sur nos futures VMs.

![image Linux ](https://github.com/user-attachments/assets/04cb0bce-875e-48d2-9bb5-9cb3fbcc45d3)

## 8. Création des machines virtuelles

### Création de la VM100

 - Dans l'hyperviseur, dans la barre du dessus, le bouton `Créer une VM` d'initialiser la création de la VM.

![image](https://github.com/user-attachments/assets/5edb0db1-39c7-420b-bdbf-33ed08f1e9e2)

 - Dans l'onglet Général : 
   - Noeud : hyp-stu-141
   - VM ID : 100
   - Nom : vm0

![image_2](https://github.com/user-attachments/assets/c062cba1-2a2b-4cd2-a382-8021b9985880)


 - Dans l'onglet Système d'exploitation : 
   - Image ISO : notre image Linux qu'on a installé auparavant dans notre Proxmox.

![image 3](https://github.com/user-attachments/assets/4b3b230e-97fe-4507-9fd0-797e06e8dae6)

 - Dans l'onglet Disque : 
   - Taille de disque : 4Go

![image 4](https://github.com/user-attachments/assets/2d692b52-607e-41d7-9c0c-45126baf9a34)

 - Dans l'onglet Réseau :
   - Pont (bridge) : vmbr0 (cela permet de lier la VM100 au Linux Bridge vmbr1 que nous avons installés avant)

![image 5](https://github.com/user-attachments/assets/13aaade7-8b09-4f7a-a64c-8300bca6eb3f)

 - Vérification de la création de la VM100 dans l'hyperviseur

![image 6](https://github.com/user-attachments/assets/592f6f49-90be-460a-8336-4302e29a6997)

### Création de la VM101
- Même étapes que la création de la VM100 sauf : 
 - Dans l'onglet Général : 
   - Noeud : hyp-stu-141
   - VM ID : 101
   - Nom : vm1

 - Dans l'onglet Réseau :
   - Pont (bridge) : vmbr2 (cela permet de lier la VM101 au Linux Bridge vmbr2 que nous avons installés avant)

### Création de la VM102
- Même étapes que la création de la VM100 sauf : 
 - Dans l'onglet Général : 
   - Noeud : hyp-stu-141
   - VM ID : 102
   - Nom : vm2

 - Dans l'onglet Réseau :
   - Pont (bridge) : vmbr1 (cela permet de lier la VM101 au Linux Bridge vmbr1 que nous avons installés avant)

## 9. Configuration des VMs

### Configurations de la VM101
- L’onglet Console permet d’accéder à l’interface Linux de la VM
![confVM101 1](https://github.com/user-attachments/assets/f707d419-4981-47dd-b129-060c51ddea2b)

- Il faut commencer par installer la GUI de Linux pour plus de confort et de simplicité d’utilisation. 
- Choisissez la langue qui vous convient le mieux (dans notre cas c’est le Français)
 
![confVM101 2](https://github.com/user-attachments/assets/feed6c1b-5c68-41d5-b293-e746a397446f)

- Choisissez le pays en fonction où vous résidez pour avoir les bons paramètres de fuseau horaire. 

![confVM101 3](https://github.com/user-attachments/assets/92490bf3-a5c5-4984-8b44-381fcc423863)

- Choisissez le clavier que vous préférez (Belge dans notre cas) 

![clavier](https://github.com/user-attachments/assets/7dde06fe-216a-4462-9f26-149c602f785f)

- Il faut configurer manuellement le réseau car il n’y a pas de DHCP configuré. 

![reseau](https://github.com/user-attachments/assets/69d017d8-d161-440f-9f16-e091f1df1b9e)

- IP de la VM100 : 192.168.1.2 (réseau VM100-VM102 = 192.168.1.0) 

![ip reseau](https://github.com/user-attachments/assets/95146ac4-9b57-4abe-a1a9-351c39ba272e)

- Passerelle par défaut : 192.168.1.1 

![gateway](https://github.com/user-attachments/assets/d4eb963b-27f6-44ba-8d49-3334ed07fb30)

- Serveur de nom : 1.1.1.1 

![DNS](https://github.com/user-attachments/assets/e1b8232d-db17-453f-a33c-b202ebaffd44)

- Nom du système : vm0 

![nom_sys](https://github.com/user-attachments/assets/db0ea92b-0a40-47c1-bb58-d2e1f338ce73)

- Nom de domaine : formation.lab 

![domaine](https://github.com/user-attachments/assets/b3039c17-8e37-4b2c-a67c-c89f549b72a7)

- Création d’un superutilisateur (nom + mode de passe) 

![superutilistaeur](https://github.com/user-attachments/assets/a56d9e36-c943-4d48-9587-6566047160c7)

- Création User (coursAdmin) 

![utilisateur](https://github.com/user-attachments/assets/db25f878-c150-4196-8c6b-d5da85397325)

- Création Login (coursAdmin) 

![login](https://github.com/user-attachments/assets/5e291509-56e2-4e83-b5ec-29afbd4e805c)

- Choix du mot de passe coursAdmin 

![mdp_utilisateur](https://github.com/user-attachments/assets/b1ea8d8a-6efb-4df1-8ff3-b759575878b3)

- Choix d’un disque entier pour aider au partitionnement du disque 

![disque_entier](https://github.com/user-attachments/assets/adff4ec1-a562-4419-b3d2-ca03c6823c43)

- Type de partitionnement : Tout dans une seule partition
 
![partitionnement](https://github.com/user-attachments/assets/7ecbf2ab-6981-4581-8449-ecb0e2fef5c9)

- Erreur

![erreur](https://github.com/user-attachments/assets/fa1e6c60-b463-46be-8c86-03dc7f10a540)

- Solution à l’erreur.

![solution](https://github.com/user-attachments/assets/dbdc1658-7051-4d25-8934-695925863bd1)

- Installation du programme de démarrage GRUB sur le disque principal : GRUB permet à démarrer le système d’exploitation dans le cas où la machine ne détecte pas le système d’exploitation de base 

![GRUB](https://github.com/user-attachments/assets/7941f910-82c0-4c5d-9826-918415ebdb5a)

- Choix manuels du chemin de l’installation de GRUB 

![chemin_GRUB](https://github.com/user-attachments/assets/58f2a2aa-75d6-40a8-ace4-04f216e3c10c)

- Le chemin de l’installation de GRUB est /dev/sda 

![chemin](https://github.com/user-attachments/assets/ff7ef9b5-8e32-4afd-8b5a-a57878b2f1ee)

### Configuration de la vm101
- la configuration est la même que la configuration de la vm100 mais diffère sur quelques points quand même : 
- L'adresse IP de la VM101 est 192.168.2.2
- L'adresse IP de la passerelle par défaut est 192.168.2.1 
- Le nom du système est vm1

### Configuration de la vm102
La configuration est la même que la configuration de la vm100 mais diffère quand même sur quelques points : 
- L'adresse IP de la VM102 est 172.16.0.141/24
- L'adresse IP de la passerelle par défaut est 172.16.0.1
- Le nom du système est vm2
- Nous ajoutons une carte réseaux pour y lier le Linux Bridge vmbr1

![Ajout carte réseau vm3 vmbr1](https://github.com/user-attachments/assets/891371bf-c0bc-484d-9115-c77b0eaa3ff8)

- Nous ajoutons une carte réseaux pour y lier le Linux Bridge vmbr2


## 10. Configuration en CLI du hardware de VM102
- Accédez à la console via l'onglet Console

- Se connecter à l'utilisateur soit Root (admin) soit coursAdmin (notre utilisateur)

- Exécutez la commande `cat etc/network/interfaces` (qui est le fichier de configuration des interfaces de la VM102). Nous pouvons voir que l'interface `ens18` est bien déjà configuré pour la route vers internet.
 
![image](https://github.com/user-attachments/assets/3506dd2e-c48c-4cb5-92b5-629d6de0d718)

- Exécutez la commande `ip a`. Cela permet de voir les interfaces réseaux existantes de la VM102. Nous pouvons voir que `ens18` a bien l'ip 172.16.0.114 (comme marqué dans le fichier `etc/network/interfaces`). Cependant, nous pouvons également y voir les interfaces `ens19` et `ens20`. Nous pouvons aussi remarquer que les interfaces sont en état DOWN contrairement à l'interface `ens18` qui est l'état UP par défaut.

![image](https://github.com/user-attachments/assets/e8c26f9e-f817-458f-9f95-e7b7bf63903c)

- Ensuite il faut retourner dans le fichier etc/network/interfaces cette fois en mode édition avec la commande `nano etc/network/intefaces`et y ajouter les interfaces de vmbr1 (ens19) et vmbr2 (ens20) comme ceci :

![image](https://github.com/user-attachments/assets/0a1ffb7c-56ed-4a2b-bf09-8108ff14a5e9)

- Les interfaces ens18, ens19, et ens20 sont configurées avec allow-hotplug. Cela signifie que ces interfaces seront activées automatiquement lorsque le système détecte qu'elles sont connectées, mais elles ne seront pas activées par défaut au démarrage du système si elles ne sont pas déjà branchées ou détectées.

- Une fois cette manipulation effectuée, il vous faudra exécuter ces commandes : `ip link set ens19 up` et `ip link set ens20 up` elles permettent d'activer les interfaces et passer leurs état de DOWN à UP. 

- Exécuter ensuite `sudo systemctl restart networking` afin de redémarrer le service réseau.

- Pour vérifier si les modifications ont bien été prise en compte : on re-exécute la commande ` ip a `. Voici l'affichage que vous devriez avoir si vous avez suivis toutes les étapes correctement :

![image](https://github.com/user-attachments/assets/85578bd8-ea44-4448-b96e-a3a6addbe4fa)

- Sur cette photo, vous pouvez voir que les interfaces `ens19` et `ens20` sont maintenant en état UP et possède bien des ip
.
 






# Objectif du laboratoire 

1. L'objectif de ce laboratoire est que la machine virtuelle 3 soit utilisée comme routeur afin que la machine 1 puisse communiquer avec la machine 2
2. Nous allons maintenant vérifier l'interconnexion entre les machines virtuelles via des pings 
- Ping depuis la machine virtuelle 3 vers la machine virtuelle 2

![ping vm3 vers vm2](https://github.com/user-attachments/assets/55a9361f-4d3c-483a-bcf2-2903b9e91334)

- Ping depuis la machine virtuelle 3 vers la machine virtuelle 1

![ping vm3 vers vm1](https://github.com/user-attachments/assets/d35683e3-fb61-48e2-ab0d-44d0a7c8a502)


- Ping depuis la machine virtuelle 1 vers la machine virtuelle 2

![ping vm1 vers 2](https://github.com/user-attachments/assets/99335b92-6670-489e-bccf-f447e7f3c1c8)


- Ping depuis la machine virtuelle 2 vers la machine virtuelle 1

![ping vm2 vers vm1](https://github.com/user-attachments/assets/63217a2b-5096-451d-b619-23e5e9de13b3)


3. Nous allons maintenant vérifier que nos machines virtuelles aient bien accès à Internet
- Ping depuis la machine virtuelle 3 vers Internet 

![ping vm3 vers internet](https://github.com/user-attachments/assets/f00c02c8-d13f-4c8a-ac3a-e770f3f306bd)


- Ping depuis la machine virtuelle 2 vers Internet

![ping vm2 vers Internet](https://github.com/user-attachments/assets/827d7a76-d832-4132-be47-fbce8136593a)


- Ping depuis la machine virtuelle 1 vers Internet 

![ping vm1 vers Internet ](https://github.com/user-attachments/assets/85ab73d9-a785-4ad6-88b3-2a29fa42d6de)


