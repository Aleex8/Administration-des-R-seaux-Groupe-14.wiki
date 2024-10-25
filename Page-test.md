12. Configuration de la vm101
- la configuration est la même que la configuration de la vm100 mais diffère sur quelques points quand même : 
- L'adresse IP de la VM101 est 192.168.2.2
- L'adresse IP de la passerelle par défaut est 192.168.2.1 
- Le nom du système est vm1

13. Configuration de la vm102
- La configuration est la même que la configuration de la vm100 mais diffère quand même sur quelques points : 
- L'adresse IP de la VM102 est 192.168.2.2 => 
- L'adresse IP de la passerelle par défaut est 192.168.1.1
- Le nom du système est vm2
- Nous ajoutons une carte réseaux afin de se connecter au Linux Bridge vmbr1

![Ajout carte réseau vm3 vmbr1](https://github.com/user-attachments/assets/891371bf-c0bc-484d-9115-c77b0eaa3ff8)

- Nous ajoutons une autre carte réseau afin de se connecter au Linux Bridge vmbr2


# Explication du schéma 

Notre infrastructure est composé d'un hyperviseur (HYP-01) lié par un routeur vers l'extérieur. Pour parvenir de l'extérieur à notre hyperviseur, il faut passer par un Firewall, mais pour l'éviter il est possible, pour l'instant nous passons par un Jump, cela permet d'éviter les restrictions du Firewall.
Dans notre hyperviseur, nous avons créer la VM102, qui est lié vers l'extérieur, ainsi que les VM100 et VM101, qui sont chacune liée à la VM102, qui fait office de routeur pour accéder à Internet.



