[Українська](UO-Topic-items) · [Русский](RU-UO-Topic-items) · [English](EN-UO-Topic-items) · [Deutsch](DE-UO-Topic-items) · [Français](FR-UO-Topic-items) · [Italiano](IT-UO-Topic-items) · [Español](ES-UO-Topic-items) · [繁體中文](ZH-TW-UO-Topic-items) · [日本語](JA-UO-Topic-items) · [한국어](KO-UO-Topic-items)

# 物品

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

物件的屬性、使用和轉移。 Serial選擇一個特定的項目； type/graphic 選擇視圖。堆疊單元的傳輸和傳輸的項目數量具有不同的參數。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Item Properties | [UO.GetSerial](ZH-TW-API-UO-GetSerial) · [UO.GetType](ZH-TW-API-UO-GetType) · [UO.GetGraphic](ZH-TW-API-UO-GetGraphic) · [UO.GetColor](ZH-TW-API-UO-GetColor) · [UO.GetQuantity](ZH-TW-API-UO-GetQuantity) · [UO.GetName](ZH-TW-API-UO-GetName) · [UO.GetTooltip](ZH-TW-API-UO-GetTooltip) · [UO.ContainerOf](ZH-TW-API-UO-ContainerOf) · [UO.GetParent](ZH-TW-API-UO-GetParent) · [UO.GetLayer](ZH-TW-API-UO-GetLayer) · [UO.IsMovable](ZH-TW-API-UO-IsMovable) · [UO.GetX](ZH-TW-API-UO-GetX) · [UO.GetY](ZH-TW-API-UO-GetY) · [UO.GetZ](ZH-TW-API-UO-GetZ) |
| 尋找物品 | [UO.FindType](ZH-TW-API-UO-FindType) · [UO.FindTypeEx](ZH-TW-API-UO-FindTypeEx) · [UO.FindTypesArrayEx](ZH-TW-API-UO-FindTypesArrayEx) · [UO.FindItem](ZH-TW-API-UO-FindItem) · [UO.FindAnyType](ZH-TW-API-UO-FindAnyType) · [UO.FindAtCoord](ZH-TW-API-UO-FindAtCoord) · [UO.FindList](ZH-TW-API-UO-FindList) · [UO.FindDistance](ZH-TW-API-UO-FindDistance) · [UO.FindVertical](ZH-TW-API-UO-FindVertical) |
| 使用物品 | [UO.UseObject](ZH-TW-API-UO-UseObject) · [UO.UseType](ZH-TW-API-UO-UseType) · [UO.UseFromGround](ZH-TW-API-UO-UseFromGround) · [UO.UseWorldObject](ZH-TW-API-UO-UseWorldObject) · [UO.UseItemOnMobile](ZH-TW-API-UO-UseItemOnMobile) |
| Moving 項目 | [UO.Grab](ZH-TW-API-UO-Grab) · [UO.Drag](ZH-TW-API-UO-Drag) · [UO.Drop](ZH-TW-API-UO-Drop) · [UO.MoveItem](ZH-TW-API-UO-MoveItem) · [UO.MoveItems](ZH-TW-API-UO-MoveItems) · [UO.MassMove](ZH-TW-API-UO-MassMove) · [UO.EmptyContainer](ZH-TW-API-UO-EmptyContainer) |
| Ground 物品 | [UO.GetWorldItems](ZH-TW-API-UO-GetWorldItems) · [UO.FindType](ZH-TW-API-UO-FindType) · [UO.CountGround](ZH-TW-API-UO-CountGround) · [UO.MoveItem](ZH-TW-API-UO-MoveItem) |
|貨櫃專案| [UO.GetContent](ZH-TW-API-UO-GetContent) · [UO.FindTypeEx](ZH-TW-API-UO-FindTypeEx) ​​· [UO.OpenContainer](ZH-TW-API-UO-OpenContainer) |
|仿冒/顧客物品 | [UO.MakeFakeItem](ZH-TW-API-UO-MakeFakeItem) · [UO.DeleteObject](ZH-TW-API-UO-DeleteObject) ​​|
| Dye | [UO.Dye](ZH-TW-API-UO-Dye) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 項目屬性

