[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Targeting

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

ターゲットカーソルとプリセット応答WaitTargetによる手動応答。期待される目標の設定とアクションの実行は別の操作です。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Target | [UO.Target](JA-API-UO-Target) |
| TargetID | [UO.TargetID](JA-API-UO-TargetID) |
| TargetToObject | [UO.TargetToObject](JA-API-UO-TargetToObject) |
| TargetToTile | [UO.TargetToTile](JA-API-UO-TargetToTile) |
| TargetToXYZ | [UO.TargetToXYZ](JA-API-UO-TargetToXYZ) |
| TargetByResource | [UO.TargetByResource](JA-API-UO-TargetByResource) |
| WaitTarget | [UO.WaitTarget](JA-API-UO-WaitTarget) |
| WaitTargetObject | [UO.WaitTargetObject](JA-API-UO-WaitTargetObject) |
| WaitTargetType | [UO.WaitTargetType](JA-API-UO-WaitTargetType) |
| WaitTargetTile | [UO.WaitTargetTile](JA-API-UO-WaitTargetTile) |
| WaitTargetXYZ | [UO.WaitTargetXYZ](JA-API-UO-WaitTargetXYZ) |
| WaitTargetSelf | [UO.WaitTargetSelf](JA-API-UO-WaitTargetSelf) |
| LastTarget | [UO.LastTarget](JA-API-UO-LastTarget) |
| CancelTarget | [UO.CancelTarget](JA-API-UO-CancelTarget) |
| Client Target Response | [UO.ClientRequestObjectTarget](JA-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](JA-API-UO-ClientRequestTileTarget) · [UO.WaitForClientTargetResponse](JA-API-UO-WaitForClientTargetResponse) · [UO.ClientTargetResponse](JA-API-UO-ClientTargetResponse) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### ターゲット

[UO.Target](JA-API-UO-Target) · [UO.TargetID](JA-API-UO-TargetID) · [UO.Targeting](JA-API-UO-Targeting) · [UO.TargetPresent](JA-API-UO-TargetPresent) · [UO.TargetToObject](JA-API-UO-TargetToObject) · [UO.TargetToTile](JA-API-UO-TargetToTile) · [UO.TargetToXYZ](JA-API-UO-TargetToXYZ) · [UO.TargetByResource](JA-API-UO-TargetByResource) · [UO.LastTarget](JA-API-UO-LastTarget) · [UO.LastTargetX](JA-API-UO-LastTargetX) · [UO.LastTargetY](JA-API-UO-LastTargetY) · [UO.LastTile](JA-API-UO-LastTile) · [UO.TicksTarget](JA-API-UO-TicksTarget)

### Waiting / キャンセル

[UO.WaitTarget](JA-API-UO-WaitTarget) · [UO.WaitTargetObject](JA-API-UO-WaitTargetObject) · [UO.WaitTargetType](JA-API-UO-WaitTargetType) · [UO.WaitTargetObjectType](JA-API-UO-WaitTargetObjectType) · [UO.WaitTargetTile](JA-API-UO-WaitTargetTile) · [UO.WaitTargetXYZ](JA-API-UO-WaitTargetXYZ) · [UO.WaitTargetSelf](JA-API-UO-WaitTargetSelf) · [UO.WaitTargetGround](JA-API-UO-WaitTargetGround) · [UO.WaitTargetLast](JA-API-UO-WaitTargetLast) · [UO.WaitForTarget](JA-API-UO-WaitForTarget) · [UO.IsWaitTargetActive](JA-API-UO-IsWaitTargetActive) · [UO.CancelTarget](JA-API-UO-CancelTarget) · [UO.CancelWaitTarget](JA-API-UO-CancelWaitTarget)

### クライアント Target の応答

[UO.ClientRequestObjectTarget](JA-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](JA-API-UO-ClientRequestTileTarget) · [UO.ClientTargetResponse](JA-API-UO-ClientTargetResponse) · [UO.ClientTargetResponsePresent](JA-API-UO-ClientTargetResponsePresent) · [UO.WaitForClientTargetResponse](JA-API-UO-WaitForClientTargetResponse)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.WaitTargetObject

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-WaitTargetObject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-TargetToXYZ)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
