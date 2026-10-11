[Українська](UO-Topic-party) · [Русский](RU-UO-Topic-party) · [English](EN-UO-Topic-party) · [Deutsch](DE-UO-Topic-party) · [Français](FR-UO-Topic-party) · [Italiano](IT-UO-Topic-party) · [Español](ES-UO-Topic-party) · [繁體中文](ZH-TW-UO-Topic-party) · [日本語](JA-UO-Topic-party) · [한국어](KO-UO-Topic-party)

# Группа

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Приглашения в группу, участники, выход и сообщения. Эти операции отличаются от общей речи и торгового обмена.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| InParty | [UO.InParty](RU-API-UO-InParty) |
| Invite | [UO.InviteToParty](RU-API-UO-InviteToParty) |
| Accept | [UO.PartyAcceptInvite](RU-API-UO-PartyAcceptInvite) |
| Decline | [UO.PartyDeclineInvite](RU-API-UO-PartyDeclineInvite) |
| Leave | [UO.PartyLeave](RU-API-UO-PartyLeave) |
| Remove Member | [UO.RemoveFromParty](RU-API-UO-RemoveFromParty) |
| Members List | [UO.PartyMembersList](RU-API-UO-PartyMembersList) |
| PartySay | [UO.PartySay](RU-API-UO-PartySay) |
| Частное сообщение участника | [UO.PartyPrivateMessageTo](RU-API-UO-PartyPrivateMessageTo) |

<a id="все-команды-темы"></a>
## Все команды темы

### Вечеринка

[UO.InParty](RU-API-UO-InParty) · [UO.InviteToParty](RU-API-UO-InviteToParty) · [UO.PartyAcceptInvite](RU-API-UO-PartyAcceptInvite) · [UO.PartyDeclineInvite](RU-API-UO-PartyDeclineInvite) · [UO.PartyLeave](RU-API-UO-PartyLeave) · [UO.RemoveFromParty](RU-API-UO-RemoveFromParty) · [UO.PartyMembersList](RU-API-UO-PartyMembersList) · [UO.PartyCanLootMe](RU-API-UO-PartyCanLootMe) · [UO.PartySay](RU-API-UO-PartySay) · [UO.PartyPrivateMessageTo](RU-API-UO-PartyPrivateMessageTo)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.PartyMembersList

[Параметры, результат и все сценарии](RU-API-UO-PartyMembersList)

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### UO.PartySay

[Параметры, результат и все сценарии](RU-API-UO-PartySay)

```csharp
UO.PartySay("Ready");
```
