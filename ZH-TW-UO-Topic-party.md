[Українська](UO-Topic-party) · [Русский](RU-UO-Topic-party) · [English](EN-UO-Topic-party) · [Deutsch](DE-UO-Topic-party) · [Français](FR-UO-Topic-party) · [Italiano](IT-UO-Topic-party) · [Español](ES-UO-Topic-party) · [繁體中文](ZH-TW-UO-Topic-party) · [日本語](JA-UO-Topic-party) · [한국어](KO-UO-Topic-party)

# 隊伍

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

群組邀請、成員、退出和訊息。這些交易不同於一般的言語和商業交換。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| InParty | [UO.InParty](ZH-TW-API-UO-InParty) |
| Invite | [UO.InviteToParty](ZH-TW-API-UO-InviteToParty) |
| Accept | [UO.PartyAcceptInvite](ZH-TW-API-UO-PartyAcceptInvite) |
| Decline | [UO.PartyDeclineInvite](ZH-TW-API-UO-PartyDeclineInvite) |
| Leave | [UO.PartyLeave](ZH-TW-API-UO-PartyLeave) |
| Remove Member | [UO.RemoveFromParty](ZH-TW-API-UO-RemoveFromParty) |
| Members List | [UO.PartyMembersList](ZH-TW-API-UO-PartyMembersList) |
| PartySay | [UO.PartySay](ZH-TW-API-UO-PartySay) |
|私人聚會留言 | [UO.PartyPrivateMessageTo](ZH-TW-API-UO-PartyPrivateMessageTo) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 派對

[UO.InParty](ZH-TW-API-UO-InParty) · [UO.InviteToParty](ZH-TW-API-UO-InviteToParty) · [UO.PartyAcceptInvite](ZH-TW-API-UO-PartyAcceptInvite) · [UO.PartyDeclineInvite](ZH-TW-API-UO-PartyDeclineInvite) · [UO.PartyLeave](ZH-TW-API-UO-PartyLeave) · [UO.RemoveFromParty](ZH-TW-API-UO-RemoveFromParty) · [UO.PartyMembersList](ZH-TW-API-UO-PartyMembersList) · [UO.PartyCanLootMe](ZH-TW-API-UO-PartyCanLootMe) · [UO.PartySay](ZH-TW-API-UO-PartySay) · [UO.PartyPrivateMessageTo](ZH-TW-API-UO-PartyPrivateMessageTo)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.PartyMembersList

[參數、結果及所有場景](ZH-TW-API-UO-PartyMembersList)

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### UO.PartySay

[參數、結果及所有場景](ZH-TW-API-UO-PartySay)

```csharp
UO.PartySay("Ready");
```
