[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# スピーチ＆チャット

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

キャラクターのスピーチ、感情、チャットチャンネル、フィルター。クライアントでのローカル メッセージ印刷は、クライアント UI にあります。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Say | [UO.Say](JA-API-UO-Say) |
| SayU | [UO.SayU](JA-API-UO-SayU) |
| UOSay | [UO.UOSay](JA-API-UO-UOSay) |
| Emote | [UO.EmoteAction](JA-API-UO-EmoteAction) · [UO.Bow](JA-API-UO-Bow) · [UO.Salute](JA-API-UO-Salute) |
| Speech Filters | [UO.FilterSpeech](JA-API-UO-FilterSpeech) |
| Global Chat | [UO.GlobalChatSendMsg](JA-API-UO-GlobalChatSendMsg) · [UO.GlobalChatActiveChannel](JA-API-UO-GlobalChatActiveChannel) |
| Channels | [UO.GlobalChatChannelsList](JA-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](JA-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](JA-API-UO-GlobalChatLeaveChannel) |
| Ignore Users | [UO.AddChatUserIgnore](JA-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](JA-API-UO-ClearChatUserIgnore) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### スピーチ

[UO.Say](JA-API-UO-Say) · [UO.SayU](JA-API-UO-SayU) · [UO.UOSay](JA-API-UO-UOSay) · [UO.UOSayColor](JA-API-UO-UOSayColor) · [UO.Msg](JA-API-UO-Msg) · [UO.UOAMessage](JA-API-UO-UOAMessage) · [UO.FixTalk](JA-API-UO-FixTalk)

### エモート

[UO.Bow](JA-API-UO-Bow) · [UO.Salute](JA-API-UO-Salute) · [UO.EmoteAction](JA-API-UO-EmoteAction)

### フィルター/チャンネル

[UO.FilterSpeech](JA-API-UO-FilterSpeech) · [UO.AddChatUserIgnore](JA-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](JA-API-UO-ClearChatUserIgnore) · [UO.GlobalChatActiveChannel](JA-API-UO-GlobalChatActiveChannel) · [UO.GlobalChatChannelsList](JA-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](JA-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](JA-API-UO-GlobalChatLeaveChannel) · [UO.GlobalChatSendMsg](JA-API-UO-GlobalChatSendMsg)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.Say

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-Say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GlobalChatSendMsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```
