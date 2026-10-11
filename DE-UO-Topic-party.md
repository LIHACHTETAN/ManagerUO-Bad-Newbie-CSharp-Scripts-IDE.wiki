[Українська](UO-Topic-party) · [Русский](RU-UO-Topic-party) · [English](EN-UO-Topic-party) · [Deutsch](DE-UO-Topic-party) · [Français](FR-UO-Topic-party) · [Italiano](IT-UO-Topic-party) · [Español](ES-UO-Topic-party) · [繁體中文](ZH-TW-UO-Topic-party) · [日本語](JA-UO-Topic-party) · [한국어](KO-UO-Topic-party)

# Gruppe

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Gruppeneinladungen, Mitglieder, Austritt und Nachrichten. Diese Transaktionen unterscheiden sich von der allgemeinen Rede und dem kommerziellen Austausch.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| InParty | [UO.InParty](DE-API-UO-InParty) |
| Invite | [UO.InviteToParty](DE-API-UO-InviteToParty) |
| Accept | [UO.PartyAcceptInvite](DE-API-UO-PartyAcceptInvite) |
| Decline | [UO.PartyDeclineInvite](DE-API-UO-PartyDeclineInvite) |
| Leave | [UO.PartyLeave](DE-API-UO-PartyLeave) |
| Remove Member | [UO.RemoveFromParty](DE-API-UO-RemoveFromParty) |
| Members List | [UO.PartyMembersList](DE-API-UO-PartyMembersList) |
| PartySay | [UO.PartySay](DE-API-UO-PartySay) |
| Private Party-Nachricht | [UO.PartyPrivateMessageTo](DE-API-UO-PartyPrivateMessageTo) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Party

[UO.InParty](DE-API-UO-InParty) · [UO.InviteToParty](DE-API-UO-InviteToParty) · [UO.PartyAcceptInvite](DE-API-UO-PartyAcceptInvite) · [UO.PartyDeclineInvite](DE-API-UO-PartyDeclineInvite) · [UO.PartyLeave](DE-API-UO-PartyLeave) · [UO.RemoveFromParty](DE-API-UO-RemoveFromParty) · [UO.PartyMembersList](DE-API-UO-PartyMembersList) · [UO.PartyCanLootMe](DE-API-UO-PartyCanLootMe) · [UO.PartySay](DE-API-UO-PartySay) · [UO.PartyPrivateMessageTo](DE-API-UO-PartyPrivateMessageTo)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.PartyMembersList

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-PartyMembersList)

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### UO.PartySay

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-PartySay)

```csharp
UO.PartySay("Ready");
```
