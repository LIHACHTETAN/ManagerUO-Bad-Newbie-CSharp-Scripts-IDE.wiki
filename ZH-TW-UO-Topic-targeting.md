[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Targeting

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

使用目標遊標和預設響應WaitTarget進行手動響應。設定預期目標和執行操作是不同的操作。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Target | [UO.Target](ZH-TW-API-UO-Target) |
| TargetID | [UO.TargetID](ZH-TW-API-UO-TargetID) |
| TargetToObject | [UO.TargetToObject](ZH-TW-API-UO-TargetToObject) |
| TargetToTile | [UO.TargetToTile](ZH-TW-API-UO-TargetToTile) |
| TargetToXYZ | [UO.TargetToXYZ](ZH-TW-API-UO-TargetToXYZ) |
| TargetByResource | [UO.TargetByResource](ZH-TW-API-UO-TargetByResource) |
| WaitTarget | [UO.WaitTarget](ZH-TW-API-UO-WaitTarget) |
| WaitTargetObject | [UO.WaitTargetObject](ZH-TW-API-UO-WaitTargetObject) |
| WaitTargetType | [UO.WaitTargetType](ZH-TW-API-UO-WaitTargetType) |
| WaitTargetTile | [UO.WaitTargetTile](ZH-TW-API-UO-WaitTargetTile) |
| WaitTargetXYZ | [UO.WaitTargetXYZ](ZH-TW-API-UO-WaitTargetXYZ) |
| WaitTargetSelf | [UO.WaitTargetSelf](ZH-TW-API-UO-WaitTargetSelf) |
| LastTarget | [UO.LastTarget](ZH-TW-API-UO-LastTarget) |
| CancelTarget | [UO.CancelTarget](ZH-TW-API-UO-CancelTarget) |
| Client Target Response | [UO.ClientRequestObjectTarget](ZH-TW-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](ZH-TW-API-UO-ClientRequestTileTarget) · [UO.WaitForClientTargetResponse](ZH-TW-API-UO-WaitForClientTargetResponse) · [UO.ClientTargetResponse](ZH-TW-API-UO-ClientTargetResponse) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 目標

[UO.Target](ZH-TW-API-UO-Target) · [UO.TargetID](ZH-TW-API-UO-TargetID) · [UO.Targeting](ZH-TW-API-UO-Targeting) · [UO.TargetPresent](ZH-TW-API-UO-TargetPresent) · [UO.TargetToObject](ZH-TW-API-UO-TargetToObject) · [UO.TargetToTile](ZH-TW-API-UO-TargetToTile) · [UO.TargetToXYZ](ZH-TW-API-UO-TargetToXYZ) · [UO.TargetByResource](ZH-TW-API-UO-TargetByResource) · [UO.LastTarget](ZH-TW-API-UO-LastTarget) · [UO.LastTargetX](ZH-TW-API-UO-LastTargetX) · [UO.LastTargetY](ZH-TW-API-UO-LastTargetY) · [UO.LastTile](ZH-TW-API-UO-LastTile) · [UO.TicksTarget](ZH-TW-API-UO-TicksTarget)

### Waiting / 取消

[UO.WaitTarget](ZH-TW-API-UO-WaitTarget) · [UO.WaitTargetObject](ZH-TW-API-UO-WaitTargetObject) · [UO.WaitTargetType](ZH-TW-API-UO-WaitTargetType) · [UO.WaitTargetObjectType](ZH-TW-API-UO-WaitTargetObjectType) · [UO.WaitTargetTile](ZH-TW-API-UO-WaitTargetTile) · [UO.WaitTargetXYZ](ZH-TW-API-UO-WaitTargetXYZ) · [UO.WaitTargetSelf](ZH-TW-API-UO-WaitTargetSelf) · [UO.WaitTargetGround](ZH-TW-API-UO-WaitTargetGround) · [UO.WaitTargetLast](ZH-TW-API-UO-WaitTargetLast) · [UO.WaitForTarget](ZH-TW-API-UO-WaitForTarget) · [UO.IsWaitTargetActive](ZH-TW-API-UO-IsWaitTargetActive) · [UO.CancelTarget](ZH-TW-API-UO-CancelTarget) · [UO.CancelWaitTarget](ZH-TW-API-UO-CancelWaitTarget)

### 客戶端Target響應

[UO.ClientRequestObjectTarget](ZH-TW-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](ZH-TW-API-UO-ClientRequestTileTarget) · [UO.ClientTargetResponse](ZH-TW-API-UO-ClientTargetResponse) · [UO.ClientTargetResponsePresent](ZH-TW-API-UO-ClientTargetResponsePresent) · [UO.WaitForClientTargetResponse](ZH-TW-API-UO-WaitForClientTargetResponse)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.WaitTargetObject

[參數、結果及所有場景](ZH-TW-API-UO-WaitTargetObject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[參數、結果及所有場景](ZH-TW-API-UO-TargetToXYZ)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
