[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# Discours et discussion

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Discours des personnages, émotions, canaux de discussion et filtres. L'impression locale des messages dans le client se situe dans le client UI.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Say | [UO.Say](FR-API-UO-Say) |
| SayU | [UO.SayU](FR-API-UO-SayU) |
| UOSay | [UO.UOSay](FR-API-UO-UOSay) |
| Emote | [UO.EmoteAction](FR-API-UO-EmoteAction) · [UO.Bow](FR-API-UO-Bow) · [UO.Salute](FR-API-UO-Salute) |
| Speech Filters | [UO.FilterSpeech](FR-API-UO-FilterSpeech) |
| Global Chat | [UO.GlobalChatSendMsg](FR-API-UO-GlobalChatSendMsg) · [UO.GlobalChatActiveChannel](FR-API-UO-GlobalChatActiveChannel) |
| Channels | [UO.GlobalChatChannelsList](FR-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](FR-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](FR-API-UO-GlobalChatLeaveChannel) |
| Ignore Users | [UO.AddChatUserIgnore](FR-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](FR-API-UO-ClearChatUserIgnore) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Discours

[UO.Say](FR-API-UO-Say) · [UO.SayU](FR-API-UO-SayU) · [UO.UOSay](FR-API-UO-UOSay) · [UO.UOSayColor](FR-API-UO-UOSayColor) · [UO.Msg](FR-API-UO-Msg) · [UO.UOAMessage](FR-API-UO-UOAMessage) · [UO.FixTalk](FR-API-UO-FixTalk)

### Émote

[UO.Bow](FR-API-UO-Bow) · [UO.Salute](FR-API-UO-Salute) · [UO.EmoteAction](FR-API-UO-EmoteAction)

### Filtres / Canaux

[UO.FilterSpeech](FR-API-UO-FilterSpeech) · [UO.AddChatUserIgnore](FR-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](FR-API-UO-ClearChatUserIgnore) · [UO.GlobalChatActiveChannel](FR-API-UO-GlobalChatActiveChannel) · [UO.GlobalChatChannelsList](FR-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](FR-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](FR-API-UO-GlobalChatLeaveChannel) · [UO.GlobalChatSendMsg](FR-API-UO-GlobalChatSendMsg)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.Say

[Paramètres, résultat et tous les scénarios](FR-API-UO-Say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[Paramètres, résultat et tous les scénarios](FR-API-UO-GlobalChatSendMsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```
