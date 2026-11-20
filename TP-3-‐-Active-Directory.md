**Administration réseau · Groupe 7 · Manipulations réalisées les 18–19 novembre 2026**

## 1. Objectif et environnement

L’objectif est de déployer un domaine Active Directory, d’y joindre une machine d’un autre sous-réseau et de centraliser les paramètres par GPO. Le domaine choisi est **groupeseven.lab**, avec le nom NetBIOS **GROUPESEVEN**.

Deux VM ont été installées avec **Windows Server 2025 Standard Evaluation — Desktop Experience**, conformément au sujet : l’une assure les services du domaine et l’autre sert de poste client.

| Paramètre | Contrôleur de domaine | Poste client |
| --- | --- | --- |
| VM et hyperviseur | 102 sur hyps0701 | 103 sur hyps0702 |
| Nom Windows | SRV-DC01 | Poste client du domaine |
| Ressources | 4 vCPU, 4 Go RAM, disque de 50 Go | 4 vCPU, 4 Go RAM, disque de 50 Go |
| Bridge Proxmox | vmnets | vmnets |
| Tag VLAN | 30 | 40 |
| Sous-réseau | 10.3.0.0/24 | 10.4.0.0/24 |
| IPv4 fixe | 10.3.0.10 | 10.4.0.10 |
| Masque | 255.255.255.0 | 255.255.255.0 |
| Passerelle | 10.3.0.1 | 10.4.0.1 |
| DNS préféré | 10.3.0.10 | 10.3.0.10 |

**pfSense** assure le routage. Les tags VLAN séparent les deux réseaux malgré leur utilisation du même bridge Proxmox.

<details>
<summary>Captures — Matériel des deux VM et tags VLAN (2)</summary>

