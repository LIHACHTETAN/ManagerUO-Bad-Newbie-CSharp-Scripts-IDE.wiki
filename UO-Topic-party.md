[Українська](UO-Topic-party) · [Русский](RU-UO-Topic-party) · [English](EN-UO-Topic-party) · [Deutsch](DE-UO-Topic-party) · [Français](FR-UO-Topic-party) · [Italiano](IT-UO-Topic-party) · [Español](ES-UO-Topic-party) · [繁體中文](ZH-TW-UO-Topic-party) · [日本語](JA-UO-Topic-party) · [한국어](KO-UO-Topic-party)

# Група

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Запрошення до групи, учасники, вихід та повідомлення. Ці операції відрізняються від загальної мови та торгового обміну.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| InParty | [UO.InParty](API-UO-InParty) |
| Invite | [UO.InviteToParty](API-UO-InviteToParty) |
| Accept | [UO.PartyAcceptInvite](API-UO-PartyAcceptInvite) |
| Decline | [UO.PartyDeclineInvite](API-UO-PartyDeclineInvite) |
| Leave | [UO.PartyLeave](API-UO-PartyLeave) |
| Remove Member | [UO.RemoveFromParty](API-UO-RemoveFromParty) |
| Members List | [UO.PartyMembersList](API-UO-PartyMembersList) |
| PartySay | [UO.PartySay](API-UO-PartySay) |
| Приватне повідомлення | [UO.PartyPrivateMessageTo](API-UO-PartyPrivateMessageTo) |

<a id="все-команды-темы"></a>
## Усі команди теми

### вечірка

[UO.InParty](API-UO-InParty) · [UO.InviteToParty](API-UO-InviteToParty) · [UO.PartyAcceptInvite](API-UO-PartyAcceptInvite) · [UO.PartyDeclineInvite](API-UO-PartyDeclineInvite) · [UO.PartyLeave](API-UO-PartyLeave) · [UO.RemoveFromParty](API-UO-RemoveFromParty) · [UO.PartyMembersList](API-UO-PartyMembersList) · [UO.PartyCanLootMe](API-UO-PartyCanLootMe) · [UO.PartySay](API-UO-PartySay) · [UO.PartyPrivateMessageTo](API-UO-PartyPrivateMessageTo)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.PartyMembersList

[Параметри, результат та всі сценарії](API-UO-PartyMembersList)

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### UO.PartySay

[Параметри, результат та всі сценарії](API-UO-PartySay)

```csharp
UO.PartySay("Ready");
```