[UO.Exists](ZH-TW-API-UO-Exists) · [UO.IsObjectExists](ZH-TW-API-UO-IsObjectExists) · [UO.GetSerial](ZH-TW-API-UO-GetSerial) · [UO.GetType](ZH-TW-API-UO-GetType) · [UO.GetGraphic](ZH-TW-API-UO-GetGraphic) · [UO.GetColor](ZH-TW-API-UO-GetColor) · [UO.GetQuantity](ZH-TW-API-UO-GetQuantity) · [UO.Name](ZH-TW-API-UO-Name) · [UO.GetName](ZH-TW-API-UO-GetName) · [UO.GetAltName](ZH-TW-API-UO-GetAltName) · [UO.GetTooltip](ZH-TW-API-UO-GetTooltip) · [UO.GetTooltipRec](ZH-TW-API-UO-GetTooltipRec) · [UO.GetLayer](ZH-TW-API-UO-GetLayer) · [UO.GetLocked](ZH-TW-API-UO-GetLocked) · [UO.IsMovable](ZH-TW-API-UO-IsMovable) · [UO.GetFlags](ZH-TW-API-UO-GetFlags) · [UO.ReceiveObjectName](ZH-TW-API-UO-ReceiveObjectName) · [UO.UpdateObject](ZH-TW-API-UO-UpdateObject)

### 使用物品

[UO.UseObject](ZH-TW-API-UO-UseObject) · [UO.UseType](ZH-TW-API-UO-UseType) · [UO.UseFromGround](ZH-TW-API-UO-UseFromGround) · [UO.UseWorldObject](ZH-TW-API-UO-UseWorldObject) · [UO.UseItemOnMobile](ZH-TW-API-UO-UseItemOnMobile) · [UO.ClickOnObject](ZH-TW-API-UO-ClickOnObject) · [UO.TicksUse](ZH-TW-API-UO-TicksUse)

### Moving 物品

[UO.Grab](ZH-TW-API-UO-Grab) · [UO.Drag](ZH-TW-API-UO-Drag) · [UO.DragItem](ZH-TW-API-UO-DragItem) · [UO.Drop](ZH-TW-API-UO-Drop) · [UO.DropHere](ZH-TW-API-UO-DropHere) · [UO.DropItem](ZH-TW-API-UO-DropItem) · [UO.MoveItem](ZH-TW-API-UO-MoveItem) · [UO.MoveItems](ZH-TW-API-UO-MoveItems) · [UO.MassMove](ZH-TW-API-UO-MassMove) · [UO.EmptyContainer](ZH-TW-API-UO-EmptyContainer) · [UO.DropDelay](ZH-TW-API-UO-DropDelay) · [UO.DropCheckCoord](ZH-TW-API-UO-DropCheckCoord) · [UO.Picking](ZH-TW-API-UO-Picking)

### 假貨/顧客物品

[UO.MakeFakeItem](ZH-TW-API-UO-MakeFakeItem) · [UO.DeleteObject](ZH-TW-API-UO-DeleteObject)

### Dye

[UO.Dye](ZH-TW-API-UO-Dye)

### 儲存的對象

[UO.AddObject](ZH-TW-API-UO-AddObject) · [UO.AddType](ZH-TW-API-UO-AddType) · [UO.EasyObject](ZH-TW-API-UO-EasyObject) · [UO.UserObject](ZH-TW-API-UO-UserObject) · [UO.LastObject](ZH-TW-API-UO-LastObject) · [UO.Forget](ZH-TW-API-UO-Forget)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.MoveItem

[參數、結果及所有場景](ZH-TW-API-UO-MoveItem)

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### UO.MassMove

[參數、結果及所有場景](ZH-TW-API-UO-MassMove)

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```
