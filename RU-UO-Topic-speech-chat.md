[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# Речь и чат

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Речь персонажа, эмоции, каналы чата и фильтры. Локальная печать сообщения в клиенте находится в Client UI.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Say | [UO.Say](RU-API-UO-Say) |
| SayU | [UO.SayU](RU-API-UO-SayU) |
| UOSay | [UO.UOSay](RU-API-UO-UOSay) |
| Emote | [UO.EmoteAction](RU-API-UO-EmoteAction) · [UO.Bow](RU-API-UO-Bow) · [UO.Salute](RU-API-UO-Salute) |
| Speech Filters | [UO.FilterSpeech](RU-API-UO-FilterSpeech) |
| Global Chat | [UO.GlobalChatSendMsg](RU-API-UO-GlobalChatSendMsg) · [UO.GlobalChatActiveChannel](RU-API-UO-GlobalChatActiveChannel) |
| Channels | [UO.GlobalChatChannelsList](RU-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](RU-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](RU-API-UO-GlobalChatLeaveChannel) |
| Ignore Users | [UO.AddChatUserIgnore](RU-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](RU-API-UO-ClearChatUserIgnore) |

<a id="все-команды-темы"></a>
## Все команды темы

### Речь

[UO.Say](RU-API-UO-Say) · [UO.SayU](RU-API-UO-SayU) · [UO.UOSay](RU-API-UO-UOSay) · [UO.UOSayColor](RU-API-UO-UOSayColor) · [UO.Msg](RU-API-UO-Msg) · [UO.UOAMessage](RU-API-UO-UOAMessage) · [UO.FixTalk](RU-API-UO-FixTalk)

### Эмоция

[UO.Bow](RU-API-UO-Bow) · [UO.Salute](RU-API-UO-Salute) · [UO.EmoteAction](RU-API-UO-EmoteAction)

### Фильтры/Каналы

[UO.FilterSpeech](RU-API-UO-FilterSpeech) · [UO.AddChatUserIgnore](RU-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](RU-API-UO-ClearChatUserIgnore) · [UO.GlobalChatActiveChannel](RU-API-UO-GlobalChatActiveChannel) · [UO.GlobalChatChannelsList](RU-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](RU-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](RU-API-UO-GlobalChatLeaveChannel) · [UO.GlobalChatSendMsg](RU-API-UO-GlobalChatSendMsg)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.Say

[Параметры, результат и все сценарии](RU-API-UO-Say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[Параметры, результат и все сценарии](RU-API-UO-GlobalChatSendMsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```
