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
##### Récupération des informations pour joindre le cluster 
##### Utilisation des informations récupérées au point précédent pour joindre le cluster depuis le second hyperviseur
##### Configuration du cluster pour utiliser le réseau MIGRATION quand le cluster migre des machines

## Configuration du SAN
##### Création d'un nouvel espace de stockage iSCSI
- Adresse IP du portail : 10.250.1.1
- Vérification que Nodes est bien mis sur "All (no restrictions)"
- Choix de la Target correspondant à notre groupe 
##### Création d'un nouveau LVM au niveau du datacenter
- Choix du disque iSCI comme stockage de base
- Choix du volume de base portant le numéro de notre groupe (14)
- Option shared cochée
- Vérification que Nodes est bien mis sur "All (no restrictions)"

## Validation
##### Migration des machines virtuelles pour les répartir entre nos hyperviseurs
##### Vérification de l'inter-communication 
- Vérification de la communication entre nos deux machines via un ping 
- Déplacement de l'interface entre nos deux machines vers le nouveau Linux Bridge LAN
- Migration d'une de nos deux machines vers le nouvel hyperviseur (nouveau LVM comme espace de stockage de destination)
- Vérification de la communication entre nos deux machines via un ping 
