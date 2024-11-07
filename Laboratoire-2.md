#### Étudiants du Groupe 14 ayants participés au Laboratoire 1 : 
- Delferiere Guillaume
- Vervaeren Lucien
- Brugger Alexandre

***

## Les légères modifications apportées par les professeurs depuis le TP01 d'après le document donné sur le laboratoire 2
#### Changement de l'interface des machines virtuelles proxmox : 
1. L'interface attachée au bridge LAN est désormais attachée au bridge mgmt. Cela permet d'avoir une interface physique dédié au management du proxmox et donc augmente la sécurité
2. Une nouvelle interface attachée au bridge LAN est apparue 
3. Une des interfaces à désormais un MTU de 9.000

## Préparation du réseau

#### Création des nouveaux Linux Bridge
##### Tableau contenant les informations utiles 
Afin de nous aider dans la conception des nouveau Linux Bridge, pour chacun de nos 2 hyperviseurs, nous avons fait un tableau montrant, pour chaque carte réseaux, son adresse MAC, sa dénomination sous Linux et le Bridge Linux associé à la carte réseaux : 

![Tableau Hyperviseurs drawio](https://github.com/user-attachments/assets/072d281e-2c5b-444b-aa6e-02df959add91)


##### Premier Bridge : SAN 
- Attribution des adresses IP 10.250.1.14 (hyp-stu-141) et 10.250.1.214 (hyp-stu-142)
- Liaison avec l'interface physique connectée au réseau SAN 
- MTU de 9.000

![config san hyp01](https://github.com/user-attachments/assets/f21e2928-5ab0-443f-9326-546fa72e761c)

![config san hyp02](https://github.com/user-attachments/assets/46764150-dd2e-4dae-8a2d-3e9576dcc5f7)


##### Deuxième Bridge : MIGRATION
- Attribution des adresses IP 10.250.14.14 (hyp-stu-141) et 10.250.14.214 (hyp-stu-142)
- Liaison avec l'interface connectée au réseau MIG

![config mig hyp01](https://github.com/user-attachments/assets/c0bdc166-3154-4dde-a347-ecdc93c3229d)

![config mig hyp02](https://github.com/user-attachments/assets/897fcda2-abf3-48c4-8dc7-716853a584fb)


##### Troisième Bridge : LAN
- Aucune attribution d'adresse IP 
- Activation des VLANs
- Liaison avec l'interface physique connectée au réseau LAN 

![config lan hyp01](https://github.com/user-attachments/assets/b352da0c-5a4f-4a0b-ac50-4bb5539a10ff)

![config lan hyp02](https://github.com/user-attachments/assets/244f5eae-a1e5-4bcf-9dd1-9847512f159e)

### Ne pas oublier, après chaque étape d'appliquer les modifications comme ceci : 

![applications des modifications](https://github.com/user-attachments/assets/0c304614-e206-43e6-833e-2790ec8be65a)

#### Visualisation de la configuration du réseau 

- pour le hyp-stu-141 : 

![image](https://github.com/user-attachments/assets/2b242b6e-0e16-4f3e-a5df-a2de8f0a19ac)


- pour le hyp-stu-142 : 

![image](https://github.com/user-attachments/assets/2f5fd130-49d1-42e1-bf84-b34959c1cd46)



## Création du Cluster 
##### Création du premier cluster dans le premier hyperviseur

- Nommage du cluster : cluster-14
- Choix du bridge MIGRATION pour joindre le cluster network

![configuration cluster-14 hyp01 avec migration](https://github.com/user-attachments/assets/11159da0-4d51-4e23-b729-593bfff83425)

##### Récupération des informations pour joindre le cluster 

![récuperer les informations cluster](https://github.com/user-attachments/assets/99f61b78-a13c-4030-8c12-bef2e6a77ddb)

![copie informations pour joindre le cluster](https://github.com/user-attachments/assets/5fdd3e3e-1034-425f-a675-52aa921324c1)


##### Utilisation des informations récupérées au point précédent pour joindre le cluster depuis le second hyperviseur
- accéder à l'interface pour rejoindre un cluster depuis l'hyp-stu-142

![hyp02_rejoindre_cluster](https://github.com/user-attachments/assets/b8895ed2-4165-46b6-b012-764407f85c40)

- Coller les informations dans les cadres soulignés en rouge, ensuite introduire le mot de passe de connexion à l'hyp-stu-141 et choisir le bridge "migration" de l'hyp-stu-142 dans les encadrés verts

![rejoindre_cluster_avec_hyp_02](https://github.com/user-attachments/assets/ee5b590c-0d5a-49d6-8e8c-e05429139a79)

- On peut voir via l'affichage que l'hyp-stu-142 a réussi à rejoindre le cluster

![rejoindre_cluster_ok](https://github.com/user-attachments/assets/7e056a3f-bc44-4386-95fd-45f31a0c0a0d)


##### Configuration du cluster pour utiliser le réseau MIGRATION quand le cluster migre des machines

![réseau migration](https://github.com/user-attachments/assets/5adbf95d-0da5-44c8-9a9b-70116362b2c8)


## Configuration du SAN
##### Création d'un nouvel espace de stockage iSCSI
- Adresse IP du portail : 10.250.1.1
- Vérification que l'option "Noeuds" est bien mis sur "Tous (sans restrictions)"
- Choix de l'option "Cible" correspondant à notre groupe 
<img width="1170" alt="config stockage ISCSI" src="https://github.com/user-attachments/assets/8db77670-944e-497c-acd9-f2d496a20694">


##### Création d'un nouveau LVM au niveau du datacenter
- Choix du disque iSCI comme stockage de base
- Choix du volume de base portant le numéro de notre groupe (14)
- Option "partagé" cochée 
- Vérification que l'option "Noeuds" est bien mis sur "Tous (sans restrictions)"
<img width="1186" alt="config LVM" src="https://github.com/user-attachments/assets/5c54de4c-55eb-4de2-8f8f-9adec966df8e">


#### Tableau de stockage du Cluster
<img width="915" alt="tableau stockage" src="https://github.com/user-attachments/assets/8f39a878-dd07-4246-b0ad-bb07fa811b1f">


## Validation
##### Migration des machines virtuelles pour les répartir entre nos hyperviseurs
##### Vérification de l'inter-communication 
- Vérification de la communication entre nos deux machines via un ping 
- Déplacement de l'interface entre nos deux machines vers le nouveau Linux Bridge LAN

![migration lan show](https://github.com/user-attachments/assets/7f7f8081-7bbd-4199-81c2-1584a3d5f65d)

![Screen bridge lan migration vm](https://github.com/user-attachments/assets/2caeacd6-d04b-4695-bd55-705d83db8df2)

Voici comment la carte réseau net0 de chaque vm devraient être configurées (MAC adresses différentes bien évidemment)


- Migration d'une de nos deux machines vers le nouvel hyperviseur (nouveau LVM comme espace de stockage de destination)
<img width="532" alt="Screenshot 2024-11-06 at 14 44 51" src="https://github.com/user-attachments/assets/2fd5342d-539a-457b-96a3-d899b7553e32">

Dans le cas de notre photo, c'est un screen montrant comment migrer la VM 101 vers notre hyperviseur `hyp-stu-142` mais noous avions déjà migrer notre VM 100 vers notre hyperviseur `hyp-stu-142`. Voici un screen verifiant que notre VM 100 a bine migrer vers notre hyperviseur `hyp-stu-142`.

<img width="269" alt="confirmation migration" src="https://github.com/user-attachments/assets/3b8a7f74-1297-479f-a7ef-f2a8c8d0426c">


- Vérification de la communication entre nos deux machines via un ping [VM100 (HYP-STU-142) vers VM102 (HYP-STU-141)]
![image](https://github.com/user-attachments/assets/98bfd1c8-1f16-4db3-a7c3-a8adb71e8266)
