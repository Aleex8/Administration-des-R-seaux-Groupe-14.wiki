## Les légères modifications apportées par les professeurs depuis le TP01
#### Changement de l'interface des machines virtuelles proxmox : 
1. L'interface attachée au bridge LAN est désormais attachée au bridge mgmt. Cela permet d'avoir une interface physique dédié au management du proxmox et donc augmente la sécurité
2. Une nouvelle interface attachée au bridge LAN est apparue 
3. Une des interfaces à désormais un MTU de 9.000

## Préparation du réseau
#### Création des nouveaux Linux Bridge
##### Premier Bridge : SAN 
- Attribution des adresses IP 10.250.14.14 et 10.250.14.214
- Liaison avec l'interface physique connectée au réseau SAN 
- MTU de 9.000
##### Deuxième Bridge : MIGRATION
- Attribution des adresses IP 10.250.14.14 et 10.250.14.214
- Liaison avec l'interface connectée au réseau MIG
##### Troisième Bridge
- Aucune attribution d'adresse IP 
- Activation des VLANs
- Liaison avec l'interface physique connectée au réseau LAN 
#### Visualisation de la configuration du réseau 
=> montrer un screen du réseau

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
