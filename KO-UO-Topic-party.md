[Українська](UO-Topic-party) · [Русский](RU-UO-Topic-party) · [English](EN-UO-Topic-party) · [Deutsch](DE-UO-Topic-party) · [Français](FR-UO-Topic-party) · [Italiano](IT-UO-Topic-party) · [Español](ES-UO-Topic-party) · [繁體中文](ZH-TW-UO-Topic-party) · [日本語](JA-UO-Topic-party) · [한국어](KO-UO-Topic-party)

# 파티

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

그룹 초대, 회원, 종료 및 메시지. 이러한 거래는 일반적인 연설 및 상업적 거래와 다릅니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| InParty | [UO.InParty](KO-API-UO-InParty) |
| Invite | [UO.InviteToParty](KO-API-UO-InviteToParty) |
| Accept | [UO.PartyAcceptInvite](KO-API-UO-PartyAcceptInvite) |
| Decline | [UO.PartyDeclineInvite](KO-API-UO-PartyDeclineInvite) |
| Leave | [UO.PartyLeave](KO-API-UO-PartyLeave) |
| Remove Member | [UO.RemoveFromParty](KO-API-UO-RemoveFromParty) |
| Members List | [UO.PartyMembersList](KO-API-UO-PartyMembersList) |
| PartySay | [UO.PartySay](KO-API-UO-PartySay) |
| 비공개 파티 메시지 | [UO.PartyPrivateMessageTo](KO-API-UO-PartyPrivateMessageTo) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 파티

[UO.InParty](KO-API-UO-InParty) · [UO.InviteToParty](KO-API-UO-InviteToParty) · [UO.PartyAcceptInvite](KO-API-UO-PartyAcceptInvite) · [UO.PartyDeclineInvite](KO-API-UO-PartyDeclineInvite) · [UO.PartyLeave](KO-API-UO-PartyLeave) · [UO.RemoveFromParty](KO-API-UO-RemoveFromParty) · [UO.PartyMembersList](KO-API-UO-PartyMembersList) · [UO.PartyCanLootMe](KO-API-UO-PartyCanLootMe) · [UO.PartySay](KO-API-UO-PartySay) · [UO.PartyPrivateMessageTo](KO-API-UO-PartyPrivateMessageTo)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.PartyMembersList

[매개변수, 결과 및 모든 시나리오](KO-API-UO-PartyMembersList)

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### UO.PartySay

[매개변수, 결과 및 모든 시나리오](KO-API-UO-PartySay)

```csharp
UO.PartySay("Ready");
```
