# Rapport de TP
 
**Groupe :** 7
 
**Date :** 5 octobre 2026
 
**Contexte :** Administration réseaux - laboratoire Proxmox / pfSense

**Utilisation de l'IA générative pour la rédaction du wiki**

**Aucune IA générative n'a été utilisée pour résoudre le TP**
 
## 1. Introduction
 
Ce premier TP a pour objectif de mettre en place les premières briques de l'infrastructure réseau virtualisée du laboratoire. Le travail porte principalement sur l'installation et la configuration initiale du pare-feu pfSense, l'installation du premier hyperviseur Proxmox et la préparation du réseau destiné aux futures machines virtuelles.
 
Le laboratoire est prévu pour évoluer au fil du semestre. Les éléments liés au deuxième hyperviseur, au cluster, au SAN, à l'Active Directory et à la supervision sont donc mentionnés dans ce rapport, mais ils restent volontairement en attente pour les prochains travaux pratiques.
 
## 2. Objectifs du TP
 
Les objectifs du premier TP sont les suivants :
 
- analyser le schéma réseau fourni et identifier les différentes zones de niveau 2 ;
- installer et configurer le pare-feu pfSense du groupe ;
- configurer les interfaces WAN, management et VMNet du pare-feu ;
- créer le VLAN dédié aux machines virtuelles du groupe ;
- installer le premier hyperviseur Proxmox ;
- créer un bridge Linux VLAN-aware pour connecter les futures VM au réseau VMNet ;
- préparer le stockage et l'image ISO nécessaires au déploiement d'une première VM ;
- valider la connectivité réseau entre les différentes parties de l'infrastructure.
## 3. Schéma de l'infrastructure
 
Le schéma ci-dessous représente l'état visé de l'infrastructure du groupe, avec les adresses IP utilisées dans ce premier TP et certains éléments prévus pour la suite du labo.

 <img width="774" height="577" alt="screentp1" src="https://github.com/user-attachments/assets/31074d1f-daaa-4554-acbb-4dad183531ee" />
 
L'infrastructure est organisée autour d'un pare-feu pfSense, d'un hyperviseur Proxmox et de plusieurs zones réseau séparées. Le réseau de management permet d'administrer les équipements, tandis que le réseau VMNet est destiné aux futures machines virtuelles. Le trafic des VM est isolé à l'aide du VLAN 70.
 
## 4. Zones réseau
 
| **Zone** | **Rôle**                                             | **État dans ce TP**       |
|----------|------------------------------------------------------|---------------------------|
| stuMgm   | Réseau de management du pare-feu et de l'hyperviseur | Utilisé                   |
| stuWan   | Réseau WAN permettant la sortie vers Internet        | Utilisé                   |
| stuVmNet | Réseau destiné aux machines virtuelles               | Utilisé avec le VLAN 70   |
| stuMig   | Réseau prévu pour la migration entre hyperviseurs    | Prévu pour un prochain TP |
| stuSAN   | Réseau prévu pour le stockage partagé / SAN          | Prévu pour un prochain TP |
 
## 5. Plan d'adressage
 
| **Équipement**          | **Interface / zone**   | **Adresse IP**   | **Rôle**                                             |
|-------------------------|------------------------|------------------|------------------------------------------------------|
| Jump server             | ens18 / stuMgm         | 172.31.80.152/24 | Accès distant à l'environnement                      |
| pfSense fwns0701        | WAN / stuWan           | 172.31.90.7/24   | Accès WAN du pare-feu                                |
| pfSense fwns0701        | MGM / LAN / stuMgm     | 172.31.80.207/24 | Adresse de management du pare-feu                    |
| pfSense fwns0701        | OPT2 / VLAN 70 / VMNet | 10.7.0.254/24    | Passerelle du réseau des VM                          |
| Proxmox hyps0701        | NIC1 / stuMgm          | 172.31.80.7/24   | Adresse de management de l'hyperviseur               |
| Proxmox hyps0701        | vmnets.70              | 10.7.0.253/24    | Adresse temporaire de validation du VLAN             |
| Machine / VM du VLAN 70 | ens18 / VMNet          | 10.7.0.51/24     | Adresse indiquée sur le schéma pour la suite du labo |
 
