[Українська](UO-Topic-party) · [Русский](RU-UO-Topic-party) · [English](EN-UO-Topic-party) · [Deutsch](DE-UO-Topic-party) · [Français](FR-UO-Topic-party) · [Italiano](IT-UO-Topic-party) · [Español](ES-UO-Topic-party) · [繁體中文](ZH-TW-UO-Topic-party) · [日本語](JA-UO-Topic-party) · [한국어](KO-UO-Topic-party)

# パーティー

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

グループの招待状、メンバー、終了、メッセージ。これらの取引は、一般的な言論や商業取引とは異なります。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| InParty | [UO.InParty](JA-API-UO-InParty) |
| Invite | [UO.InviteToParty](JA-API-UO-InviteToParty) |
| Accept | [UO.PartyAcceptInvite](JA-API-UO-PartyAcceptInvite) |
| Decline | [UO.PartyDeclineInvite](JA-API-UO-PartyDeclineInvite) |
| Leave | [UO.PartyLeave](JA-API-UO-PartyLeave) |
| Remove Member | [UO.RemoveFromParty](JA-API-UO-RemoveFromParty) |
| Members List | [UO.PartyMembersList](JA-API-UO-PartyMembersList) |
| PartySay | [UO.PartySay](JA-API-UO-PartySay) |
|プライベートパーティーメッセージ | [UO.PartyPrivateMessageTo](JA-API-UO-PartyPrivateMessageTo) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### パーティー

[UO.InParty](JA-API-UO-InParty) · [UO.InviteToParty](JA-API-UO-InviteToParty) · [UO.PartyAcceptInvite](JA-API-UO-PartyAcceptInvite) · [UO.PartyDeclineInvite](JA-API-UO-PartyDeclineInvite) · [UO.PartyLeave](JA-API-UO-PartyLeave) · [UO.RemoveFromParty](JA-API-UO-RemoveFromParty) · [UO.PartyMembersList](JA-API-UO-PartyMembersList) · [UO.PartyCanLootMe](JA-API-UO-PartyCanLootMe) · [UO.PartySay](JA-API-UO-PartySay) · [UO.PartyPrivateMessageTo](JA-API-UO-PartyPrivateMessageTo)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.PartyMembersList

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-PartyMembersList)

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### UO.PartySay

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-PartySay)

```csharp
UO.PartySay("Ready");
```
