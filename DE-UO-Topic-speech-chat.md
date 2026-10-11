[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# Sprache und Chat

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Charaktersprache, Emotionen, Chatkanäle und Filter. Der lokale Nachrichtendruck im Client befindet sich im Client UI.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Say | [UO.Say](DE-API-UO-Say) |
| SayU | [UO.SayU](DE-API-UO-SayU) |
| UOSay | [UO.UOSay](DE-API-UO-UOSay) |
| Emote | [UO.EmoteAction](DE-API-UO-EmoteAction) · [UO.Bow](DE-API-UO-Bow) · [UO.Salute](DE-API-UO-Salute) |
| Speech Filters | [UO.FilterSpeech](DE-API-UO-FilterSpeech) |
| Global Chat | [UO.GlobalChatSendMsg](DE-API-UO-GlobalChatSendMsg) · [UO.GlobalChatActiveChannel](DE-API-UO-GlobalChatActiveChannel) |
| Channels | [UO.GlobalChatChannelsList](DE-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](DE-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](DE-API-UO-GlobalChatLeaveChannel) |
| Ignore Users | [UO.AddChatUserIgnore](DE-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](DE-API-UO-ClearChatUserIgnore) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Rede

[UO.Say](DE-API-UO-Say) · [UO.SayU](DE-API-UO-SayU) · [UO.UOSay](DE-API-UO-UOSay) · [UO.UOSayColor](DE-API-UO-UOSayColor) · [UO.Msg](DE-API-UO-Msg) · [UO.UOAMessage](DE-API-UO-UOAMessage) · [UO.FixTalk](DE-API-UO-FixTalk)

### Emote

[UO.Bow](DE-API-UO-Bow) · [UO.Salute](DE-API-UO-Salute) · [UO.EmoteAction](DE-API-UO-EmoteAction)

### Filter / Kanäle

[UO.FilterSpeech](DE-API-UO-FilterSpeech) · [UO.AddChatUserIgnore](DE-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](DE-API-UO-ClearChatUserIgnore) · [UO.GlobalChatActiveChannel](DE-API-UO-GlobalChatActiveChannel) · [UO.GlobalChatChannelsList](DE-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](DE-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](DE-API-UO-GlobalChatLeaveChannel) · [UO.GlobalChatSendMsg](DE-API-UO-GlobalChatSendMsg)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.Say

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-Say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GlobalChatSendMsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```
