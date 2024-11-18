##### Étudiants ayant participé au laboratoire 3 : 
- Lucien Vervaeren 
- Alexandre Brugger 
- Guillaume Delferiere

## Prérequis 
Comme énoncé dans le document donné afin de réaliser le laboratoire 3, nous allons modifier le stockage en créant un nouvel espace de stockage de type Directory dans l'hyperviseur et dans le Datacenter. 

## Installation de Windows
- Installation de Windows Server 2022 sur deux VMs qui seront notre serveur et notre client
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
