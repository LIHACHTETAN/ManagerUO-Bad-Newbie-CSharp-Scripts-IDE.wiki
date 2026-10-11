[Українська](UO-Topic-containers) · [Русский](RU-UO-Topic-containers) · [English](EN-UO-Topic-containers) · [Deutsch](DE-UO-Topic-containers) · [Français](FR-UO-Topic-containers) · [Italiano](IT-UO-Topic-containers) · [Español](ES-UO-Topic-containers) · [繁體中文](ZH-TW-UO-Topic-containers) · [日本語](JA-UO-Topic-containers) · [한국어](KO-UO-Topic-containers)

# 컨테이너

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

내용을 읽고 대상 컨테이너를 열고 선택합니다. 닫혀 있거나 아직 로드되지 않은 컨테이너는 클라이언트에게 전체 항목 목록을 제공하지 않습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Backpack | [UO.Backpack](KO-API-UO-Backpack) |
| Bank | [UO.ObjAtLayerEx](KO-API-UO-ObjAtLayerEx) · [UO.OpenContainer](KO-API-UO-OpenContainer) |
| OpenContainer | [UO.OpenContainer](KO-API-UO-OpenContainer) |
| LastContainer | [UO.LastContainer](KO-API-UO-LastContainer) |
| ContainerOf | [UO.ContainerOf](KO-API-UO-ContainerOf) · [UO.GetParent](KO-API-UO-GetParent) |
| IsContainer | [UO.IsContainer](KO-API-UO-IsContainer) |
| 중첩된 컨테이너 | [UO.GetContent](KO-API-UO-GetContent) · [UO.FindTypeEx](KO-API-UO-FindTypeEx) · [UO.FindTypesArrayEx](KO-API-UO-FindTypesArrayEx) |
| Receiving Container | [UO.SetReceivingContainer](KO-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](KO-API-UO-UnsetReceivingContainer) |
| Catch Bag | [UO.SetCatchBag](KO-API-UO-SetCatchBag) · [UO.UnsetCatchBag](KO-API-UO-UnsetCatchBag) |
| Container Transfers | [UO.MoveItem](KO-API-UO-MoveItem) · [UO.MoveItems](KO-API-UO-MoveItems) · [UO.MassMove](KO-API-UO-MassMove) · [UO.EmptyContainer](KO-API-UO-EmptyContainer) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### Backpack / Ground

[UO.Backpack](KO-API-UO-Backpack) · [UO.Ground](KO-API-UO-Ground)

### OpenContainer

[UO.OpenContainer](KO-API-UO-OpenContainer)

### LastContainer

[UO.LastContainer](KO-API-UO-LastContainer)

### ContainerOf

[UO.ContainerOf](KO-API-UO-ContainerOf) · [UO.GetParent](KO-API-UO-GetParent) · [UO.ContainerOff](KO-API-UO-ContainerOff)

### IsContainer

[UO.IsContainer](KO-API-UO-IsContainer)

### 중첩된 컨테이너

[UO.GetContent](KO-API-UO-GetContent)

### 컨테이너 수령

[UO.SetReceivingContainer](KO-API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](KO-API-UO-UnsetReceivingContainer)

### 캐치백

[UO.SetCatchBag](KO-API-UO-SetCatchBag) · [UO.UnsetCatchBag](KO-API-UO-UnsetCatchBag)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.OpenContainer

[매개변수, 결과 및 모든 시나리오](KO-API-UO-OpenContainer)

```csharp
UO.OpenContainer("lasttarget");
```

### UO.EmptyContainer

[매개변수, 결과 및 모든 시나리오](KO-API-UO-EmptyContainer)

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
