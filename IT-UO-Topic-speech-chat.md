[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# Discorso e chat

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Discorso dei personaggi, emozioni, canali di chat e filtri. La stampa locale dei messaggi nel client si trova in Client UI.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Say | [UO.Say](IT-API-UO-Say) |
| SayU | [UO.SayU](IT-API-UO-SayU) |
| UOSay | [UO.UOSay](IT-API-UO-UOSay) |
| Emote | [UO.EmoteAction](IT-API-UO-EmoteAction) · [UO.Bow](IT-API-UO-Bow) · [UO.Salute](IT-API-UO-Salute) |
| Speech Filters | [UO.FilterSpeech](IT-API-UO-FilterSpeech) |
| Global Chat | [UO.GlobalChatSendMsg](IT-API-UO-GlobalChatSendMsg) · [UO.GlobalChatActiveChannel](IT-API-UO-GlobalChatActiveChannel) |
| Channels | [UO.GlobalChatChannelsList](IT-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](IT-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](IT-API-UO-GlobalChatLeaveChannel) |
| Ignore Users | [UO.AddChatUserIgnore](IT-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](IT-API-UO-ClearChatUserIgnore) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Discorso

[UO.Say](IT-API-UO-Say) · [UO.SayU](IT-API-UO-SayU) · [UO.UOSay](IT-API-UO-UOSay) · [UO.UOSayColor](IT-API-UO-UOSayColor) · [UO.Msg](IT-API-UO-Msg) · [UO.UOAMessage](IT-API-UO-UOAMessage) · [UO.FixTalk](IT-API-UO-FixTalk)

### Emozione

[UO.Bow](IT-API-UO-Bow) · [UO.Salute](IT-API-UO-Salute) · [UO.EmoteAction](IT-API-UO-EmoteAction)

### Filtri/Canali

[UO.FilterSpeech](IT-API-UO-FilterSpeech) · [UO.AddChatUserIgnore](IT-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](IT-API-UO-ClearChatUserIgnore) · [UO.GlobalChatActiveChannel](IT-API-UO-GlobalChatActiveChannel) · [UO.GlobalChatChannelsList](IT-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](IT-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](IT-API-UO-GlobalChatLeaveChannel) · [UO.GlobalChatSendMsg](IT-API-UO-GlobalChatSendMsg)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.Say

[Parametri, risultato e tutti gli scenari](IT-API-UO-Say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[Parametri, risultato e tutti gli scenari](IT-API-UO-GlobalChatSendMsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```
