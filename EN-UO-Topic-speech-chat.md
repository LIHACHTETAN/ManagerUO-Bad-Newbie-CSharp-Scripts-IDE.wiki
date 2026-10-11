[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# Speech & Chat

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Character speech, emotions, chat channels and filters. Local message printing in the client is located in Client UI.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Say | [UO.Say](EN-API-UO-Say) |
| SayU | [UO.SayU](EN-API-UO-SayU) |
| UOSay | [UO.UOSay](EN-API-UO-UOSay) |
| Emote | [UO.EmoteAction](EN-API-UO-EmoteAction) · [UO.Bow](EN-API-UO-Bow) · [UO.Salute](EN-API-UO-Salute) |
| Speech Filters | [UO.FilterSpeech](EN-API-UO-FilterSpeech) |
| Global Chat | [UO.GlobalChatSendMsg](EN-API-UO-GlobalChatSendMsg) · [UO.GlobalChatActiveChannel](EN-API-UO-GlobalChatActiveChannel) |
| Channels | [UO.GlobalChatChannelsList](EN-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](EN-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](EN-API-UO-GlobalChatLeaveChannel) |
| Ignore Users | [UO.AddChatUserIgnore](EN-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](EN-API-UO-ClearChatUserIgnore) |

<a id="все-команды-темы"></a>
## All theme commands

### Speech

[UO.Say](EN-API-UO-Say) · [UO.SayU](EN-API-UO-SayU) · [UO.UOSay](EN-API-UO-UOSay) · [UO.UOSayColor](EN-API-UO-UOSayColor) · [UO.Msg](EN-API-UO-Msg) · [UO.UOAMessage](EN-API-UO-UOAMessage) · [UO.FixTalk](EN-API-UO-FixTalk)

### Emote

[UO.Bow](EN-API-UO-Bow) · [UO.Salute](EN-API-UO-Salute) · [UO.EmoteAction](EN-API-UO-EmoteAction)

### Filters / Channels

[UO.FilterSpeech](EN-API-UO-FilterSpeech) · [UO.AddChatUserIgnore](EN-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](EN-API-UO-ClearChatUserIgnore) · [UO.GlobalChatActiveChannel](EN-API-UO-GlobalChatActiveChannel) · [UO.GlobalChatChannelsList](EN-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](EN-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](EN-API-UO-GlobalChatLeaveChannel) · [UO.GlobalChatSendMsg](EN-API-UO-GlobalChatSendMsg)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.Say

[Parameters, result and all scenarios](EN-API-UO-Say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[Parameters, result and all scenarios](EN-API-UO-GlobalChatSendMsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```
