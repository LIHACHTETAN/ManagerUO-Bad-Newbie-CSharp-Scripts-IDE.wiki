[Українська](UO-Topic-party) · [Русский](RU-UO-Topic-party) · [English](EN-UO-Topic-party) · [Deutsch](DE-UO-Topic-party) · [Français](FR-UO-Topic-party) · [Italiano](IT-UO-Topic-party) · [Español](ES-UO-Topic-party) · [繁體中文](ZH-TW-UO-Topic-party) · [日本語](JA-UO-Topic-party) · [한국어](KO-UO-Topic-party)

# Groupe

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Invitations de groupe, membres, sortie et messages. Ces transactions diffèrent du discours général et des échanges commerciaux.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| InParty | [UO.InParty](FR-API-UO-InParty) |
| Invite | [UO.InviteToParty](FR-API-UO-InviteToParty) |
| Accept | [UO.PartyAcceptInvite](FR-API-UO-PartyAcceptInvite) |
| Decline | [UO.PartyDeclineInvite](FR-API-UO-PartyDeclineInvite) |
| Leave | [UO.PartyLeave](FR-API-UO-PartyLeave) |
| Remove Member | [UO.RemoveFromParty](FR-API-UO-RemoveFromParty) |
| Members List | [UO.PartyMembersList](FR-API-UO-PartyMembersList) |
| PartySay | [UO.PartySay](FR-API-UO-PartySay) |
| Message de fête privée | [UO.PartyPrivateMessageTo](FR-API-UO-PartyPrivateMessageTo) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Faire la fête

[UO.InParty](FR-API-UO-InParty) · [UO.InviteToParty](FR-API-UO-InviteToParty) · [UO.PartyAcceptInvite](FR-API-UO-PartyAcceptInvite) · [UO.PartyDeclineInvite](FR-API-UO-PartyDeclineInvite) · [UO.PartyLeave](FR-API-UO-PartyLeave) · [UO.RemoveFromParty](FR-API-UO-RemoveFromParty) · [UO.PartyMembersList](FR-API-UO-PartyMembersList) · [UO.PartyCanLootMe](FR-API-UO-PartyCanLootMe) · [UO.PartySay](FR-API-UO-PartySay) · [UO.PartyPrivateMessageTo](FR-API-UO-PartyPrivateMessageTo)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.PartyMembersList

[Paramètres, résultat et tous les scénarios](FR-API-UO-PartyMembersList)

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### UO.PartySay

[Paramètres, résultat et tous les scénarios](FR-API-UO-PartySay)

```csharp
UO.PartySay("Ready");
```