Les passerelles et serveurs DNS utilisés dans le TP sont les suivants :
 
- pour le WAN pfSense : 172.31.90.254 ;
- pour le management Proxmox : 172.31.80.254 ;
- pour les futures VM du VLAN 70 : 10.7.0.254, c'est-à-dire l'interface OPT2 du pfSense.
## 6. Travail réalisé
 
### 6.1 Analyse de l'infrastructure
 
La première étape a consisté à identifier les différents réseaux utilisés dans le TP. Les trois zones nécessaires au premier labo sont stuMgm, stuWan et stuVmNet. Les zones stuMig et stuSAN sont présentes dans l'architecture globale, mais elles ne sont pas encore configurées à ce stade.
 
Le groupe utilise l'identifiant 7, ce qui donne les paramètres suivants :
 
- VLAN des machines virtuelles : 70 ;
- réseau VMNet : 10.7.0.0/24 ;
- adresse WAN pfSense : 172.31.90.7/24 ;
- adresse management Proxmox : 172.31.80.7/24 ;
- adresse management pfSense : 172.31.80.207/24.
### 6.2 Installation et configuration de pfSense
 
La machine virtuelle fwns0701 est utilisée comme pare-feu du groupe. Dans ce premier TP, pfSense joue principalement le rôle de routeur entre le réseau WAN, le réseau de management et le réseau des futures machines virtuelles.
 
Les interfaces réseau ont été associées aux zones suivantes :
 
- l'interface connectée à stuWan a été configurée comme interface WAN ;
- l'interface connectée à stuMgm a été configurée comme interface de management ;
- l'interface connectée à stuVmNet a été utilisée pour créer le réseau des VM.
La configuration IP appliquée au pare-feu est la suivante :
 
- WAN : 172.31.90.7/24 ;
- passerelle WAN : 172.31.90.254 ;
- DNS : 172.31.90.254 ;
- management / LAN : 172.31.80.207/24 ;
- interface VLAN 70 / OPT2 : 10.7.0.254/24.
Le VLAN 70 a été créé sur l'interface VMNet afin d'isoler le trafic des machines virtuelles du groupe. L'interface associée à ce VLAN sert de passerelle pour le réseau 10.7.0.0/24.
 
Une règle temporaire de type allow any/any a été prévue sur l'interface VLAN 70 afin de faciliter la validation de la connectivité pendant le TP. Cette règle devra être durcie plus tard dans le cadre des travaux de sécurité.
 
### 6.3 Installation et configuration du premier hyperviseur Proxmox
 
La machine hyps0701 est le premier hyperviseur Proxmox du groupe. Elle est configurée sur le réseau de management avec l'adresse 172.31.80.7/24.
 
Les paramètres principaux de l'installation sont les suivants :
 
- adresse IP de management : 172.31.80.7/24 ;
- passerelle : 172.31.80.254 ;
- DNS : 172.31.80.254 ;
- nom FQDN : hyps0701.lab.ephec-ti.be ;
- accès à l'interface web via le port 8006.
Après l'installation, un bridge Linux nommé vmnets doit être créé. Ce bridge joue le rôle de switch virtuel pour les futures VM. Il ne reçoit pas d'adresse IP permanente et il doit être configuré en mode VLAN-aware afin de transporter le VLAN 70.
 
Le bridge vmnets est lié à l'interface physique connectée au réseau stuVmNet. Cela permettra aux VM hébergées sur Proxmox de communiquer avec le pfSense et, à terme, avec les VM hébergées sur d'autres hyperviseurs.
 
### 6.4 Stockage et ISO d'installation
 
