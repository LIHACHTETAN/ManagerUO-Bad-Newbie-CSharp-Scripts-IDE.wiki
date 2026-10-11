[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# クライアントと接続

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

接続、ワールドエントリーステータス、レイテンシー、サーバーアドレス、キャラクターリスト。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Connect | [UO.Connect](JA-API-UO-Connect) |
| Disconnect | [UO.Disconnect](JA-API-UO-Disconnect) |
| Connected | [UO.Connected](JA-API-UO-Connected) |
| Online | [UO.Online](JA-API-UO-Online) |
| Ping | [UO.GetPing](JA-API-UO-GetPing) |
| Server IP | [UO.GameServerIPString](JA-API-UO-GameServerIPString) |
| Shard Name | [UO.ShardName](JA-API-UO-ShardName) |
| Shard Path | [UO.ShardPath](JA-API-UO-ShardPath) |
|キャラクターリスト | [UO.GetCharsListForShard](JA-API-UO-GetCharsListForShard) |
| Resend | [UO.Resend](JA-API-UO-Resend) |
| CheckLag | [UO.CheckLag](JA-API-UO-CheckLag) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 繋がり

[UO.Connect](JA-API-UO-Connect) · [UO.Disconnect](JA-API-UO-Disconnect) · [UO.Connected](JA-API-UO-Connected) · [UO.Online](JA-API-UO-Online) · [UO.IsOnline](JA-API-UO-IsOnline) · [UO.ConnectedTime](JA-API-UO-ConnectedTime) · [UO.DisconnectedTime](JA-API-UO-DisconnectedTime) · [UO.GetPing](JA-API-UO-GetPing) · [UO.CheckLag](JA-API-UO-CheckLag) · [UO.GameServerIPString](JA-API-UO-GameServerIPString) · [UO.ShardName](JA-API-UO-ShardName) · [UO.ShardPath](JA-API-UO-ShardPath) · [UO.GetCharsListForShard](JA-API-UO-GetCharsListForShard) · [UO.Resend](JA-API-UO-Resend) · [UO.CloseUO](JA-API-UO-CloseUO)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.Connected

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-Connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GameServerIPString)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```
