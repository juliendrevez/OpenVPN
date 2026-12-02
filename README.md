# 🛡️  Déploiement OpenVPN (LPF Clinique)

Ce document présente le compte rendu détaillé de la mise en place et de la validation d'un accès distant sécurisé **OpenVPN (Remote Access)** sur le pare-feu **pfSense** de la clinique LPFH. L'objectif est de permettre au développeur SLAM d'accéder de manière chiffrée et cloisonnée au serveur applicatif LAMP/FTP interne.

---

## 📋 Synthèse de la recette

| Indicateur | Valeur |
| :--- | :--- |
| **Tests réalisés** | 7 |
| **Tests conformes** | 7 |
| **Tests non conformes** | 0 |
| **Décision finale** | ✅ **RECETTE ACCEPTÉE** |

---

## 🛠️ Détail des étapes et validations

### 1. Import de l'Autorité de Certification (CA)
Avant de pouvoir générer des certificats pour le serveur VPN et les utilisateurs, il est nécessaire d'importer l'autorité de certification existante de la clinique dans pfSense afin d'établir la chaîne de confiance.

* **Action réalisée :** Import du certificat et de la clé privée de l'autorité `CA-Clinique` via le menu `System > Cert Manager > Authorities`.
* **Résultat obtenu :** L'autorité `CA-Clinique` est bien enregistrée avec sa clé privée et prête à signer les futurs certificats OpenVPN.

<img width="1185" height="672" alt="image" src="https://github.com/user-attachments/assets/177c69ff-5b87-4d6c-b6fb-ca094afe190b" />

---

### 2. Création du certificat serveur OpenVPN
Pour chiffrer le tunnel VPN et authentifier le serveur auprès des clients, un certificat serveur dédié doit être généré et signé par l'autorité précédemment importée.

* **Action réalisée :** Génération du certificat `Certificat-OpenVPN` (`CN=Clinique-LPFH, C=FR`) signé par `CA-Clinique` dans `System > Certificates > Certificates`.
* **Résultat obtenu :** Le certificat serveur est créé, valide et sélectionnable dans la configuration du service OpenVPN.

<img width="1162" height="567" alt="image" src="https://github.com/user-attachments/assets/94bb7cc4-ada0-4a00-bf9f-84539ac9d625" />

---

### 3. Création du compte utilisateur développeur et de son certificat client
Afin de respecter le principe du moindre privilège, un compte nominatif sans droits d'administration est créé pour le développeur, accompagné de son propre certificat client.

* **Action réalisée :** Création de l'utilisateur `enzo.draux` dans `System > User Manager > Users` (non membre du groupe `admins`) avec génération simultanée de son certificat client lié à `CA-Clinique`.
* **Résultat obtenu :** Le compte `enzo.draux` est actif, restreint aux droits standard et dispose de ses identifiants et certificats pour s'authentifier.

<img width="1212" height="332" alt="image" src="https://github.com/user-attachments/assets/098f50dc-35d4-49f2-ac18-2315f9b31e6a" />

---

### 4. Configuration du serveur OpenVPN (Remote Access)
C'est l'étape centrale qui définit les paramètres réseau, le protocole et le mode d'authentification du tunnel VPN.

* **Action réalisée :** Configuration du serveur dans `VPN > OpenVPN > Servers` avec les paramètres suivants :
  * **Interface / Protocole / Port :** `WAN` / `UDP4` / `1194`
  * **Mode d'authentification :** `SSL/TLS + User Auth` (double sécurité : certificat + identifiants)
  * **Réseau tunnel (IPv4 Tunnel Network) :** `10.7.0.0/24`
  * **Réseau(x) local(aux) poussé(s) :** `192.168.20.0/24` (et `192.168.250.0/24` si utilisé)
* **Résultat obtenu :** Le service OpenVPN est démarré et opérationnel sur l'interface WAN (UDP/1194).

<img width="1232" height="585" alt="image" src="https://github.com/user-attachments/assets/5e43e438-0994-4c9d-a623-868ed9b29c26" />

---

### 5. Installation du paquet d'export client (`openvpn-client-export`)
Pour faciliter le déploiement de la configuration VPN sur le poste macOS du développeur (via le client **Viscosity**), il est nécessaire d'ajouter l'utilitaire d'exportation directement dans pfSense.

* **Action réalisée :** Recherche et installation du paquet `openvpn-client-export` via `System > Package Manager > Available Packages`.
* **Résultat obtenu :** Le paquet s'est installé sans erreur et l'onglet `Client Export` est désormais disponible dans `VPN > OpenVPN`.

<img width="1230" height="451" alt="image" src="https://github.com/user-attachments/assets/1dd0e4ad-f279-4247-a973-0b6fcbad86e5" />

<img width="780" height="572" alt="image" src="https://github.com/user-attachments/assets/5a0c0aba-f70e-4067-a2c3-2e87799736cb" />


---

### 6. Ouverture du flux VPN entrant sur l'interface WAN
Par défaut, pfSense bloque tout trafic entrant sur l'interface WAN. Il faut donc autoriser explicitement les connexions externes destinées au serveur OpenVPN.

* **Action réalisée :** Création d'une règle de filtrage dans `Firewall > Rules > WAN` autorisant le trafic entrant **IPv4 UDP** sur le port **1194** à destination de `WAN address`.
* **Résultat obtenu :** La règle *Pass* est active et permet l'établissement du tunnel VPN depuis Internet.

<img width="1167" height="320" alt="image" src="https://github.com/user-attachments/assets/a36fcd26-15b8-46b1-9c79-90102bafc0ec" />

---

### 7. Filtrage et cloisonnement des flux sur l'interface OpenVPN
Une fois le tunnel monté, le client se voit attribuer une IP dans le sous-réseau `10.7.0.0/24`. Il convient de restreindre son accès uniquement au serveur dont il a besoin, tout en bloquant l'accès aux autres VLANs de la clinique.

* **Action réalisée :** Création d'une règle dans `Firewall > Rules > OpenVPN` autorisant uniquement le protocole **IPv4 TCP** depuis la source `10.7.0.0/24` vers l'hôte unique `192.168.20.27` (serveur LAMP/FTP).
* **Résultat obtenu :** Le développeur accède au serveur LAMP/FTP via le VPN, tandis que le reste du réseau interne demeure isolé.

<img width="1198" height="258" alt="image" src="https://github.com/user-attachments/assets/7a038b1c-6050-4b3f-9c40-d48731790246" />

---
L'utilisateur n'a plus qu'à récupérer son agent (profil client) à installer et à se connecter pour accéder au service.
