[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# コンテナ

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

内容を読み、宛先コンテナを開いて選択します。閉じられたコンテナまたはまだロードされていないコンテナは、クライアントにアイテムの完全なリストを提供しません。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Backpack | [UO.Backpack](JA-API-UO-Backpack) |
| Bank | [UO.ObjAtLayerEx](JA-API-UO-ObjAtLayerEx) · [UO.OpenContainer](JA-API-UO-OpenContainer) |
| OpenContainer | [UO.OpenContainer](JA-API-UO-OpenContainer) |
| LastContainer | [UO.LastContainer](JA-API-UO-LastContainer) |
| ContainerOf | [UO.ContainerOf](JA-API-UO-ContainerOf) · [UO.GetParent](JA-API-UO-GetParent) |
| IsContainer | [UO.IsContainer](JA-API-UO-IsContainer) |
|ネストされたコンテナ | [UO.GetContent](JA-API-UO-GetContent) · [UO.FindTypeEx](JA-API-UO-FindTypeEx) ​​· [UO.FindTypesArrayEx](JA-API-UO-FindTypesArrayEx) |
| Receiving Container | [UO.SetReceivingContainer](JA-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](JA-API-UO-UnsetReceivingContainer) |
| Catch Bag | [UO.SetCatchBag](JA-API-UO-SetCatchBag) · [UO.UnsetCatchBag](JA-API-UO-UnsetCatchBag) |
| Container Transfers | [UO.MoveItem](JA-API-UO-MoveItem) · [UO.MoveItems](JA-API-UO-MoveItems) · [UO.MassMove](JA-API-UO-MassMove) · [UO.EmptyContainer](JA-API-UO-EmptyContainer) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### Backpack / Ground

[UO.Backpack](JA-API-UO-Backpack) · [UO.Ground](JA-API-UO-Ground)

### OpenContainer

[UO.OpenContainer](JA-API-UO-OpenContainer)

### LastContainer

[UO.LastContainer](JA-API-UO-LastContainer)

### ContainerOf

[UO.ContainerOf](JA-API-UO-ContainerOf) · [UO.GetParent](JA-API-UO-GetParent) · [UO.ContainerOff](JA-API-UO-ContainerOff)

### IsContainer

[UO.IsContainer](JA-API-UO-IsContainer)

### ネストされたコンテナ

[UO.GetContent](JA-API-UO-GetContent)

### 受入容器

[UO.SetReceivingContainer](JA-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](JA-API-UO-UnsetReceivingContainer)

### キャッチバッグ

[UO.SetCatchBag](JA-API-UO-SetCatchBag) · [UO.UnsetCatchBag](JA-API-UO-UnsetCatchBag)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.OpenContainer

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-OpenContainer)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-EmptyContainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
