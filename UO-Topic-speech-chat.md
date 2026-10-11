[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# Розмова та чат

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Мова персонажа, емоції, канали чату та фільтри. Локальний друк повідомлення в клієнті знаходиться в Client UI.

## Розділи

| Тема | Команди та пояснення |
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
## Усі команди теми

### Виступ

[UO.Say](API-UO-Say) · [UO.SayU](API-UO-SayU) · [UO.UOSay](API-UO-UOSay) · [UO.UOSayColor](API-UO-UOSayColor) · [UO.Msg](API-UO-Msg) · [UO.UOAMessage](API-UO-UOAMessage) · [UO.FixTalk](API-UO-FixTalk)

### Емоції

[UO.Bow](API-UO-Bow) · [UO.Salute](API-UO-Salute) · [UO.EmoteAction](API-UO-EmoteAction)

### Фільтри / Канали

[UO.FilterSpeech](API-UO-FilterSpeech) · [UO.AddChatUserIgnore](API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](API-UO-ClearChatUserIgnore) · [UO.GlobalChatActiveChannel](API-UO-GlobalChatActiveChannel) · [UO.GlobalChatChannelsList](API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](API-UO-GlobalChatLeaveChannel) · [UO.GlobalChatSendMsg](API-UO-GlobalChatSendMsg)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.Say

[Параметри, результат та всі сценарії](API-UO-Say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[Параметри, результат та всі сценарії](API-UO-GlobalChatSendMsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```
