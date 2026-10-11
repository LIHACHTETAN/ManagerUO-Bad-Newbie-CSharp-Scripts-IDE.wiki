[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# 演講與聊天

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

角色言語、情緒、聊天頻道和過濾器。客戶端本機訊息列印位於ClientUI。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Say | [UO.Say](ZH-TW-API-UO-Say) |
| SayU | [UO.SayU](ZH-TW-API-UO-SayU) |
| UOSay | [UO.UOSay](ZH-TW-API-UO-UOSay) |
| Emote | [UO.EmoteAction](ZH-TW-API-UO-EmoteAction) · [UO.Bow](ZH-TW-API-UO-Bow) · [UO.Salute](ZH-TW-API-UO-Salute) |
| Speech Filters | [UO.FilterSpeech](ZH-TW-API-UO-FilterSpeech) |
| Global Chat | [UO.GlobalChatSendMsg](ZH-TW-API-UO-GlobalChatSendMsg) · [UO.GlobalChatActiveChannel](ZH-TW-API-UO-GlobalChatActiveChannel) |
| Channels | [UO.GlobalChatChannelsList](ZH-TW-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](ZH-TW-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](ZH-TW-API-UO-GlobalChatLeaveChannel) |
| Ignore Users | [UO.AddChatUserIgnore](ZH-TW-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](ZH-TW-API-UO-ClearChatUserIgnore) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 演講

[UO.Say](ZH-TW-API-UO-Say) · [UO.SayU](ZH-TW-API-UO-SayU) · [UO.UOSay](ZH-TW-API-UO-UOSay) · [UO.UOSayColor](ZH-TW-API-UO-UOSayColor) · [UO.Msg](ZH-TW-API-UO-Msg) · [UO.UOAMessage](ZH-TW-API-UO-UOAMessage) · [UO.FixTalk](ZH-TW-API-UO-FixTalk)

### 表情

[UO.Bow](ZH-TW-API-UO-Bow) · [UO.Salute](ZH-TW-API-UO-Salute) · [UO.EmoteAction](ZH-TW-API-UO-EmoteAction)

### 過濾器/通道

[UO.FilterSpeech](ZH-TW-API-UO-FilterSpeech) · [UO.AddChatUserIgnore](ZH-TW-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](ZH-TW-API-UO-ClearChatUserIgnore) · [UO.GlobalChatActiveChannel](ZH-TW-API-UO-GlobalChatActiveChannel) · [UO.GlobalChatChannelsList](ZH-TW-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](ZH-TW-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](ZH-TW-API-UO-GlobalChatLeaveChannel) · [UO.GlobalChatSendMsg](ZH-TW-API-UO-GlobalChatSendMsg)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.Say

[參數、結果及所有場景](ZH-TW-API-UO-Say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[參數、結果及所有場景](ZH-TW-API-UO-GlobalChatSendMsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```
