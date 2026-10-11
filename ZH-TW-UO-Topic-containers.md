[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# 貨櫃

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

閱讀內容，打開並選擇目標容器。關閉或尚未裝載的貨櫃不會向客戶提供完整的物品清單。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Backpack | [UO.Backpack](ZH-TW-API-UO-Backpack) |
| Bank | [UO.ObjAtLayerEx](ZH-TW-API-UO-ObjAtLayerEx) · [UO.OpenContainer](ZH-TW-API-UO-OpenContainer) |
| OpenContainer | [UO.OpenContainer](ZH-TW-API-UO-OpenContainer) |
| LastContainer | [UO.LastContainer](ZH-TW-API-UO-LastContainer) |
| ContainerOf | [UO.ContainerOf](ZH-TW-API-UO-ContainerOf) · [UO.GetParent](ZH-TW-API-UO-GetParent) |
| IsContainer | [UO.IsContainer](ZH-TW-API-UO-IsContainer) |
|嵌套容器 | [UO.GetContent](ZH-TW-API-UO-GetContent) · [UO.FindTypeEx](ZH-TW-API-UO-FindTypeEx) ​​· [UO.FindTypesArrayEx](ZH-TW-API-UO-FindTypesArrayEx) |
| Receiving Container | [UO.SetReceivingContainer](ZH-TW-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](ZH-TW-API-UO-UnsetReceivingContainer) |
| Catch Bag | [UO.SetCatchBag](ZH-TW-API-UO-SetCatchBag) · [UO.UnsetCatchBag](ZH-TW-API-UO-UnsetCatchBag) |
| Container Transfers | [UO.MoveItem](ZH-TW-API-UO-MoveItem) · [UO.MoveItems](ZH-TW-API-UO-MoveItems) · [UO.MassMove](ZH-TW-API-UO-MassMove) · [UO.EmptyContainer](ZH-TW-API-UO-EmptyContainer) |

<a id="все-команды-темы"></a>
## 所有主題命令

### Backpack / Ground

[UO.Backpack](ZH-TW-API-UO-Backpack) · [UO.Ground](ZH-TW-API-UO-Ground)

### OpenContainer

[UO.OpenContainer](ZH-TW-API-UO-OpenContainer)

### LastContainer

[UO.LastContainer](ZH-TW-API-UO-LastContainer)

### ContainerOf

[UO.ContainerOf](ZH-TW-API-UO-ContainerOf) · [UO.GetParent](ZH-TW-API-UO-GetParent) · [UO.ContainerOff](ZH-TW-API-UO-ContainerOff)

### IsContainer

[UO.IsContainer](ZH-TW-API-UO-IsContainer)

### 嵌套容器

[UO.GetContent](ZH-TW-API-UO-GetContent)

### 接收容器

[UO.SetReceivingContainer](ZH-TW-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](ZH-TW-API-UO-UnsetReceivingContainer)

### 抓袋

[UO.SetCatchBag](ZH-TW-API-UO-SetCatchBag) · [UO.UnsetCatchBag](ZH-TW-API-UO-UnsetCatchBag)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.OpenContainer

[參數、結果及所有場景](ZH-TW-API-UO-OpenContainer)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[參數、結果及所有場景](ZH-TW-API-UO-EmptyContainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
