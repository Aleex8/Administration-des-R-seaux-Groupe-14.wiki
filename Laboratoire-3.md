##### Étudiants ayant participé au laboratoire 3 : 
- Lucien Vervaeren 
- Alexandre Brugger 
- Guillaume Delferiere

## Prérequis 
Comme énoncé dans le document donné afin de réaliser le laboratoire 3, nous allons modifier le stockage en créant un nouvel espace de stockage de type Directory dans l'hyperviseur et dans le Datacenter. 
- Suppression du disque ZFS dans nos deux hyperviseurs 

![suppression disque ZFS](https://github.com/user-attachments/assets/d72d12fc-6600-4a2a-a723-3de3cbc0f6eb)

![pop up suppression disque ZFS](https://github.com/user-attachments/assets/3b2a6808-235f-4af4-a0fb-7c89b06518c9)

- Création des répertoires "ISO" dans nos hyperviseurs

![Création répertoire premier hyperviseur](https://github.com/user-attachments/assets/98a64f28-b8bb-40dc-90a2-2f563d16c1a3)

![pop up création répertoire](https://github.com/user-attachments/assets/3c2f7bcf-22bb-4209-9b64-1968c50cb9d1)


## Téléchargement Fichiers
##### Téléchargement de l'image Windows Server 2022 et de virtio sur nos hyperviseurs qui nous servirons à créer nos VMs

- Téléchargement du fichier ISO 

![Téléchargement du fichier ISO](https://github.com/user-attachments/assets/7af1a4e6-0ce5-4f6a-9cd2-4191bda7bff3)

![pop up téléchargement ISO ](https://github.com/user-attachments/assets/9285d4c2-9017-43b2-ae79-472c303a49f4)

- Téléchargement du matériel virtuel virtio qui possède des drivers que nous aurons besoins

![Téléchargement virtio](https://github.com/user-attachments/assets/ae66fbe5-b7ef-4dc8-be1b-4ed5f33f8fd0)

## Création de la machine virtuelle sous Windows 
La création et la configuration de nos deux machines virtuelles, qui nous serviront de client et de serveur, suivront la procédure décrite via ce lien : https://github.com/Aleex8/Administration-des-R-seaux-Groupe-14/wiki/Création-d'une-machine-virtuelle-sous-Windows-Server-2022

## Installation de Windows Server 2022
L'installation et la configuration de Windows Server 2022 sur nos deux machines virtuelle suivront la procédure décrite via ce lien : https://github.com/Aleex8/Administration-des-R-seaux-Groupe-14/wiki/Installation-de-Windows-Server-2022

## Configuration de la machine virtuelle
##### Connexion au compte administrateur 
![page accueil base windows ](https://github.com/user-attachments/assets/21537330-4b27-4125-a0c7-f4f5516f1d05)

Pour accéder à la page de connexion, nous utilisons la barre de contrôle sur le côté gauche de l'écran. Nous utilisons le dernier bouton de la liste qui est l'équivalent de "Ctrl + Alt + Delete"
Nous avons maintenant accès à la page de connexion et pouvons entrer notre mot de passe. 
![Page accueil windows avec le menu gauche](https://github.com/user-attachments/assets/71221b95-3dc3-4aef-860c-e5626f3e405b)


Au lancement de la machine virtuelle, l'application "Server Manager" va pouvoir nous permettre de configurer notre machine. Nous observons qu'il n'y a pas d'option pour ajouter une adresse IP à la machine ce qui nous permet de remarquer qu'il n'y pas de carte réseau. 
![application Server Manager](https://github.com/user-attachments/assets/5fa6102c-1da1-46ab-bd44-bf330da11320)

##### Installation de la carte réseau
Nous allons maintenant attribuer une adresse IP statique à notre machine. Nous allons sur le driver Virtio et utilisons le wizard "vitro-win-gt-x64"

![wizard virtio](https://github.com/user-attachments/assets/d6930ac6-ce9f-4486-aabc-d9180dbb8534)

<img width="384" alt="wizard virtio 2" src="https://github.com/user-attachments/assets/437277af-1bc7-40a0-9165-3d6b124cddb5">

<img width="382" alt="wizard virtio 3" src="https://github.com/user-attachments/assets/4ffd3d79-9898-4689-afca-657f5f2722bd">

<img width="378" alt="wizard virtio 4" src="https://github.com/user-attachments/assets/63e5127a-28f1-4ba5-8d7c-369ae13a0220">

<img width="381" alt="wizard virtio 5" src="https://github.com/user-attachments/assets/8d46ea4c-7650-4bb9-bc34-ee301a55853c">

Une fois l'installation terminée, nous cliquons sur finish et nous pouvons voir qu'un paramètre "Ethernet" est apparu dans l'interface du Server Manager

<img width="382" alt="wizard virtio 6" src="https://github.com/user-attachments/assets/5d55a40d-9f85-43df-bba4-da5e292375f3">


##### Attribution d'une adresse IP 
Afin de pouvoir attribuer une adresse IP à notre machine, nous cliquons sur le texte bleu à droite du paramètre Ethernet et sélectionnons le réseau "Ethernet"
 
![Attribution IP 1](https://github.com/user-attachments/assets/1b1026b9-f70e-49c8-988f-06f7c9a178ce)

Nous cliquons ensuite sur "Properties"

![Adresse IP 2](https://github.com/user-attachments/assets/85bd56f0-b477-4022-9f10-b9804a77d6f1)

Nous choisissons le protocole IPv4 et cliquons sur "Properties"

![Adresse IP 3](https://github.com/user-attachments/assets/ff8672e4-67cb-49e4-b3e0-8f5cde4e85b4)

Nous pouvons ensuite choisir l'option "Use the Following Ip address" et nous pouvons donc attribuer une adresse IP statique ) notre machine 

<img width="302" alt="IP VM Windows" src="https://github.com/user-attachments/assets/e0bb0f5c-ab66-4c87-96e0-45b7f03e4584">

##### Changement du Time zone de la machine 
Nous choisissons la time zone "(UTC + 01:00) Brussels"

![Date Time pour la VM](https://github.com/user-attachments/assets/f1a1024c-16e8-4fe2-ba9a-f790057b1e58)

##### Changement du nom de la machine virtuelle
Nous changeons le nom de la machine virtuelle afin d'améliorer la clarté dans notre infrastructure. 
Nous cliquons sur le texte bleu à droite du paramètre "Computer Name"

<img width="992" alt="Computer name Domain name" src="https://github.com/user-attachments/assets/65ad1914-eef5-413d-9d22-aa8a357f6f90">

Nous appliquons les changements effectués et redémarrons la machine
 
<img width="586" alt="Restart de la machine " src="https://github.com/user-attachments/assets/160d1209-90ce-4586-b1d2-26ea404a7e57">


##### Vérification
Nous pouvons constater que notre machine est connectée à Internet

<img width="275" alt="Connection internet dans la VM " src="https://github.com/user-attachments/assets/4e9b4815-4e88-4c41-b8e2-a5ac4da5f60f">

## Configuration du Domain Controller sur la machine virtuelle qui nous sert de serveur
##### Ajout des rôles et des fonctionnalités 
Pour ajouter les rôles et les fonctionnalités que nous voulons à notre serveur, nous devons aller dans la section "Manage" ensuite dans "Add Role and Feature"

<img width="988" alt="ajout de rôle et de features" src="https://github.com/user-attachments/assets/5a70e9bf-0874-4594-99ad-01c1023bf931">

Un wizard d'insallation est lancé. 

<img width="607" alt="begin wizard installation" src="https://github.com/user-attachments/assets/812d0a14-3f34-4076-ae2e-f84cf29de7b8">

##### Choix de l'option "Rôle-based or feature-based installation"

<img width="602" alt="role based feature based installation" src="https://github.com/user-attachments/assets/bc2159af-88a2-4d18-8d2c-4d9a7e709b60">


##### Choix du serveur sur lequel nous installons les rôles et les fonctionnalités 

<img width="602" alt="choix du serveur" src="https://github.com/user-attachments/assets/37972643-d8bb-4f55-b9e8-893c4fe2e952">


##### Choix des des rôles que le serveur va tenir
- File and storage services
- Active Directory domain services
- DHCP server
- DNS Server
Lors de l'ajout d'un rôle, il faut cliquer sur "Ad Features" du pop-up

<img width="602" alt="choix des roles du serveur" src="https://github.com/user-attachments/assets/fc3b1493-7acb-4409-9c44-afbb747bfa8f">

##### Ajout de la fonctionnalité "Group Policy Management"
Nous ajoutons uniquement la fonctionnalité "Group Policy Management"

<img width="604" alt="Group policy management" src="https://github.com/user-attachments/assets/c0fd2663-1da5-49dd-825b-e273ce6f8097">

##### Page concernant le DHCP Server, DNS Server et l'AD DS
Nous cliquons simplement sur "Next"

<img width="604" alt="dhcp server" src="https://github.com/user-attachments/assets/c2a92977-1f38-4663-9eb7-c5b5997f9052">

<img width="600" alt="dns server" src="https://github.com/user-attachments/assets/1031d075-1eac-48bc-88d7-4bc48090a871">

<img width="601" alt="Active Directory " src="https://github.com/user-attachments/assets/2d552425-f3a7-454c-b03f-4c88c6a46f41">


##### Installation des rôles et des fonctionnalités
 
<img width="603" alt="confirmation installation" src="https://github.com/user-attachments/assets/1b5f4e01-ca90-4cbc-b143-c2dc5db66a72">
<img width="598" alt="Installation" src="https://github.com/user-attachments/assets/8fccd852-1496-49d0-b640-94f019755221">

## Configuration du Domain Controller 
Maintenant que les rôles du serveur ont été déterminés, nous pouvons maintenant cliquer sur l'option "Promote this server to a domain controller". Cela nous serviras à controler le domaine que nous allons créer avec notre serveur machine.

<img width="985" alt="commencement configuration domain controller" src="https://github.com/user-attachments/assets/27eca249-3b3f-45c5-b1a9-3c5b2938704d">

Nous cliquons sur "Add a new forest" car nous n'avons pas de domaine parent. Notre nom de domaine sera "stu14.lab"

<img width="580" alt="Nom de domaine" src="https://github.com/user-attachments/assets/1190b6c5-5c55-4505-bc1f-c442fb8861de">


##### Choix de l'option "serveur DNS"
Nous cochons l'option serveur DNS et choisissons un nouveau mot de passe pour le Recovery Mode

<img width="584" alt="option serveur DNS et mdp recovery" src="https://github.com/user-attachments/assets/2f5f53a2-2cf9-4f41-b6fa-d867cf387966">

##### Les options DNS 
Nous ne pouvons pas créer de déléguation DNS, nous cliquons simplement sur NEXT

<img width="579" alt="pas de délégation DNS " src="https://github.com/user-attachments/assets/b2018ec2-4baa-4445-8887-c4f30969bea9">

##### Choix du nom de domaine
Nous choisissons de laisser le nom de domaine de base qui est "STU14"

<img width="584" alt="Nom de domaine NETBIOS" src="https://github.com/user-attachments/assets/a5ab7389-6c50-4419-a5a7-9bea20e0bded">

##### Choix des emplacements
Nous laissons les emplacements proposés par défaut

<img width="581" alt="Chemin par défaut " src="https://github.com/user-attachments/assets/f1bc7ff0-0a25-4855-874f-342d127dc9b2">


##### Récap des options
Nous vérifions que tous les paramètres choisis soient les bons et cliquons sur "Next"

<img width="578" alt="bon paramètres donc next" src="https://github.com/user-attachments/assets/b7187b92-e9c7-4e19-bed4-e488ececa99b">

##### Finalisation de la configuration du Domain Controller
Nous cliquons sur l'option "Install. 

<img width="581" alt="installation domain controlller" src="https://github.com/user-attachments/assets/f74f0aea-d517-4872-a2b1-5d40de03c366">

Une fois l'installation finie, notre machine va redémarrer car l'Active Directory a été installé dessus

![installation terminée domain controller](https://github.com/user-attachments/assets/70534b0b-7d90-4a42-8611-bd99e0b08457)


##### Vérification
Nous effectuons la commande "dcdiag" pour vérifier que nos connexions et que notre DNS sont configurés correctement

<img width="504" alt="vérification installation domain controller" src="https://github.com/user-attachments/assets/809a0dd4-97b0-4f0b-a874-7b2cc692397e">


## Gestion de l'AD avec la console ADUC
##### Ouverture de la console "Active Directory Users and Computer"
- Cette console va gérer les objets de l'Active Directory (utilisateurs, groupes utilisateurs et machines). 

![Accès console ADUC](https://github.com/user-attachments/assets/a6005419-d9a7-416b-8db9-8de5f7eb677e)


##### Création des "Organizational Units"
- Ces "OU" nous servirons de répertoires d'objet afin d'avoir une structure propre dans notre Active Directory 

###### Étapes de la création d'un Organizational Unit 
1. Nous allons dans la section "Tools" et nous choisissons l'option "Active Directory Users and Computers"
2. Nous faisons un clic droit sur notre domaine stu14.lab. Nous choisissons l'option "New" et ensuite "Organizational Unit"

![Création OU ](https://github.com/user-attachments/assets/5a59662a-0484-4aea-a742-504f66632fc8)

3. Nous choisissons le nom que nous voulons et cliquons sur "OK"

En suivant ces différentes Étapes, nous allons créer 3 "OU" différentes : 
- Création d'une nouvelle "OU" : Utilisateurs

![Attribution nom utilisateurs](https://github.com/user-attachments/assets/06d11de4-2864-430f-8d48-3f17d4f03cb1)

- Création d'une nouvelle "OU" : Groupes

<img width="333" alt="Création OU groupes" src="https://github.com/user-attachments/assets/40af5bb4-b595-4e4d-8162-ae3edff53c60">

- Création d'une nouvelle "OU" : Ordinateurs

<img width="335" alt="Création OU Ordinateurs" src="https://github.com/user-attachments/assets/e83e2a13-ff32-45e2-b406-2efe15aa80ae">


##### Création d'un utilisateur dans "Utilisateurs"
-Nous faisons un clic droit sur l'Organizational Unit "utilisateurs". Nous choisissons ensuite l'option "New" et ensuite "User"

<img width="624" alt="Création Utilisateurs" src="https://github.com/user-attachments/assets/89a3e615-3b32-4e75-895b-aa52f6911298">

- Nous pouvons configurer les informations sur l'utilisateur que nous venons de créer

<img width="330" alt="paramètres utilisateurs" src="https://github.com/user-attachments/assets/795fbf8e-f701-4477-b476-61ff77b5e80a">

- Nous choisissons un mot de passe que l'utilisateur concerné pourra changer plus tard
- Nous cliquons ensuite sur "Finish" pour terminer la création de l'utilisateur. 

<img width="333" alt="Vérif user création" src="https://github.com/user-attachments/assets/3ca0fa5f-4870-43f5-a3c4-1db52530c19d">

<img width="574" alt="Affichage user dans utilisateurs" src="https://github.com/user-attachments/assets/6ba53f47-d93e-4b43-8536-513ea5518e89">

##### Création d'un groupe dans "Groupes"
- Nous faisons un clic droit sur l'Organizational Unit "Groupes". Nous choisissons l'option "New" et ensuite "Group"

<img width="624" alt="création groupe dans Groupes" src="https://github.com/user-attachments/assets/ef73b4e5-bd08-4856-9f64-d43ea2519a3b">

- Nous pouvons choisir les différents paramètres du groupe. Nous gardons les paramètres par défaut des options "Group Scope" et "Group Type"

<img width="332" alt="paramètres groupe" src="https://github.com/user-attachments/assets/8d983843-02fe-4a4c-bcb9-876f2bd6bc59">

- Vérification de la création du groupe Étudiant dans l'OU "Groupes"

<img width="582" alt="groupe etudiant dans Groupes" src="https://github.com/user-attachments/assets/49bccd04-86fe-4207-804d-8c141839b180">

##### Ajout d'un utilisateur au groupe 
- Pour ajouter un utilisateur à un groupe, nous allons dans l'OU "utilisateurs" et nous faisons un clic droit. Nous cliquons ensuite sur l'option "Add to a Group"

<img width="582" alt="ajout utilisateurs à un groupe" src="https://github.com/user-attachments/assets/f99f9d79-2266-47bb-9a47-2e7a3c2748ea">

- L'option "Check Names" permet à l'utilisateur de trouver le nom du groupe qui pourrait correspondre à l'input mis dans la zone de texte

<img width="351" alt="Check Names" src="https://github.com/user-attachments/assets/97593c81-d131-454e-99f8-705b85c9abd0">

<img width="349" alt="CheckNames" src="https://github.com/user-attachments/assets/f2b21e72-c6f0-4a4b-9132-e0d1bab35321">

 
- Pour vérifier que notre utilisateur a bien été ajouté au groupe que nous voulons, nous pouvons regarder dans l'onglet "Member Of" des propriétés de l'utilisateur. 

<img width="580" alt="Vérification utilisateur dans groupe " src="https://github.com/user-attachments/assets/47bfdb9d-d6bb-4c80-aec8-6da84a4e2269">


## Ajout d'une machine dans le domaine
- Nous allons ajouter la 2ème machine virtuelle qui joue le rôle de client dans notre domaine "stu14.lab"

##### Changement du serveur DNS 
- Nous devons changer la configuration réseau de la machine client pour qu'elle utilise la machine WIN-SERVER (Domain Controller) comme serveur DNS principal. 
- Nous allons donc changer les paramètres DNS dans les propriétés réseau en entrant l'adresse IP du WIN-SERVER comme serveur DNS principal

![ip client dns serveur](https://github.com/user-attachments/assets/b0a73a8e-f0f1-42f1-ba44-f46a993417a0)

##### Ajout de la machine dans le domaine
- Nous cliquons sur le texte à droite du paramètre "Computer Name" qui se trouve dans l'interface "Server Manager" de la machine client. Nous cochons l'option "Domain" et entrons "stu14.lab" dans la zone de texte en dessous

![domain name changement ](https://github.com/user-attachments/assets/5144972a-7d22-4338-af57-3064bf7373c2)

- Pour rejoindre le domaine, nous devons utiliser un compte utilisateur qui a les permissions. Nous allons donc utiliser le compte utilisateur que nous avons créé ci-dessus. 

##### Vérification
- L'ordinateur a bien été ajouté au domaine "stu14.lab"

![Message validation ajout machine au domaine](https://github.com/user-attachments/assets/ba76ad39-7fda-4c67-b3ea-75ff0b56d149)

![Vérification ordinateurs](https://github.com/user-attachments/assets/0d7b1538-d940-4d58-9833-20353974e110)

- Le compte utilisateur fonctionne bien 

![Connexion nouveau user](https://github.com/user-attachments/assets/c76747ed-9bef-4f3e-a8ee-53b2b9bbace2)

![Connexion nouveau user 2](https://github.com/user-attachments/assets/ea383492-2f87-4ba4-a34f-deaf68207633)

##### Déplacement de l'ordinateurs dans l'OU 
- Dans la section "Tools" et dans l'option "Active Directory Users and Computers" sur le Domain Controller (Win-Server), nous constatons que la machine client a été correctement ajouté dans le domaine. Nous allons ensuite le déplacer dans l'OU "ordinateurs" que nous avons créé ci-dessus

![Déplacement ordinateur dans OU](https://github.com/user-attachments/assets/a3bda073-11a8-44e2-a8d4-b5dc566e5130)


## Gestion de domaine
##### Création d'un GPO (voir à quoi ça correspond)
- Nous allons créer un GPO "Etudiants Policy" qui donnera certains droits aux utilisateurs du groupe "Étudiants"

![Option Group Policy Management](https://github.com/user-attachments/assets/478bb9c9-444e-457c-9920-e5d86400c122)

- Nous allons dans l'onglet "Tools" et ensuite dans "Group Policy Management"
- Nous trouvons un dossier "Group Policy Objects" dans le domaine stu14.lab. Nous faisons un clic droit sur ce dossier et ensuite sur "New"

<img width="570" alt="Nouvelle GPO " src="https://github.com/user-attachments/assets/358dcf3c-c548-49ad-b1cf-e75e8b0853f2">

- Nous choisissons le nom que nous voulons 

<img width="296" alt="Nouveau nom pour le GPO" src="https://github.com/user-attachments/assets/af55c7c0-4943-4758-b89f-d479cbc9a20d">

- Notre GPO maintenant créé, nous allons l'éditer pour changer les droits que les utilisateurs vont avoir. Nous faisons donc un clic droit sur le GPO et cliquons sur l'option "Edit"

<img width="619" alt="Edit du GPO " src="https://github.com/user-attachments/assets/d0edbc0a-24f9-4b4f-a440-b351fabafe63">

- Nous allons dans l'onglet "Settings" et faisons un clic droit sur "Edit"

##### Modification des paramètres NTP 
- Nous pouvons retrouver les paramètres NTP dans le dossier "Time Providers" 

![Dossier Time Providers](https://github.com/user-attachments/assets/5ce346aa-e932-41ad-9a57-d40dd6df6483)


- Pour activer les 2 paramètres liés au Windows NTP Client, nous faisons un double clic sur chaque paramètres et cochons l'option "Enable" dans le pop-up qui est apparu. 

![Activation 2 paramètres Windows NRT Client](https://github.com/user-attachments/assets/81052ed6-6f69-43bc-b473-fbc1e8e2acc1)

- Vérification que les paramètres ont bien été appliqués

![Vérification fichier Time Providers](https://github.com/user-attachments/assets/1681fc75-5330-4cf8-bbea-305be5ec9294)

##### Ajout d'une politique de complexité des mots de passe
- Nous allons dans la section "Account Policies" et ensuite dans "Password Policy" afin de retrouver les différentes politiques de complexité de mots de passe.
 
![Chemin password Policy](https://github.com/user-attachments/assets/4cb3ea70-6c4d-42e7-81ae-f1a35263e2da)

- Nous activons le paramètre "Password must meet complexity requirements" en double cliquant sur le paramètre et en cochant "Enable"

![Activation du paramètre password policy](https://github.com/user-attachments/assets/deb18484-3d1d-440e-8063-35457e0498ac)

- Nous pouvons constater que le paramètre a été activé

![Vérification paramètre actif ](https://github.com/user-attachments/assets/63b43dc8-51c1-4df1-90a2-673be7493ef1)

##### Activation du RDP pour les utilisateurs 
- Nous allons éditer le paramètre "Allow users to Connect remotely by using Remote Desktop Services" afin d'autoriser la connexion RDP pour les membres du groupe "Étudiants". Ce paramètre se trouve dans le dossier "Connections" qui se trouve dans le dossier "Remote Desktop Sessions"

![Activation du RDP utilisateurs ](https://github.com/user-attachments/assets/97329d14-dd59-40c6-b860-e2263c76428e)

- Nous cochons ensuite "Enable" pour activer ce paramètre

![Option Enable RDP](https://github.com/user-attachments/assets/916f214c-0aa4-4533-bdbb-a4efdf3ccfea)

- Nous constatons que le paramètre a été activé

##### Liaison d'un GPO avec un groupe 
- Nous allons maintenant lier notre GPO à notre groupe "Étudiants" pour que les politiques que nous avons configuré ci-dessus puisse être appliquer à tous les utilisateurs de notre groupe. 

- Nous faisons un clic droit sur l'OU "groupes" et choisissons "Link an Existing GPO"

![Liaison GPO avec un groupe ](https://github.com/user-attachments/assets/9af46b88-0840-435f-9da2-223d3400a407)

- Nous choisissons le domaine "stu14.lab" et notre GPO "Etudiants Policy"

![Choix GPO Etudiants Policy](https://github.com/user-attachments/assets/53b63d8d-6371-46cf-8b94-0aa69f8e43e2)

- Vérification que la liaison entre notre GPO et notre groupe "Étudiants" a été bien faite

![Vérification liaison GPO](https://github.com/user-attachments/assets/1bbdb28d-6111-497d-ac5f-1134a7c9bcd3)

- Nous allons dans la partie "Security Filtering" qui se trouve dans notre "Etudiants Policy" pour pouvoir gérer les groupes d'utilisateurs qui ont accès à ce GPO. Nous ajoutons le groupe "Étudiants" en cliquons sur "Add"

![Ajout du groupe etudiant](https://github.com/user-attachments/assets/c2bd0c10-c277-439e-b17c-07f4ca6f5236)

- Vérification de l'ajout

![Vérification ajout ](https://github.com/user-attachments/assets/5e49f735-07bd-4f5d-b37d-d3d074ee7ae5)

- Nous retirons les "Authenticated Users" pour que seuls les utilisateurs du groupe "Étudiants" utilisent ce GPO

![Remove user 1](https://github.com/user-attachments/assets/9e7ebe3a-5597-4442-a7c2-c91b994b40e7)

![Remove user 2](https://github.com/user-attachments/assets/78d9df80-a624-48e3-904f-dade01ec9555)


- Nous pouvons vérifier que seul le groupe "Étudiants" ait accès au GPO "Etudiants Policy"

![Vérification du remove ](https://github.com/user-attachments/assets/7ae89626-0151-45ef-9028-0aca30a96da6)


## Question 

##### À quoi correspond l'acronyme "fsmo" dans le cadre de ce cours ? 
L'acronyme "fsmo" correspond à "Flexible Single Master Operation". C'est un modèle d'Active Directory qui va nous permettre de garantir que le domaine puisse assurer sa fonction première (L'authentification et les autorisations accordés aux utilisateurs) sans interruption. 

##### Qu'est ce qu'une GPO ? À quoi ça sert ? 
L'acronyme GPO correspond à "Group Policy Objects". Un GPO correspond à un ensemble de paramètres qui sont communs pour un groupe d'utilisateurs auquel le GPO a été attribué
Un GPO permet d'attribuer certains rôles (NTP, Connexion RDP) ou de configurer certaines règles obligatoires (dans la cadre de ce labo, de matcher des conditions sur la complexité d'un mot de passe)

##### Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group ? Quels sont les scopes possible d'un Security Group et à quoi correspond chaque scope ? 
- Security Group : permet de donner des permissions d'accès aux ressources partagées pour les utilisateurs d'un groupe
- Distribution Group : permet de créer une liste de distribution de mail 

Les 3 scopes pour un Security Group : 
- Domain Local : groupe utilisable seulement dans le Domain dans lequel il a été créé
- Global : groupe utilisable seulement dans l'Active Directory dans lequel il a été créé 
- Universal : groupe utilisable dans tout le Forest de l'Active Directory