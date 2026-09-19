# Speech & Chat

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Речь персонажа, эмоции, каналы чата и фильтры. Локальная печать сообщения в клиенте находится в Client UI.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Say | [UO.Say](API-UO-Say) |
| SayU | [UO.SayU](API-UO-SayU) |
| UOSay | [UO.UOSay](API-UO-UOSay) |
| Emote | [UO.EmoteAction](API-UO-EmoteAction) · [UO.Bow](API-UO-Bow) · [UO.Salute](API-UO-Salute) |
| Speech Filters | [UO.FilterSpeech](API-UO-FilterSpeech) |
| Global Chat | [UO.GlobalChatSendMsg](API-UO-GlobalChatSendMsg) · [UO.GlobalChatActiveChannel](API-UO-GlobalChatActiveChannel) |
| Channels | [UO.GlobalChatChannelsList](API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](API-UO-GlobalChatLeaveChannel) |
| Ignore Users | [UO.AddChatUserIgnore](API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](API-UO-ClearChatUserIgnore) |


<a id="все-команды-темы"></a>
## Все команды темы


### Speech


[UO.Say](API-UO-Say) · [UO.SayU](API-UO-SayU) · [UO.UOSay](API-UO-UOSay) · [UO.UOSayColor](API-UO-UOSayColor) · [UO.Msg](API-UO-Msg) · [UO.UOAMessage](API-UO-UOAMessage) · [UO.FixTalk](API-UO-FixTalk)


### Emote


[UO.Bow](API-UO-Bow) · [UO.Salute](API-UO-Salute) · [UO.EmoteAction](API-UO-EmoteAction)


### Filters / Channels


[UO.FilterSpeech](API-UO-FilterSpeech) · [UO.AddChatUserIgnore](API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](API-UO-ClearChatUserIgnore) · [UO.GlobalChatActiveChannel](API-UO-GlobalChatActiveChannel) · [UO.GlobalChatChannelsList](API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](API-UO-GlobalChatLeaveChannel) · [UO.GlobalChatSendMsg](API-UO-GlobalChatSendMsg)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.Say

[Полная карточка: параметры, возврат и разбор](API-UO-Say)

```vb
SUB Main()
    UO.Say(0)
END SUB
```

### UO.GlobalChatSendMsg

[Полная карточка: параметры, возврат и разбор](API-UO-GlobalChatSendMsg)

```vb
SUB Main()
    UO.GlobalChatSendMsg(1000)
END SUB
```
