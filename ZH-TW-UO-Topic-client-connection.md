[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# 客戶端與連接

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

連線、世界進入狀態、延遲、伺服器位址和角色清單。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Connect | [UO.Connect](ZH-TW-API-UO-Connect) |
| Disconnect | [UO.Disconnect](ZH-TW-API-UO-Disconnect) |
| Connected | [UO.Connected](ZH-TW-API-UO-Connected) |
| Online | [UO.Online](ZH-TW-API-UO-Online) |
| Ping | [UO.GetPing](ZH-TW-API-UO-GetPing) |
| Server IP | [UO.GameServerIPString](ZH-TW-API-UO-GameServerIPString) |
| Shard Name | [UO.ShardName](ZH-TW-API-UO-ShardName) |
| Shard Path | [UO.ShardPath](ZH-TW-API-UO-ShardPath) |
|人物列表| [UO.GetCharsListForShard](ZH-TW-API-UO-GetCharsListForShard) |
| Resend | [UO.Resend](ZH-TW-API-UO-Resend) |
| CheckLag | [UO.CheckLag](ZH-TW-API-UO-CheckLag) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 聯繫

[UO.Connect](ZH-TW-API-UO-Connect) · [UO.Disconnect](ZH-TW-API-UO-Disconnect) · [UO.Connected](ZH-TW-API-UO-Connected) · [UO.Online](ZH-TW-API-UO-Online) · [UO.IsOnline](ZH-TW-API-UO-IsOnline) · [UO.ConnectedTime](ZH-TW-API-UO-ConnectedTime) · [UO.DisconnectedTime](ZH-TW-API-UO-DisconnectedTime) · [UO.GetPing](ZH-TW-API-UO-GetPing) · [UO.CheckLag](ZH-TW-API-UO-CheckLag) · [UO.GameServerIPString](ZH-TW-API-UO-GameServerIPString) · [UO.ShardName](ZH-TW-API-UO-ShardName) · [UO.ShardPath](ZH-TW-API-UO-ShardPath) · [UO.GetCharsListForShard](ZH-TW-API-UO-GetCharsListForShard) · [UO.Resend](ZH-TW-API-UO-Resend) · [UO.CloseUO](ZH-TW-API-UO-CloseUO)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.Connected

[參數、結果及所有場景](ZH-TW-API-UO-Connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[參數、結果及所有場景](ZH-TW-API-UO-GameServerIPString)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```