Le stockage des machines virtuelles est préparé à l'aide d'un volume ZFS en miroir avec les deux disques disponibles. Ce choix permet de disposer d'un espace prévu pour les disques des VM tout en gardant une première forme de redondance.
 
Une image ISO Debian netinst est ensuite ajoutée dans le stockage local de Proxmox afin de pouvoir installer une première machine virtuelle Linux.
 
### 6.5 Déploiement d'une première VM Debian
 
La première VM Debian sert à vérifier que le réseau VMNet est correctement fonctionnel. Elle doit être attachée au bridge vmnets avec le tag VLAN 70.
 
Les paramètres importants de la VM sont :
 
- disque de 8 Go ;
- contrôleur disque en VirtIO Block ;
- carte réseau connectée au bridge vmnets ;
- tag VLAN : 70 ;
- pare-feu désactivé au niveau de la carte réseau de la VM pendant la validation.
La VM doit obtenir une adresse dans le réseau 10.7.0.0/24 et utiliser 10.7.0.254 comme passerelle.
 
## 7. Validation prévue
 
La validation du TP repose sur les contrôles suivants :
 
| **Test**                              | **Résultat attendu**                                                      |
|---------------------------------------|---------------------------------------------------------------------------|
| Accès à pfSense depuis le jump server | L'interface web pfSense est accessible via 172.31.80.207                  |
| Connectivité Internet depuis pfSense  | Le pare-feu peut joindre Internet via le WAN                              |
| Accès à Proxmox depuis le jump server | L'interface Proxmox est accessible via https://172.31.80.7:8006           |
| Test temporaire du VLAN 70            | Proxmox peut joindre 10.7.0.254 depuis l'adresse temporaire 10.7.0.253/24 |
| Test depuis la VM Debian              | La VM reçoit une configuration IP correcte et peut accéder à Internet     |
 
L'adresse temporaire 10.7.0.253/24 sur Proxmox sert uniquement à tester le VLAN. Elle doit être retirée après validation afin d'éviter d'exposer inutilement l'hyperviseur sur le réseau des VM.
 
## 8. Points d'attention
 
Plusieurs points doivent être surveillés pendant ce premier TP :
 
- les interfaces réseau doivent être identifiées correctement à l'aide de leurs adresses MAC ;
- le nom LAN dans pfSense peut prêter à confusion, car il correspond ici au réseau de management ;
- aucun serveur DHCP ne doit être activé sur les réseaux WAN ou management ;
- le VLAN 70 est indispensable pour isoler le trafic du groupe sur le réseau VMNet partagé ;
- la règle allow any/any facilite les tests, mais elle ne constitue pas une configuration de sécurité finale.
## 9. Éléments laissés en attente pour les prochains TP
 
Le laboratoire est évolutif. Les éléments suivants ne sont donc pas finalisés dans ce premier rapport :
 
- installation du deuxième hyperviseur ;
- mise en place du cluster Proxmox ;
- configuration du réseau de migration stuMig ;
- configuration du réseau SAN stuSAN ;
- interconnexion des hyperviseurs avec un stockage partagé ;
- mise en place d'un accès VPN ;
- durcissement des règles du pare-feu pfSense ;
- installation d'un contrôleur de domaine Active Directory ;
- déploiement d'un poste client Windows ;
- installation d'une machine de monitoring.
Ces éléments devront être ajoutés progressivement au schéma réseau et au plan d'adressage au fur et à mesure de l'avancement du laboratoire.
 
## 10. Conclusion
 
Ce premier TP permet de poser les bases de l'infrastructure réseau du groupe 7. Le pare-feu pfSense assure la séparation entre le WAN, le réseau de management et le réseau des machines virtuelles. Le premier hyperviseur Proxmox est préparé pour héberger des VM connectées au VLAN 70 via le bridge vmnets.
 
La suite du laboratoire consistera à compléter cette base avec un deuxième hyperviseur, des réseaux techniques dédiés, du stockage partagé et des services d'entreprise comme l'Active Directory et la supervision.

