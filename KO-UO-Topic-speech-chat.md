[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# 음성 및 채팅

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

캐릭터 음성, 감정, 채팅 채널 및 필터. 클라이언트의 로컬 메시지 인쇄는 클라이언트 UI에 있습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Say | [UO.Say](KO-API-UO-Say) |
| SayU | [UO.SayU](KO-API-UO-SayU) |
| UOSay | [UO.UOSay](KO-API-UO-UOSay) |
| Emote | [UO.EmoteAction](KO-API-UO-EmoteAction) · [UO.Bow](KO-API-UO-Bow) · [UO.Salute](KO-API-UO-Salute) |
| Speech Filters | [UO.FilterSpeech](KO-API-UO-FilterSpeech) |
| Global Chat | [UO.GlobalChatSendMsg](KO-API-UO-GlobalChatSendMsg) · [UO.GlobalChatActiveChannel](KO-API-UO-GlobalChatActiveChannel) |
| Channels | [UO.GlobalChatChannelsList](KO-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](KO-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](KO-API-UO-GlobalChatLeaveChannel) |
| Ignore Users | [UO.AddChatUserIgnore](KO-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](KO-API-UO-ClearChatUserIgnore) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 연설

[UO.Say](KO-API-UO-Say) · [UO.SayU](KO-API-UO-SayU) · [UO.UOSay](KO-API-UO-UOSay) · [UO.UOSayColor](KO-API-UO-UOSayColor) · [UO.Msg](KO-API-UO-Msg) · [UO.UOAMessage](KO-API-UO-UOAMessage) · [UO.FixTalk](KO-API-UO-FixTalk)

### 감정 표현

[UO.Bow](KO-API-UO-Bow) · [UO.Salute](KO-API-UO-Salute) · [UO.EmoteAction](KO-API-UO-EmoteAction)

### 필터/채널

[UO.FilterSpeech](KO-API-UO-FilterSpeech) · [UO.AddChatUserIgnore](KO-API-UO-AddChatUserIgnore) · [UO.ClearChatUserIgnore](KO-API-UO-ClearChatUserIgnore) · [UO.GlobalChatActiveChannel](KO-API-UO-GlobalChatActiveChannel) · [UO.GlobalChatChannelsList](KO-API-UO-GlobalChatChannelsList) · [UO.GlobalChatJoinChannel](KO-API-UO-GlobalChatJoinChannel) · [UO.GlobalChatLeaveChannel](KO-API-UO-GlobalChatLeaveChannel) · [UO.GlobalChatSendMsg](KO-API-UO-GlobalChatSendMsg)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.Say

[매개변수, 결과 및 모든 시나리오](KO-API-UO-Say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GlobalChatSendMsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```
