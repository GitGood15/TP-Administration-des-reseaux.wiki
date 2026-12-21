# Procédure IT - Transférer des rôles FSMO

**Objet :** transférer des rôles vers un autre contrôleur inscriptible lorsque le détenteur actuel est disponible.

**Cas du TP4 :** transférer **PDC Emulator** et **RID Master** de **SRV-DC01** vers **CLI-01**, dans `groupeseven.lab`.

Cette procédure est le livrable d'exploitation demandé par le TP. La manipulation du laboratoire a été réalisée avec la console graphique ; les commandes PowerShell ci-dessous proposent une méthode reproductible pour une future intervention et ne correspondent pas à un second transfert effectué pendant le TP.

## 1. Préparer l'intervention

1. Identifier le domaine, le détenteur actuel, la cible et les rôles à déplacer.
2. Choisir un **DC inscriptible du même domaine** pour les rôles RID, PDC et Infrastructure. Dans cet exemple, choisir CLI-01 ; SRV-DC02 appartient au domaine enfant et n'est pas la cible des rôles du domaine principal.
3. Utiliser un compte autorisé : administrateur du domaine pour les rôles de domaine, avec les appartenances spécifiques requises si l'intervention concerne les rôles de forêt.
4. Vérifier la disponibilité des deux DC, les sauvegardes, le DNS, la synchronisation horaire et la réplication. Reporter un transfert normal si des erreurs de réplication restent inexpliquées.
5. Ouvrir PowerShell avec élévation sur un poste possédant le module **ActiveDirectory** et les outils d'administration AD DS.

## 2. Relever l'état initial

```powershell
Import-Module ActiveDirectory

Get-ADDomain -Server SRV-DC01.groupeseven.lab |
    Format-List DNSRoot,PDCEmulator,RIDMaster,InfrastructureMaster

Get-ADForest -Server SRV-DC01.groupeseven.lab |
    Format-List RootDomain,SchemaMaster,DomainNamingMaster

repadmin /replsummary
repadmin /showrepl CLI-01
```

Conserver les détenteurs avant intervention et les éventuelles erreurs. Le transfert doit porter uniquement sur les rôles approuvés pour l'intervention.

## 3. Transférer PDC et RID

### Méthode graphique utilisée dans le TP

1. Ouvrir **Active Directory Users and Computers** avec `dsa.msc`.
2. Clic droit sur le domaine → **Change Domain Controller** → choisir **CLI-01**.
3. Clic droit sur le domaine → **Operations Masters**.
4. Dans l'onglet **RID**, vérifier que la cible proposée est CLI-01, cliquer **Change**, puis confirmer.
5. Recommencer dans l'onglet **PDC**.

### Variante PowerShell

```powershell
Move-ADDirectoryServerOperationMasterRole `
    -Identity CLI-01 `
    -OperationMasterRole PDCEmulator,RIDMaster
```

Confirmer les rôles demandés par l'invite. Le paramètre `Identity` désigne **le nouveau détenteur**. Ne pas ajouter `-Force` pour un transfert planifié. [Microsoft - Move-ADDirectoryServerOperationMasterRole](https://learn.microsoft.com/en-us/powershell/module/activedirectory/move-addirectoryserveroperationmasterrole?view=windowsserver2025-ps)

## 4. Contrôler et documenter

```powershell
netdom query fsmo

Get-ADDomain -Server CLI-01.groupeseven.lab |
    Format-List DNSRoot,PDCEmulator,RIDMaster,InfrastructureMaster

Get-ADDomain -Server SRV-DC01.groupeseven.lab |
    Format-List DNSRoot,PDCEmulator,RIDMaster,InfrastructureMaster

repadmin /replsummary
```

Résultat attendu pour les deux rôles transférés :

```text
PDC                    CLI-01.groupeseven.lab
RID pool manager       CLI-01.groupeseven.lab
```

Les autres rôles ne doivent pas avoir changé de détenteur. Les vues des DC doivent converger après réplication. Si elles divergent ou si une commande signale une erreur, examiner les journaux et la réplication avant de déclarer l'intervention terminée.

Si le PDC déplacé est celui du domaine racine de forêt, vérifier également la source de temps du nouveau détenteur et son adéquation avec la politique de l'organisation. [Microsoft - Placement du PDC](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/planning-operations-master-role-placement#planning-the-pdc-emulator-placement)

Archiver : date et intervenant, rôles, anciens et nouveaux détenteurs, sorties avant/après, erreurs et mesures correctives. Une marche arrière planifiée consiste à transférer les mêmes rôles vers l'ancien DC, s'il reste disponible et sain.

## 5. Transfert et saisie : ne pas les confondre

Un **transfert** coopère avec le détenteur actuel. Une **saisie** est une opération de reprise lorsque celui-ci ne peut plus assurer le rôle et que le transfert normal est impossible. Ce n'est pas une bascule automatique déclenchée par l'arrêt d'une VM.

La saisie impose d'évaluer le devenir de l'ancien détenteur et la cohérence de l'annuaire avant toute remise en service. Elle n'a pas été réalisée dans le TP. [Microsoft - Transfert ou saisie des rôles](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/transfer-or-seize-operation-master-roles-in-ad-ds)

Pour un autre rôle, le même cmdlet accepte `InfrastructureMaster`, `DomainNamingMaster` ou `SchemaMaster`, sous réserve du périmètre et des droits correspondants. [Microsoft - Gestion des rôles FSMO](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/manage-fsmo-roles)

[Retour au compte rendu TP4](TP4-FSMO) · [Accueil du wiki](Home)
