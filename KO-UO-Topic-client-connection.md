[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# 클라이언트 및 연결

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

연결, 월드 입장 상태, 대기 시간, 서버 주소 및 캐릭터 목록입니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Connect | [UO.Connect](KO-API-UO-Connect) |
| Disconnect | [UO.Disconnect](KO-API-UO-Disconnect) |
| Connected | [UO.Connected](KO-API-UO-Connected) |
| Online | [UO.Online](KO-API-UO-Online) |
| Ping | [UO.GetPing](KO-API-UO-GetPing) |
| Server IP | [UO.GameServerIPString](KO-API-UO-GameServerIPString) |
| Shard Name | [UO.ShardName](KO-API-UO-ShardName) |
| Shard Path | [UO.ShardPath](KO-API-UO-ShardPath) |
| 캐릭터 목록 | [UO.GetCharsListForShard](KO-API-UO-GetCharsListForShard) |
| Resend | [UO.Resend](KO-API-UO-Resend) |
| CheckLag | [UO.CheckLag](KO-API-UO-CheckLag) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 연결

[UO.Connect](KO-API-UO-Connect) · [UO.Disconnect](KO-API-UO-Disconnect) · [UO.Connected](KO-API-UO-Connected) · [UO.Online](KO-API-UO-Online) · [UO.IsOnline](KO-API-UO-IsOnline) · [UO.ConnectedTime](KO-API-UO-ConnectedTime) · [UO.DisconnectedTime](KO-API-UO-DisconnectedTime) · [UO.GetPing](KO-API-UO-GetPing) · [UO.CheckLag](KO-API-UO-CheckLag) · [UO.GameServerIPString](KO-API-UO-GameServerIPString) · [UO.ShardName](KO-API-UO-ShardName) · [UO.ShardPath](KO-API-UO-ShardPath) · [UO.GetCharsListForShard](KO-API-UO-GetCharsListForShard) · [UO.Resend](KO-API-UO-Resend) · [UO.CloseUO](KO-API-UO-CloseUO)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.Connected

[매개변수, 결과 및 모든 시나리오](KO-API-UO-Connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GameServerIPString)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```
