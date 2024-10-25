
- Voici notre rapport concernant le premier laboratoire du cours d'administration des réseaux. 
***

### Fonctionnement de Proxmox dans notre infrastructure 
- Proxmox va nous servir à interconnecter les machines virtuelles entre elles mais aussi avec le réseau extérieur. Dans le cadre de ce laboratoire, nous allons seulement utiliser un Linux Bridge qui correspond à un switch virtuel. 

### Étapes 
1. La connexion à l'hyperviseur se fait via le site https://hyp-01.lssystem.be

2. Pour nous connecter, nous utilisons comme nom d'utilisateur "st14" basé sur numéro de groupe et le mot de passe par défaut "Test123"

3. Pour des raisons de sécurité, nous avons changé notre mot de passe. 

4. Installation de Proxmox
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
 
5. Depuis la machine de Lucien Vervaeren, nous nous connectons à distance, grâce à une connexion RDP, à une machine dans le LAN du laboratoire. Comme nous sommes le groupe 1X, nous tapons l'adresse 193.190.65.82 :33891 dans la barre de recherche pour se connecter à la machine. 

6. Depuis la machine distante, nous nous connectons au GUI dans notre Proxmox installé au point 4. 

7. Création des Linux Bridges
- Nous sélectionnons notre hyperviseur et nous nous dirigeons dans l'onglet Network. 
- Nous appuyons sur le bouton Créer et choisissons l'onglet Linux Bridge. Le nom de notre Linux Bridge ici sera vmbr1. 

![Création Linux Bridge](https://github.com/user-attachments/assets/41811538-8446-4561-bd33-fe7d3ec18335)

- Nous sauvegardons les configurations des Linux Bridges 

![Sauvegarde config Linux Bridge](https://github.com/user-attachments/assets/40318055-7e48-4c1a-83db-fabae3482568)

- Nous créons un volume ZFS en RAID 1 => explication RAID 1 requise 

![création volume ZFS](https://github.com/user-attachments/assets/8ce19e49-2157-4cee-836a-a40c16f852d1)

- Nous téléchargeons une image Linux que nous allons installer sur nos machines virtuelles 

![image Linux ](https://github.com/user-attachments/assets/04cb0bce-875e-48d2-9bb5-9cb3fbcc45d3)

8. Nous passons maintenant à la création des machines virtuelles 
- Nous créons la première machine virtuelle connectée au réseau vmbr1 
- Nous créons la deuxième machine virtuelle connectée au réseau vmbr2 
- Nous créons la troisième machine virtuelle connectée au réseau vmbr1 et au réseau vmbr2 

***
 
### Objectif du laboratoire 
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


