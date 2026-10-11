[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# Habla y chat

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Discurso de personajes, emociones, canales de chat y filtros. La impresión de mensajes locales en el cliente se encuentra en Cliente UI.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Say | [UO.Say](ES-API-UO-Say) |
| SayU | [UO.SayU](ES-API-UO-SayU) |
| UOSay | [UO.UOSay](ES-API-UO-UOSay) |
| Emote | [UO.EmoteAction](ES-API-UO-EmoteAction) · [UO.Bow](ES-API-UO-Bow) · [UO.Salute](ES-API-UO-Salute) |
| Speech Filters | [UO.FilterSpeech](ES-API-UO-FilterSpeech) |
| Global Chat | [UO.GlobalChatSendMsg](ES-API-UO-GlobalChatSendMsg) · [UO.GlobalChatActiveChannel](ES-API-UO-GlobalChatActiveChannel) |
| Channels | [UO.GlobalChatChannelsList](ES-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](ES-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](ES-API-UO-GlobalChatLeaveChannel) |
| Ignore Users | [UO.AddChatUserIgnore](ES-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](ES-API-UO-ClearChatUserIgnore) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Discurso

[UO.Say](ES-API-UO-Say) · [UO.SayU](ES-API-UO-SayU) · [UO.UOSay](ES-API-UO-UOSay) · [UO.UOSayColor](ES-API-UO-UOSayColor) · [UO.Msg](ES-API-UO-Msg) · [UO.UOAMessage](ES-API-UO-UOAMessage) · [UO.FixTalk](ES-API-UO-FixTalk)

### Ser emocionado

[UO.Bow](ES-API-UO-Bow) · [UO.Salute](ES-API-UO-Salute) · [UO.EmoteAction](ES-API-UO-EmoteAction)

### Filtros / Canales

[UO.FilterSpeech](ES-API-UO-FilterSpeech) · [UO.AddChatUserIgnore](ES-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](ES-API-UO-ClearChatUserIgnore) · [UO.GlobalChatActiveChannel](ES-API-UO-GlobalChatActiveChannel) · [UO.GlobalChatChannelsList](ES-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](ES-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](ES-API-UO-GlobalChatLeaveChannel) · [UO.GlobalChatSendMsg](ES-API-UO-GlobalChatSendMsg)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.Say

[Parámetros, resultado y todos los escenarios](ES-API-UO-Say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[Parámetros, resultado y todos los escenarios](ES-API-UO-GlobalChatSendMsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```
