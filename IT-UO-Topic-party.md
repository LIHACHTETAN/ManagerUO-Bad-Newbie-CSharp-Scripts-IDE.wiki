[Українська](UO-Topic-party) · [Русский](RU-UO-Topic-party) · [English](EN-UO-Topic-party) · [Deutsch](DE-UO-Topic-party) · [Français](FR-UO-Topic-party) · [Italiano](IT-UO-Topic-party) · [Español](ES-UO-Topic-party) · [繁體中文](ZH-TW-UO-Topic-party) · [日本語](JA-UO-Topic-party) · [한국어](KO-UO-Topic-party)

# Gruppo

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Inviti di gruppo, membri, uscite e messaggi. Queste transazioni differiscono dal discorso generale e dallo scambio commerciale.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| InParty | [UO.InParty](IT-API-UO-InParty) |
| Invite | [UO.InviteToParty](IT-API-UO-InviteToParty) |
| Accept | [UO.PartyAcceptInvite](IT-API-UO-PartyAcceptInvite) |
| Decline | [UO.PartyDeclineInvite](IT-API-UO-PartyDeclineInvite) |
| Leave | [UO.PartyLeave](IT-API-UO-PartyLeave) |
| Remove Member | [UO.RemoveFromParty](IT-API-UO-RemoveFromParty) |
| Members List | [UO.PartyMembersList](IT-API-UO-PartyMembersList) |
| PartySay | [UO.PartySay](IT-API-UO-PartySay) |
| Messaggio della festa privata | [UO.PartyPrivateMessageTo](IT-API-UO-PartyPrivateMessageTo) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Festa

[UO.InParty](IT-API-UO-InParty) · [UO.InviteToParty](IT-API-UO-InviteToParty) · [UO.PartyAcceptInvite](IT-API-UO-PartyAcceptInvite) · [UO.PartyDeclineInvite](IT-API-UO-PartyDeclineInvite) · [UO.PartyLeave](IT-API-UO-PartyLeave) · [UO.RemoveFromParty](IT-API-UO-RemoveFromParty) · [UO.PartyMembersList](IT-API-UO-PartyMembersList) · [UO.PartyCanLootMe](IT-API-UO-PartyCanLootMe) · [UO.PartySay](IT-API-UO-PartySay) · [UO.PartyPrivateMessageTo](IT-API-UO-PartyPrivateMessageTo)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.PartyMembersList

[Parametri, risultato e tutti gli scenari](IT-API-UO-PartyMembersList)

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### UO.PartySay

[Parametri, risultato e tutti gli scenari](IT-API-UO-PartySay)

```csharp
UO.PartySay("Ready");
```
