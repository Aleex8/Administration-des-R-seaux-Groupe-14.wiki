## Configuration serveur DHCP sur AD
Restons dans le Server Manager, puis dans Tools, sélectionnez DHCP. Cela ouvre l'interface de gestion du serveur DHCP.
![Screenshot 2025-01-20 at 01 52 18](https://github.com/user-attachments/assets/2c123a23-560d-41fb-9ce5-ee91e510b455) 
1. **Créer une scope**
- Cliquez sur le serveur DHCP, puis sur IPv4.
- Faites un clic droit et sélectionnez New Scope. 
![Screenshot 2025-01-20 at 01 54 37](https://github.com/user-attachments/assets/2c27dd88-b87a-41b7-839d-c1b14cf33fbb)
![Screenshot 2025-01-20 at 01 55 11](https://github.com/user-attachments/assets/f8358827-3bb6-4345-bbd6-37c44e90c3e7) 
3. **Configurer la plage d’IP :** 
- Spécifiez la plage d’adresses IP que le serveur DHCP attribuera dans le VLAN concerné.  
![Screenshot 2025-01-20 at 01 56 16](https://github.com/user-attachments/assets/b633d5a0-57c8-49db-9bf4-ab6537a8a5f2) 
4. **Ignorer l’étape des adresses IP exclues :**
- Passez cette étape si aucune adresse IP ne doit être exclue.
5. **Configurer la durée de bail (lease duration) :**
- Par défaut, choisissez une durée raisonnable.
- Par exemple : 12 heures   
![Screenshot 2025-01-20 at 01 57 22](https://github.com/user-attachments/assets/1d760a17-a3b2-48ee-bf95-3a68da051053) 
6. **Configurer la passerelle par défaut (default gateway) :**
- Sélectionnez Yes pour configurer immédiatement la passerelle par défaut.
- Par exemple : 10.11.1.1 pour le VLAN 111.   
![Screenshot 2025-01-20 at 01 58 53](https://github.com/user-attachments/assets/d272cb3f-b44e-4a6e-8a64-5ca7ea82ff42)
![Screenshot 2025-01-20 at 01 59 03](https://github.com/user-attachments/assets/d32f6017-66df-4108-9589-8d28778bac04) 
7. **Configurer les paramètres DNS :**
- Entrez les informations DNS. Par exemple, l’adresse IP de votre serveur Domain Controller, qui joue également le rôle de serveur DNS.
- Ignorez l’étape concernant le serveur WINS.   
![Screenshot 2025-01-20 at 02 00 09](https://github.com/user-attachments/assets/c1a5013c-e827-4f46-8da5-6f9d9ceab87e) 
8. **Activer le scope :**
- Une fois la configuration terminée, activez le scope pour qu’il soit fonctionnel.



