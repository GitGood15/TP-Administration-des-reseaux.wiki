# TP4 - Active Directory et rôles FSMO

**Administration des réseaux - Groupe 7**

**Support :** énoncé `Lab4-FSMO.pdf` fourni au cours.

**Livrables :** observations des cinq scénarios, réponses aux questions et [procédure de transfert FSMO](Procedure-transfert-FSMO).

## 1. Objectif et environnement

Ce laboratoire étudie les conséquences de l'indisponibilité des détenteurs des rôles FSMO. Il prolonge le [TP3 Active Directory](TP-3-%E2%80%90-Active-Directory) : l'ancien poste client devient un deuxième contrôleur du domaine principal et une troisième VM héberge un domaine enfant.

| VM Proxmox | Nom Windows | IPv4 | VLAN | Fonction pour ce TP |
|---|---|---|---|---|
| 102 - WindowsServer | SRV-DC01 | 10.3.0.10/24 | 30 | Premier contrôleur de `groupeseven.lab`, DNS et catalogue global |
| 103 - WindowsServer | CLI-01 | 10.4.0.10/24 | 40 | Ancien client, promu contrôleur supplémentaire de `groupeseven.lab`, DNS et catalogue global |
| 104 - ws | SRV-DC02 | 10.4.0.20/24 | 40 | Contrôleur de `filiale.groupeseven.lab`, DNS et catalogue global |

Les VM utilisent Windows Server 2025 Standard Evaluation avec interface graphique. Le nom **ws** est une étiquette Proxmox : cette VM exécute bien **SRV-DC02**, et non un client Windows. pfSense assure le routage entre les réseaux ; les passerelles sont `10.3.0.1` et `10.4.0.1`.

La forêt est `groupeseven.lab`. Le domaine principal utilise le nom NetBIOS `GROUPESEVEN` ; le domaine enfant utilise `FILIALE`. Les trois contrôleurs appartiennent au site `Default-First-Site-Name`.

### Rôles et périmètre

| Rôle | Périmètre | Opération concernée |
|---|---|---|
| Schema Master | Forêt | Modification du schéma |
| Domain Naming Master | Forêt | Ajout ou suppression d'un domaine |
| RID Master | Domaine | Attribution des pools de RID |
| PDC Emulator | Domaine | Traitement privilégié des changements de mot de passe, heure et verrouillages |
| Infrastructure Master | Domaine | Mise à jour des références interdomaines |

Les cinq rôles sont initialement attribués au premier contrôleur de la forêt. Le premier contrôleur d'un nouveau domaine reçoit les trois rôles propres à ce domaine. Les changements ultérieurs de détenteur demandent une intervention administrative. [Microsoft - Transfert et saisie des rôles](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/transfer-or-seize-operation-master-roles-in-ad-ds)

## 2. Schema Master

### Manipulation et résultat observé

1. Arrêt de **SRV-DC01**, détenteur du rôle de schéma pour le scénario.
2. Depuis **CLI-01**, ouverture d'ADSI Edit et connexion à la partition **Schema**.
3. Tentative de création d'un attribut de test, `lab4TestAttribut`, avec l'assistant **Create Object**.
4. Validation par **Finish**.

La création échoue avec le code **`0x202B`** et le message :

```text
A referral was returned from the server.
```

La référence retournée pointe vers le détenteur du rôle de schéma. L'attribut n'a pas été créé.

### Réponse : pourquoi les modifications du schéma ne peuvent-elles pas être réalisées ?

Seul le Schema Master accepte ces écritures. Son indisponibilité bloque l'extension du schéma, sans supprimer les objets existants. [Microsoft - Rôles FSMO](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles)

**Limite de l'observation :** le renvoi LDAP peut également apparaître lorsqu'on vise un contrôleur qui n'est pas maître de schéma alors que le détenteur est en ligne. L'erreur constatée décrit un échec et un renvoi ; elle n'isole pas, à elle seule, la panne comme cause unique.

## 3. Domain Naming Master

### Manipulation et résultat observé

Une troisième VM, **SRV-DC02**, a été préparée sur le VLAN 40 avec l'adresse `10.4.0.20`. Le rôle AD DS et ses outils ont été installés :

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

Dans l'assistant de configuration AD DS, les options suivantes ont été retenues :

- **Add a new domain to an existing forest** ;
- type **Child Domain** ;
- parent **groupeseven.lab** ;
- nouveau domaine **filiale** ;
- DNS et catalogue global activés.

La création effective d'un domaine se réalise avec cet assistant de promotion AD DS ; la console **Active Directory Domains and Trusts** citée dans le sujet n'est pas l'assistant de déploiement. [Microsoft - Installation d'un domaine enfant](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-a-new-windows-server-2012-active-directory-child-or-tree-domain--level-200-)

