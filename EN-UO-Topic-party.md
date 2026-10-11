[Українська](UO-Topic-party) · [Русский](RU-UO-Topic-party) · [English](EN-UO-Topic-party) · [Deutsch](DE-UO-Topic-party) · [Français](FR-UO-Topic-party) · [Italiano](IT-UO-Topic-party) · [Español](ES-UO-Topic-party) · [繁體中文](ZH-TW-UO-Topic-party) · [日本語](JA-UO-Topic-party) · [한국어](KO-UO-Topic-party)

# Party

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Group invitations, members, exit and messages. These transactions differ from general speech and commercial exchange.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| InParty | [UO.InParty](EN-API-UO-InParty) |
| Invite | [UO.InviteToParty](EN-API-UO-InviteToParty) |
| Accept | [UO.PartyAcceptInvite](EN-API-UO-PartyAcceptInvite) |
| Decline | [UO.PartyDeclineInvite](EN-API-UO-PartyDeclineInvite) |
| Leave | [UO.PartyLeave](EN-API-UO-PartyLeave) |
| Remove Member | [UO.RemoveFromParty](EN-API-UO-RemoveFromParty) |
| Members List | [UO.PartyMembersList](EN-API-UO-PartyMembersList) |
| PartySay | [UO.PartySay](EN-API-UO-PartySay) |
| Private Party Message | [UO.PartyPrivateMessageTo](EN-API-UO-PartyPrivateMessageTo) |

<a id="все-команды-темы"></a>
## All theme commands

### Party

[UO.InParty](EN-API-UO-InParty) · [UO.InviteToParty](EN-API-UO-InviteToParty) · [UO.PartyAcceptInvite](EN-API-UO-PartyAcceptInvite) · [UO.PartyDeclineInvite](EN-API-UO-PartyDeclineInvite) · [UO.PartyLeave](EN-API-UO-PartyLeave) · [UO.RemoveFromParty](EN-API-UO-RemoveFromParty) · [UO.PartyMembersList](EN-API-UO-PartyMembersList) · [UO.PartyCanLootMe](EN-API-UO-PartyCanLootMe) · [UO.PartySay](EN-API-UO-PartySay) · [UO.PartyPrivateMessageTo](EN-API-UO-PartyPrivateMessageTo)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.PartyMembersList

[Parameters, result and all scenarios](EN-API-UO-PartyMembersList)

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### UO.PartySay

[Parameters, result and all scenarios](EN-API-UO-PartySay)

```csharp
UO.PartySay("Ready");
```
