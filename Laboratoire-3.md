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


## Installation de Windows
##### Téléchargement de l'image Windows Server 2022 et de virtio sur nos hyperviseurs qui nous servirons à créer nos VMs

- Téléchargement du fichier ISO 

![Téléchargement du fichier ISO](https://github.com/user-attachments/assets/7af1a4e6-0ce5-4f6a-9cd2-4191bda7bff3)

![pop up téléchargement ISO ](https://github.com/user-attachments/assets/9285d4c2-9017-43b2-ae79-472c303a49f4)

- Téléchargement du matériel virtuel virtio qui possède des drivers que nous aurons besoins

![Téléchargement virtio](https://github.com/user-attachments/assets/ae66fbe5-b7ef-4dc8-be1b-4ed5f33f8fd0)

Installation de Windows Server 2022 sur deux VMs qui seront notre serveur et notre client.

##### Création de la machine virtuelle sous Windows 
- Configuration des paramètres généraux de la machine virtuelle
<img width="642" alt="Création de la machine virtuelle" src="https://github.com/user-attachments/assets/8a2806de-52d2-4034-b802-14130a2577f8">

- Configuration des paramètres du système d'exploitation de la machine virtuelle
<img width="641" alt="création OS machine virtuelle " src="https://github.com/user-attachments/assets/4b0a20ce-5921-441e-aa3c-b0757d72681c">

- Configuration des paramètres "Système" de la machine virtuelle

- Configuration des paramètres des disques de la machine virtuelle 

- Configuration des paramètres du processeur de la machine virtuelle 

- Configuration des paramètres de la mémoire de la machine virtuelle 

- Configuration des paramètres réseau de la machine virtuelle 

- (à voir si on a installé le firewall, on l'utilise pour séparer nos VLANs sinon on utilise notre routeur Linux)

## Configuration du domaine 
##### Configuration de notre Domain Controller sur notre première VM
- Changement du nom du serveur 
- Configuration du fuseau horaire
- Configuration du serveur avec un adressage IP statique
- Configuration des rôles que le serveur va avoir : Active Directory Domain Service, DNS, DHCP, File Sharing
- Promotion du serveur en tant que Domain Contrôler en donnant un nom de domaine dans le Top Level Domain ".lab"
- Vérification de l'installation ("dcdiag" et "dcdiag/test:DNS") 

## Gestion de l'AD avec la console ADUC
##### Ouverture de la console "Active Directory Users and Computer"
- Cette console va gérer les objets de l'Active Directory (utilisateurs, groupes utilisateurs et machines)
##### Création des "Organizational Units"
- Ces "OU" nous servirons de répertoires d'objet ayant une structure hiérarchique
- Création d'une nouvelle "OU" : Utilisateurs
- Création d'une nouvelle "OU" : Groupes
- Création d'une nouvelle "OU" : Ordinateurs
##### Création d'un utilisateur dans "Utilisateurs"
- Création de l'utilisateur "Groupe14" 
##### Création d'un groupe dans "Groupe"
- Création d'un groupe "Étudiant"
##### Ajout d'un utilisateur au groupe 
- Ajout de l'utilisateur "Groupe14" au groupe "Étudiant"
##### Sur le poste client sous Windows 
- Configuration du serveur AD en serveur DNS 
- Jointure du domaine créé précédemment (on retrouve notre machine dans la console ADUC du serveur qu'on déplace dans l'OU "Ordinateurs"
- Vérification de la connexion sur le poste client du compte utilisateur "Groupe14"

## Gestion de domaine