Avec **SRV-DC01 arrêté**, l'installation échoue explicitement parce que le **Domain Naming Master SRV-DC01.groupeseven.lab est hors ligne**.

Après remise en service, une autre tentative échoue : la possession du rôle FSMO ne peut pas être vérifiée parce que sa partition n'a pas encore répliqué correctement. La réplication a ensuite été rétablie entre les deux contrôleurs racine ; un relevé `repadmin /replsummary` a alors affiché **0 échec sur 5** dans les deux sens. La nouvelle tentative de promotion a réussi.

La commande suivante a confirmé le domaine enfant et ses détenteurs de rôles :

```powershell
Get-ADDomain -Server SRV-DC02 |
    Format-List DNSRoot,RIDMaster,InfrastructureMaster
```

| Propriété | Valeur relevée |
|---|---|
| DNSRoot | filiale.groupeseven.lab |
| RIDMaster | SRV-DC02.filiale.groupeseven.lab |
| InfrastructureMaster | SRV-DC02.filiale.groupeseven.lab |

### Réponse : pourquoi la création du nouveau domaine échoue-t-elle ?

L'ajout d'un domaine nécessite le Domain Naming Master. Après un redémarrage, sa réplication entrante doit aussi permettre la validation de son rôle. [Microsoft - Rôles FSMO](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles), [conditions de reprise d'un détenteur FSMO](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/transfer-or-seize-operation-master-roles-in-ad-ds)

## 4. RID Master

### Manipulation et résultat observé

Le scénario consiste à arrêter le détenteur du RID Master, puis à tenter la création de dix comptes dans **Active Directory Users and Computers** sur le contrôleur restant. Les comptes de test ont été créés dans l'OU **Lab4-RID** ; la création des dix comptes a été signalée pendant la manipulation.

Le compte **RID01** a ensuite été retrouvé explicitement sur **CLI-01** et **SRV-DC01**. Son SID, avant le déplacement vers le domaine enfant, était :

```text
S-1-5-21-3545462779-564633383-2797668612-1601
```

**Limite du relevé :** le décompte final des dix comptes n'a pas été conservé dans les preuves disponibles. La présence de RID01 est confirmée ; il n'y a pas de preuve d'épuisement du pool de RID. Une difficulté à retrouver les comptes après un redémarrage a été rencontrée, sans cause établie : elle ne démontre ni leur suppression ni une panne du RID Master.

### Réponse : pourquoi les nouveaux utilisateurs peuvent-ils ne plus se créer ?

Chaque DC possède un pool local de RID. Il continue à créer des comptes jusqu'à épuisement de sa réserve. Le blocage apparaît s'il doit renouveler ce pool et que le maître est inaccessible. Dix créations peuvent donc réussir malgré la panne. [Microsoft - Rôles FSMO](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles)

## 5. PDC Emulator

### Manipulation et résultat observé

Le test de mot de passe a été effectué sur **RID01**, depuis **CLI-01**, avec **SRV-DC01 arrêté**. La réinitialisation a réussi. Après remise en service de SRV-DC01 et synchronisation, les métadonnées ont été comparées sur les deux contrôleurs.

```powershell
$dn = (Get-ADUser RID01 -Server CLI-01).DistinguishedName
repadmin /showobjmeta CLI-01 $dn
repadmin /showobjmeta SRV-DC01 $dn
```

Les lignes concernant `unicodePwd` et `pwdLastSet` ont donné les relevés suivants :

| Attribut | Version sur les deux DC | Origine | USN d'origine | Horodatage d'origine affiché |
|---|---|---|---|---|
| unicodePwd | 3 | CLI-01 | 28795 | 2026-11-30 10:07:07 |
| pwdLastSet | 4 | CLI-01 | 28797 | 2026-11-30 10:07:07 |

Les USN locaux étaient différents, mais les versions, l'origine et les USN d'origine correspondaient. Ces relevés confirment la propagation des métadonnées de la modification après la reprise. La propriété `PasswordLastSet` affichait une valeur vide sur les deux DC : ce champ seul ne permettait donc pas de conclure.

Le relevé d'attribution des rôles immédiatement avant la coupure n'est pas conservé ici. Les preuves démontrent la modification sur CLI-01 et sa propagation après reprise ; elles ne mesurent pas la propagation pendant l'arrêt.

### Réponse : pourquoi certains changements ou usages du mot de passe peuvent-ils échouer ?

Un contrôleur inscriptible peut accepter une modification localement. Le PDC reçoit normalement une notification privilégiée et intervient aussi dans la vérification d'un mot de passe récemment changé. S'il est indisponible, la réplication normale reste possible, mais un autre DC peut encore utiliser une ancienne valeur et refuser une authentification. Une politique de mot de passe ou des droits insuffisants peuvent également provoquer un refus, indépendamment du rôle FSMO. [Microsoft - Traitement des changements de mot de passe](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/password-change-processing-conflict-resolution-function)

## 6. Infrastructure Master

### Déplacement réalisé avec SRV-DC01 arrêté

Les deux domaines nécessaires sont présents : `groupeseven.lab` et `filiale.groupeseven.lab`. Le rôle Infrastructure du domaine principal est détenu par **SRV-DC01**. Ce serveur a été arrêté pour le test ; **CLI-01** et **SRV-DC02** sont restés en service.

Le compte **RID01** a été déplacé du domaine principal vers le domaine enfant. Les DC source et cible étaient les RID Masters de leurs domaines respectifs, condition nécessaire au déplacement interdomaines. [Microsoft - Move-ADObject](https://learn.microsoft.com/en-us/powershell/module/activedirectory/move-adobject?view=windowsserver2025-ps)

```powershell
$u = Get-ADUser RID01 -Server CLI-01
$t = Get-ADDomain -Server SRV-DC02.filiale.groupeseven.lab

Move-ADObject -Identity $u `
    -Server CLI-01.groupeseven.lab `
    -TargetServer $t.RIDMaster `
    -TargetPath $t.UsersContainer `
    -PassThru
```

**Résultat : le déplacement a réussi pendant l'arrêt de SRV-DC01.**

| Élément | Avant | Après |
|---|---|---|
| Domaine | groupeseven.lab | filiale.groupeseven.lab |
| Distinguished Name | `CN=RID01,OU=Lab4-RID,DC=groupeseven,DC=lab` | `CN=RID01,CN=Users,DC=filiale,DC=groupeseven,DC=lab` |
| objectGUID | Identifiant relevé avant déplacement | Même identifiant après déplacement |
| SID | `S-1-5-21-3545462779-564633383-2797668612-1601` | `S-1-5-21-26080794-3701704875-1363643895-1104` |
| sIDHistory | - | Ancien SID du domaine principal conservé |

### Observation dans ADSI Edit

Après la remise en service de SRV-DC01, l'observation a été réalisée directement sur **SRV-DC02**, dans **Default naming context → DC=filiale,DC=groupeseven,DC=lab → CN=Users → CN=RID01 → Properties**.

Dans **Attribute Editor → Filter**, l'affichage **Backlinks** a été activé pour rendre `memberOf` visible.

![RID01 : attribut memberOf non renseigné dans ADSI Edit](https://raw.githubusercontent.com/wiki/GitGood15/TP-Administration-des-reseaux/images/tp4-fsmo/rid01-memberof.png)

**Observation 1 :** `memberOf = <not set>` sur la connexion consultée. Le groupe principal n'est pas représenté par `memberOf`, et cet attribut ne donne pas une vue exhaustive de toutes les appartenances des autres domaines. Ce résultat ne prouve donc pas la disparition d'une référence interdomaines. [Microsoft - Attributs de sécurité utilisateur](https://learn.microsoft.com/en-us/windows/win32/ad/security-properties#memberof)

![RID01 : ancien SID visible dans sIDHistory après le déplacement](https://raw.githubusercontent.com/wiki/GitGood15/TP-Administration-des-reseaux/images/tp4-fsmo/rid01-sidhistory.png)

**Observation 2 :** `sIDHistory` est renseigné. La capture montre le début du SID ; sa valeur complète avait été relevée par `Get-ADUser -Properties SIDHistory` après le déplacement. Le changement de domaine donne un nouveau SID et conserve ici l'ancien dans l'historique. [Microsoft - Identificateurs de sécurité](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers)

### Réponse : pourquoi les références peuvent-elles ne pas être mises à jour ?

L'Infrastructure Master entretient les références à des objets d'autres domaines. Son indisponibilité peut laisser des références anciennes après une modification de nom ou de position. Lorsque tous les DC sont catalogues globaux, cette dépendance est réduite : ils disposent déjà des informations nécessaires. Dans ce laboratoire, les trois DC sont GC. [Microsoft - Placement des rôles](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/planning-operations-master-role-placement)

**Conclusion du test :** le déplacement a fonctionné et l'ancien SID est conservé. Aucune référence de groupe devenue incorrecte n'a été démontrée. Aucun groupe de test interdomaines supplémentaire n'a été créé et les vues ADSI ont été consultées après le retour du maître : ces observations ne permettent pas d'établir une comparaison des références avant et pendant la panne. `sIDHistory` valide la conservation du SID ; ce n'est pas une preuve du bon fonctionnement de l'Infrastructure Master.

## 7. Failover : transfert de deux rôles FSMO

Les rôles **RID Master** et **PDC Emulator** du domaine `groupeseven.lab` ont été transférés de **SRV-DC01** vers **CLI-01**, le deuxième contrôleur de ce même domaine.

La manipulation a été effectuée dans **Active Directory Users and Computers** : connexion à **CLI-01**, clic droit sur le domaine, **Operations Masters**, puis **Change** dans les onglets **RID** et **PDC**. Il s'agit d'un transfert entre contrôleurs disponibles, pas d'une saisie forcée.

La commande `netdom query fsmo`, exécutée pendant la séance, a confirmé :

```text
Schema master          SRV-DC01.groupeseven.lab
Domain naming master   SRV-DC01.groupeseven.lab
PDC                    CLI-01.groupeseven.lab
RID pool manager       CLI-01.groupeseven.lab
Infrastructure master  SRV-DC01.groupeseven.lab
```

Les rôles du domaine enfant restent distincts : son premier DC, **SRV-DC02**, détient les trois rôles de `filiale.groupeseven.lab`. Il ne remplace pas CLI-01 comme détenteur des rôles du domaine principal.

La [procédure destinée à un professionnel IT](Procedure-transfert-FSMO) décrit les prérequis, le transfert et les contrôles à conserver lors d'une future intervention.

## 8. Réponses aux questions générales

### Quels sont les impacts d'une panne de chaque rôle ?

| Rôle indisponible | Impact à retenir |
|---|---|
| Schema Master | Écritures de schéma bloquées ; impact notamment sur une extension du schéma. |
| Domain Naming Master | Ajout ou suppression de domaines bloqué. |
| RID Master | Créations encore possibles avec les RID locaux ; blocage lorsque leur renouvellement devient nécessaire. |
| PDC Emulator | Fonctions privilégiées de mot de passe, verrouillage et synchronisation horaire perturbées ; tous les changements de mot de passe ne sont pas automatiquement bloqués. |
| Infrastructure Master | Références interdomaines susceptibles de rester anciennes ; effet dépendant notamment de la présence des catalogues globaux. |

Ces impacts concernent des opérations spécifiques : une panne FSMO n'arrête pas automatiquement tout l'annuaire. Voir les explications et références associées à chaque scénario ci-dessus.

### Comment minimiser ces impacts dans une organisation ?

- Disposer d'au moins deux DC inscriptibles pour les domaines qui nécessitent une continuité de service, avec DNS et réplication opérationnels.
- Prévoir un DC de remplacement pour les rôles et placer les détenteurs sur des réseaux fiables.
- Surveiller la réplication, le DNS, les journaux AD DS, l'heure et la disponibilité des détenteurs.
- Transférer les rôles avant une maintenance planifiée ; documenter leur répartition et les moyens de reprise.
- Conserver des sauvegardes AD DS et une procédure de restauration testée. Réserver la saisie des rôles au traitement d'une perte du détenteur qui empêche un transfert normal.

Références : [placement et contrôleurs de remplacement](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/planning-operations-master-role-placement), [transfert ou saisie](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/transfer-or-seize-operation-master-roles-in-ad-ds).

## 9. Incidents et portée des résultats

Les reprises après arrêt ont été compliquées par des erreurs de réplication **8524** (DNS), **1722** (RPC) et **5** (accès refusé). Des réenregistrements DNS et une purge des tickets Kerberos du compte système ont été effectués. La synchronisation de la configuration de **CLI-01 vers SRV-DC02** a ensuite réussi avant le déplacement de RID01.

Un relevé sans erreur avait été obtenu entre les deux DC racine lors de la création du domaine enfant. Plus tard, dans la configuration à trois DC, des erreurs impliquant SRV-DC01 étaient encore présentes : **ce rapport ne certifie pas une réplication saine sur toute la forêt à la fin de la séance**. Le redémarrage de SRV-DC01 a été confirmé lors de la reprise du TP.

Le rapport décrit les manipulations réalisées et distingue leurs résultats observés des effets attendus. La création complète des dix comptes, une mesure de propagation pendant l'arrêt du PDC et une référence interdomaines effectivement devenue ancienne ne sont pas démontrées par les preuves conservées.

### Assistance à la rédaction

Codex a été utilisé pour accompagner les manipulations, interpréter les sorties et captures, vérifier les explications dans la documentation Microsoft et rédiger ce compte rendu. Les deux illustrations ci-dessus proviennent des captures de ce laboratoire.

[Retour à l'accueil](Home) · [Procédure de transfert FSMO](Procedure-transfert-FSMO)
