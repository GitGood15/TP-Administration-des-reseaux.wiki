# TP2 - Cluster Proxmox et stockage SAN

## 1. Architecture et adressage

Les hyperviseurs utilisent quatre réseaux distincts : le management pour l'administration, le SAN pour le stockage, le réseau de migration et le réseau des VM dans le VLAN 70.

### Schéma de l'infrastructure

<img width="911" height="703" alt="Schéma admin réseaux drawio-2" src="https://github.com/user-attachments/assets/4ac3e2df-d4e4-470b-8cb3-8ae642e94169" />

### Plan d'adressage global

| Équipement | Réseau / bridge | Adresse IP | Passerelle |
|---|---|---|---|
| Jump server | `stuMgm` | `172.31.80.152/24` | À compléter |
| pfSense | WAN / `stuWan` | `172.31.90.7/24` | `172.31.90.254` |
| pfSense | Management / `stuMgm` | `172.31.80.207/24` | — |
| pfSense | VLAN 70 / `stuVmNet` | `10.7.0.254/24` | — |
| Proxmox 1 | Management / `stuMgm` | `172.31.80.7/24` | `172.31.80.254` |
| Proxmox 1 | `san` / `stuSan` | `10.250.0.7/24` | — |
| Proxmox 1 | `migration` / `stuMig` | `10.250.1.7/24` | — |
| Proxmox 2 | Management / `stuMgm` | `172.31.80.107/24` | `172.31.80.254` |
| Proxmox 2 | `san` / `stuSan` | `10.250.0.107/24` | — |
| Proxmox 2 | `migration` / `stuMig` | `10.250.1.107/24` | — |
| Proxmox 1 et 2 | `vmNet` / `stuVmNet` | Aucune | — |
| SAN | `stuSan` | À compléter selon HYPID | — |
| Debian 1 | VLAN 70 | À compléter dans `10.7.0.0/24` | `10.7.0.254` |
| Debian 2 | VLAN 70 | À compléter dans `10.7.0.0/24` | `10.7.0.254` |

## 2. Préparation des hyperviseurs

Le second serveur a été installé sous Proxmox en reprenant les paramètres du TP1. Son adresse de management a été obtenue en ajoutant 100 au dernier octet de celle du premier serveur. Les deux hyperviseurs sont administrés depuis le jump server, via `stuMgm`.

Une seconde VM Debian a également été préparée sur le premier hyperviseur pour les tests de migration. Le second nœud ne contenait aucune VM au moment de rejoindre le cluster.

## 3. Configuration réseau

Trois bridges ont été configurés sur chaque hyperviseur, chacun associé à la carte connectée au réseau correspondant :

- **san → stuSan** : accès au stockage iSCSI, avec un **MTU de 9000**.
- **migration → stuMig** : communications du cluster et transfert des migrations.
- **vmNet → stuVmNet** : trafic des VM, avec le mode **VLAN-aware** activé et **sans adresse IP** sur le bridge.

Les cartes réseau des VM utilisent le **VLAN 70**. Le nom du bridge associé doit être identique sur les deux nœuds pour conserver leur raccordement lors d'une migration. Ce bridge était nommé `vmnets` dans le TP1.

La configuration a été appliquée sur les deux hyperviseurs avant la création du cluster.

## 4. Cluster Proxmox

### Création et intégration des nœuds

Le cluster **cluster-7** a été créé depuis le premier hyperviseur, qui hébergeait déjà les VM. L'adresse du bridge `migration` a été retenue pour le lien du cluster.

Les informations de jonction ont ensuite été récupérées sur ce nœud et utilisées pour intégrer le second hyperviseur. Les deux serveurs sont ainsi regroupés dans une même administration Proxmox.

### Réseau de migration

Le sous-réseau **10.250.1.0/24** a été défini dans les paramètres de migration du datacenter. Les transferts entre hyperviseurs utilisent donc `stuMig`, séparément du réseau de management et du SAN.

## 5. Stockage partagé SAN

### Connexion iSCSI

Un stockage iSCSI a été ajouté au datacenter en renseignant le portail SAN du laboratoire et en sélectionnant la **cible attribuée au groupe 7**. L'accès a été autorisé pour les deux nœuds avec le paramètre **All (No restrictions)**.

L'adresse du portail dépend de l'hyperviseur du laboratoire désigné par **HYPID** : par exemple, `hyp-01` correspond à `10.250.0.201`.

### Volume LVM partagé

Le stockage iSCSI a ensuite servi de base à la création d'un stockage **LVM**, sur le **LUN du groupe 7**. L'option **Shared** a été activée et l'accès maintenu pour tous les nœuds.

Cette configuration permet aux deux hyperviseurs d'accéder aux mêmes disques de VM, indépendamment du nœud qui les exécute.

**Références du stockage à compléter :** portail SAN, cible iSCSI, LUN et nom du stockage LVM.

## 6. Migration et validation

La validation a été organisée en trois étapes :

1. **Avant migration** : test de communication entre les deux VM Debian par ping.
2. **Migration** : déplacement d'une VM vers le second hyperviseur, avec le **LVM partagé comme stockage de destination**.
3. **Après migration** : contrôle du nœud hébergeant la VM, de l'emplacement de ses disques et nouveau test de communication entre les deux Debian.

Ces contrôles visent à vérifier le fonctionnement du stockage partagé et la connectivité des VM lorsqu'elles sont réparties sur les deux hyperviseurs.

**Résultats observés :** à compléter avec l'état de la migration et les résultats des pings avant et après l'opération.

> Insérer ici les captures de la migration et des tests de connectivité.
