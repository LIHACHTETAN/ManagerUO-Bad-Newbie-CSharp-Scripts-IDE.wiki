# Party

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Приглашения в группу, участники, выход и сообщения. Эти операции отличаются от общей речи и торгового обмена.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| InParty | [UO.InParty](API-UO-InParty) |
| Invite | [UO.InviteToParty](API-UO-InviteToParty) |
| Accept | [UO.PartyAcceptInvite](API-UO-PartyAcceptInvite) |
| Decline | [UO.PartyDeclineInvite](API-UO-PartyDeclineInvite) |
| Leave | [UO.PartyLeave](API-UO-PartyLeave) |
| Remove Member | [UO.RemoveFromParty](API-UO-RemoveFromParty) |
| Members List | [UO.PartyMembersList](API-UO-PartyMembersList) |
| PartySay | [UO.PartySay](API-UO-PartySay) |
| Private Party Message | [UO.PartyPrivateMessageTo](API-UO-PartyPrivateMessageTo) |


<a id="все-команды-темы"></a>
## Все команды темы


### Party


[UO.InParty](API-UO-InParty) · [UO.InviteToParty](API-UO-InviteToParty) · [UO.PartyAcceptInvite](API-UO-PartyAcceptInvite) · [UO.PartyDeclineInvite](API-UO-PartyDeclineInvite) · [UO.PartyLeave](API-UO-PartyLeave) · [UO.RemoveFromParty](API-UO-RemoveFromParty) · [UO.PartyMembersList](API-UO-PartyMembersList) · [UO.PartyCanLootMe](API-UO-PartyCanLootMe) · [UO.PartySay](API-UO-PartySay) · [UO.PartyPrivateMessageTo](API-UO-PartyPrivateMessageTo)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.PartyMembersList

[Полная карточка: параметры, возврат и разбор](API-UO-PartyMembersList)

```vb
SUB Main()
    VAR result = UO.PartyMembersList()
END SUB
```

### UO.PartySay

[Полная карточка: параметры, возврат и разбор](API-UO-PartySay)

```vb
SUB Main()
    UO.PartySay(1000)
END SUB
```