![Capture 1 — VM 102 : disque système sur lvm07 et carte réseau sur vmnets avec le tag VLAN 30.](https://github.com/user-attachments/assets/b11ffdc0-7c23-4b18-9a7f-48e259fa4175)

*Capture 1 — VM 102 : disque système sur lvm07 et carte réseau sur vmnets avec le tag VLAN 30.*

![Capture 2 — VM 103 : disque système sur lvm07 et tag VLAN 40 sur le même bridge vmnets.](https://github.com/user-attachments/assets/58be9a31-1ee3-4957-af46-06c1dfb8729f)

*Capture 2 — VM 103 : disque système sur lvm07 et tag VLAN 40 sur le même bridge vmnets.*

</details>

## 2. Stockage et installation de Windows

La préparation a consisté à remplacer l’ancien stockage ZFS local par des stockages de type répertoire, **iso-hyps0701** et **iso-hyps0702**, destinés aux images ISO. Les ISO Windows et VirtIO y ont été déposés.

Lors d’une première installation, le choix de **Server Core** a conduit à l’écran SConfig, sans bureau complet. Windows a été réinstallé dans la même VM en sélectionnant **Desktop Experience**, afin de suivre le laboratoire avec Server Manager et les consoles graphiques.

Les deux ISO ont été montés dans des lecteurs CD/DVD distincts. Au moment de choisir le disque, Windows ne reconnaissait pas le contrôleur VirtIO SCSI. Le pilote a été chargé avec **Load Driver**, dans le répertoire **vioscsi → 2k25 → amd64** de l’ISO VirtIO. Les outils invités VirtIO ont également été installés dans Windows.

Une autre difficulté est apparue pendant l’installation : les VM se sont retrouvées dans l’état **running (io-error)**. Leurs disques Windows de 50 Go avaient été créés sur les stockages ISO locaux, dont la capacité physique était insuffisante. Ils ont été déplacés sur **lvm07**, qui disposait d’espace, puis Windows a été réinstallé. Les disques EFI et TPM étaient déjà sur lvm07. Les copies sources sont restées visibles comme disques inutilisés pendant la vérification.

<details>
<summary>Capture — Choix de l’édition avec interface graphique</summary>

![Capture 3 — Sélection de Windows Server 2025 Standard Evaluation avec Desktop Experience.](https://github.com/user-attachments/assets/c7a57e3f-6e6b-4efc-b4db-a822cbbb4999)

*Capture 3 — Sélection de Windows Server 2025 Standard Evaluation avec Desktop Experience.*

</details>

## 3. Configuration des VLAN et du routage

Dans pfSense, les VLAN **30 — SERVEURS** et **40 — CLIENTS** ont été créés sur l’interface parente **vtnet2**, puis assignés initialement à **OPT3** et **OPT4**. Les interfaces ont été activées en IPv4 statique avec **10.3.0.1/24** et **10.4.0.1/24**, sans passerelle amont. Les options de blocage des réseaux privés et bogon ont été laissées décochées sur ces interfaces internes.

Les cartes réseau Proxmox des VM utilisent **vmnets**, avec le tag **30** pour le serveur et **40** pour le client. Les adresses fixes et les passerelles ont ensuite été saisies dans les paramètres réseau Windows.

Trois règles pfSense ont été ajoutées pour les communications du TP :

| Interface d’entrée | Source | Destination | Autorisation |
| --- | --- | --- | --- |
| CLIENTS | 10.4.0.0/24 | 10.3.0.0/24 | IPv4, tous protocoles |
| SERVEURS | 10.3.0.10 | 10.4.0.10 | TCP, port destination 3389 |
| SERVEURS | 10.3.0.10 | 10.3.0.1 | UDP, port destination 123 |

La première règle permet les connexions du client vers les services du domaine. Les deux autres servent au test RDP depuis le serveur et à sa synchronisation NTP avec pfSense. Les réponses aux connexions autorisées sont prises en charge par le suivi d’état du pare-feu.

<details>
<summary>Captures — Interfaces VLAN et règle de communication pfSense (2)</summary>

![Capture 4 — Affectation des VLAN 30 et 40 à OPT3 et OPT4 sur vtnet2, avant leur renommage.](https://github.com/user-attachments/assets/4555ef94-3a55-4bd8-b1b2-b68b389da33f)

*Capture 4 — Affectation des VLAN 30 et 40 à OPT3 et OPT4 sur vtnet2, avant leur renommage.*

![Capture 5 — Règle active autorisant le réseau CLIENTS à joindre le réseau SERVEURS.](https://github.com/user-attachments/assets/81ad93ad-a2aa-4496-b50c-b0e30a82a996)

*Capture 5 — Règle active autorisant le réseau CLIENTS à joindre le réseau SERVEURS.*

</details>

## 4. Création du domaine et des objets AD

Le serveur a été renommé **SRV-DC01** et son fuseau réglé sur **Brussels, Copenhagen, Madrid, Paris**, avec changement automatique d’heure saisonnière. Les rôles **Active Directory Domain Services**, **DNS Server**, **DHCP Server** et **File Server**, ainsi que leurs outils de gestion, ont été installés depuis **Manage → Add Roles and Features**.

L’assistant de promotion a ensuite été lancé avec **Add a new forest** et le nom **groupeseven.lab**. Les niveaux fonctionnels de forêt et de domaine ont été conservés sur **Windows Server 2025**, avec **DNS Server** et **Global Catalog** activés. Un mot de passe DSRM a été défini pour la restauration de l’annuaire. L’avertissement de délégation DNS, lié à l’absence de zone parente, n’était pas bloquant pour ce nouveau domaine de laboratoire.

Les chemins par défaut ont été conservés pour la base et les journaux AD (**C:\Windows\NTDS**) et pour **SYSVOL** (**C:\Windows\SYSVOL**). Après validation des prérequis, la promotion s’est terminée par un redémarrage.

Dans **Active Directory Users and Computers**, trois OU ont été créées : **OU-Users**, **OU-Groups** et **OU-Computers**. Ces noms ont été retenus après un conflit rencontré avec le nom users. Le compte **gregory** a été créé dans OU-Users et ajouté au groupe **Students**, de type **Security** et de portée **Global**, dans OU-Groups.

Le client a rejoint **groupeseven.lab** en utilisant les identifiants administrateur du domaine. Les GPO du poste sont liées à **OU-Computers** : le compte ordinateur doit se trouver dans cette OU plutôt que dans le conteneur **Computers**. L’application de la préférence RDP a ensuite été confirmée sur le poste. Le changement de mot de passe à la première connexion ayant bloqué, un nouveau mot de passe utilisateur a été défini depuis ADUC en retirant cette obligation pour débloquer la connexion.

<details>
<summary>Captures — Rôles, promotion AD, unités d’organisation et groupe Students (4)</summary>

![Capture 6 — Récapitulatif des rôles sélectionnés : AD DS, DHCP, DNS et File Server.](https://github.com/user-attachments/assets/fc975145-f073-4831-afae-d0559e211995)

*Capture 6 — Récapitulatif des rôles sélectionnés : AD DS, DHCP, DNS et File Server.*

![Capture 7 — Prérequis de promotion validés ; le seul avertissement concerne la délégation DNS.](https://github.com/user-attachments/assets/2a28485f-d9b0-4f33-9b74-9e4a1d28c36b)

*Capture 7 — Prérequis de promotion validés ; le seul avertissement concerne la délégation DNS.*

![Capture 8 — OU-Users, OU-Groups et OU-Computers dans le domaine groupeseven.lab. La vue est prise avant le déplacement du client.](https://github.com/user-attachments/assets/24003502-5d5c-458b-a31f-445ffdf1ebfb)

*Capture 8 — OU-Users, OU-Groups et OU-Computers dans le domaine groupeseven.lab. La vue est prise avant le déplacement du client.*

![Capture 9 — Groupe Students : portée Global et type Security.](https://github.com/user-attachments/assets/b3442183-6e05-4df0-ac3e-a19ddaee65f4)

*Capture 9 — Groupe Students : portée Global et type Security.*

</details>

## 5. Stratégies de groupe

### 5.1 Mots de passe

La GPO **Politique-MotsDePasse** a été liée à la racine du domaine. Dans **Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy**, la complexité a été activée et la longueur minimale fixée à **12 caractères**.

Cette configuration concerne les futurs changements de mot de passe ; elle ne remplace pas automatiquement les mots de passe existants. La stratégie a été configurée, mais sa valeur effective au niveau du domaine n’a pas été contrôlée par une commande dédiée.

<details>
<summary>Capture — Éditeur de la politique de mots de passe</summary>

![Capture 10 — Emplacement des paramètres Password Policy dans la GPO Politique-MotsDePasse. Les valeurs ne sont pas affichées dans cette vue.](https://github.com/user-attachments/assets/88764ba4-43dc-4a5a-8af3-29441e0ece7f)

*Capture 10 — Emplacement des paramètres Password Policy dans la GPO Politique-MotsDePasse. Les valeurs ne sont pas affichées dans cette vue.*

</details>

### 5.2 Accès RDP pour Students

La GPO **RDP-Students**, liée à **OU-Computers**, active le paramètre **Allow users to connect remotely by using Remote Desktop Services**, dans **Computer Configuration → Policies → Administrative Templates → Windows Components → Remote Desktop Services → Remote Desktop Session Host → Connections**.

Dans **Computer Configuration → Preferences → Control Panel Settings → Local Users and Groups**, une préférence **Local Group**, action **Update**, ajoute **GROUPESEVEN\Students** au groupe intégré **Remote Desktop Users**. Les options supprimant tous les membres existants sont restées décochées.

Les règles entrantes prédéfinies **Remote Desktop — User Mode TCP-In et UDP-In** ont également été autorisées dans **Windows Defender Firewall with Advanced Security**. La préférence a été corrigée après un passage dans **User Configuration** et l’ouverture initiale de **New Local User** ; le paramètre attendu est **New Local Group**, dans **Computer Configuration**.

Après actualisation sur le client, la commande suivante a confirmé l’appartenance :

```cmd
gpupdate /force
net localgroup "Remote Desktop Users"
```

Le résultat contient **GROUPESEVEN\Students**. Une session RDP vers **10.4.0.10** a été ouverte depuis le serveur. Son identité exacte n’a pas été contrôlée séparément.

![Capture 11 — Vérification sur le client : GROUPESEVEN\Students figure dans Remote Desktop Users.](https://github.com/user-attachments/assets/daa96a74-05f8-4910-8f10-4622d3cecfc5)

*Capture 11 — Vérification sur le client : GROUPESEVEN\Students figure dans Remote Desktop Users.*

<details>
<summary>Capture — Connexion RDP ouverte sur le poste client</summary>

![Capture 12 — Session RDP ouverte vers 10.4.0.10 ; la barre supérieure indique la machine cible.](https://github.com/user-attachments/assets/64d4128c-67e9-4555-b7a2-01437f895282)

*Capture 12 — Session RDP ouverte vers 10.4.0.10 ; la barre supérieure indique la machine cible.*

</details>

### 5.3 Synchronisation horaire

La GPO **Synchronisation-Heure**, liée à **OU-Computers**, active le client NTP Windows et utilise le type **NT5DS** pour suivre la hiérarchie horaire du domaine. La GPO **NTP-Serveur**, liée à **Domain Controllers**, active également le client NTP, avec le type **NTP** et la source **10.3.0.1,0x8**.

Ces paramètres sont dans **Computer Configuration → Policies → Administrative Templates → System → Windows Time Service → Time Providers**. pfSense possédait une source externe **Active Peer** ; son service NTP était activé et la règle UDP/123 autorise le serveur à l’interroger.

Après application des GPO et redémarrage du service Windows Time, les contrôles ont été réalisés avec :

```cmd
w32tm /resync /rediscover
w32tm /query /status
```

Le serveur est synchronisé sur **10.3.0.1**, au **stratum 3**. Le client utilise **SRV-DC01.groupeseven.lab**, au **stratum 4**, avec une resynchronisation réussie et aucun avertissement. Avec NT5DS, le client suit la hiérarchie du domaine ; le champ NtpServer n’est pas utilisé pour lui imposer un serveur externe. La chaîne validée est **source externe → pfSense → SRV-DC01 → client**.

<details>
<summary>Captures — Source NTP pfSense et synchronisation du contrôleur de domaine (2)</summary>

![Capture 13 — pfSense synchronisé sur un serveur externe marqué Active Peer.](https://github.com/user-attachments/assets/6c54b2df-6458-4004-b938-226cda400d22)

*Capture 13 — pfSense synchronisé sur un serveur externe marqué Active Peer.*

![Capture 14 — État NTP de SRV-DC01 : source 10.3.0.1, stratum 3 et dernière synchronisation réussie.](https://github.com/user-attachments/assets/409b6282-3a1b-4f27-85a9-6993b8ab48b2)

*Capture 14 — État NTP de SRV-DC01 : source 10.3.0.1, stratum 3 et dernière synchronisation réussie.*

</details>

![Capture 15 — État NTP du client : source SRV-DC01.groupeseven.lab, stratum 4 et aucun avertissement.](https://github.com/user-attachments/assets/e3f7e128-d48a-4576-9e42-81da71589363)

*Capture 15 — État NTP du client : source SRV-DC01.groupeseven.lab, stratum 4 et aucun avertissement.*

## 6. Diagnostics et résultats

Pour vérifier la découverte du contrôleur de domaine depuis le client, la requête suivante a été utilisée :

```cmd
nslookup -type=SRV _ldap._tcp.dc._msdcs.groupeseven.lab 10.3.0.10
```

Elle renvoie **srv-dc01.groupeseven.lab**, son adresse **10.3.0.10** et le port LDAP **389**. Les premières tentatives comportaient notamment des erreurs de saisie dans **_msdcs** ou **.lab**.

Le diagnostic a aussi utilisé la table ARP pfSense, qui associait chaque VM à la bonne interface, puis une capture sur **SERVEURS (vtnet2.30)** avec le port **53**. Cette capture montrait les requêtes du client et les réponses DNS du serveur. Elle a permis de distinguer les problèmes de communication des erreurs de nom demandé.

![Capture 16 — Réponse SRV obtenue depuis le client : contrôleur SRV-DC01, adresse 10.3.0.10, port LDAP 389.](https://github.com/user-attachments/assets/44638766-1d58-4a24-aa2a-4226d11200c8)

*Capture 16 — Réponse SRV obtenue depuis le client : contrôleur SRV-DC01, adresse 10.3.0.10, port LDAP 389.*

<details>
<summary>Captures de diagnostic — Table ARP et échanges DNS (2)</summary>

![Capture 17 — Table ARP pfSense : 10.3.0.10 sur SERVEURS et 10.4.0.10 sur CLIENTS avec les MAC des deux VM.](https://github.com/user-attachments/assets/4e164cc3-e46f-4b43-8048-99139b70819e)

*Capture 17 — Table ARP pfSense : 10.3.0.10 sur SERVEURS et 10.4.0.10 sur CLIENTS avec les MAC des deux VM.*

![Capture 18 — Capture DNS sur SERVEURS : les requêtes de 10.4.0.10 reçoivent des réponses de 10.3.0.10 sur le port 53.](https://github.com/user-attachments/assets/8b6e39ee-5b2b-4b02-923f-2b5380fd6aa5)

*Capture 18 — Capture DNS sur SERVEURS : les requêtes de 10.4.0.10 reçoivent des réponses de 10.3.0.10 sur le port 53.*

</details>

Les tests **dcdiag** ont été lancés. Plusieurs tests visibles réussissaient, mais un échec **SystemLog** n’a pas été analysé jusqu’au bout. Le résultat complet de **dcdiag /test:DNS** reste également à confirmer. La découverte DNS, la jonction, les stratégies appliquées, RDP et NTP disposent en revanche de résultats observés.

Les rôles **DHCP** et **File Server** sont installés. Aucune étendue DHCP, aucun relais DHCP et aucun partage de fichiers n’ont été créés ou testés durant ces manipulations : le rapport ne présente donc pas ces services comme entièrement opérationnels.

## 7. Réponses aux questions du laboratoire

### 1. Que signifie FSMO ?

**FSMO** signifie *Flexible Single Master Operations*. Ces rôles confient certaines opérations sensibles à un seul contrôleur de domaine afin d’éviter les conflits.

| Portée | Rôle | Fonction |
| --- | --- | --- |
| Forêt | Maître de schéma | Modifications de la structure de l’annuaire. |
| Forêt | Maître des noms de domaine | Ajout et suppression des domaines. |
| Domaine | Maître RID | Attribution des blocs nécessaires aux SID uniques. |
| Domaine | Émulateur PDC | Mots de passe, verrouillages et référence horaire de forêt pour le domaine racine. |
| Domaine | Maître d’infrastructure | Références entre objets de domaines différents. |

Source : [Microsoft Learn — Rôles FSMO](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-fsmo-roles).

### 2. Qu’est-ce qu’une GPO ?

Une **GPO** (*Group Policy Object*) rassemble des paramètres applicables aux utilisateurs et aux ordinateurs. Liée à un site, un domaine ou une OU, elle permet une administration centralisée. Dans ce laboratoire, elle gère les mots de passe, l’accès RDP et la synchronisation de l’heure.

Source : [Microsoft Learn — Présentation des stratégies de groupe](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview).

### 3. Types et portées des groupes

Un **groupe de sécurité** permet d’attribuer des droits et autorisations d’accès. Un **groupe de distribution** sert aux listes de diffusion de messagerie et ne peut pas recevoir ces autorisations.

| Portée | Membres possibles | Utilisation des autorisations |
| --- | --- | --- |
| Globale | Comptes et groupes globaux du même domaine. | Domaine et autres domaines lui faisant confiance. |
| Locale de domaine | Comptes, groupes globaux et universels de domaines approuvés ; groupes locaux de domaine du même domaine. | Ressources du domaine du groupe uniquement. |
| Universelle | Comptes, groupes globaux et universels de la même forêt. | Toute la forêt et forêts approuvantes. |

**Students**, global et de sécurité, rassemble les comptes étudiants du domaine pour leur attribuer collectivement l’accès RDP.

Source : [Microsoft Learn — Groupes de sécurité Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups).

## 8. Bilan

Le domaine et son poste client fonctionnent dans deux VLAN distincts. La résolution DNS, la jonction au domaine, l’ajout de Students au groupe RDP et la synchronisation horaire ont été observés. Les contrôles restants concernent l’analyse complète de dcdiag et la politique de mots de passe effective ; DHCP et le partage de fichiers restent limités à l’installation de leurs rôles.
