[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Targeting

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

대상 커서 및 사전 설정된 응답을 사용한 수동 응답 WaitTarget. 예상 목표를 설정하는 것과 작업을 수행하는 것은 별개의 작업입니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Target | [UO.Target](KO-API-UO-Target) |
| TargetID | [UO.TargetID](KO-API-UO-TargetID) |
| TargetToObject | [UO.TargetToObject](KO-API-UO-TargetToObject) |
| TargetToTile | [UO.TargetToTile](KO-API-UO-TargetToTile) |
| TargetToXYZ | [UO.TargetToXYZ](KO-API-UO-TargetToXYZ) |
| TargetByResource | [UO.TargetByResource](KO-API-UO-TargetByResource) |
| WaitTarget | [UO.WaitTarget](KO-API-UO-WaitTarget) |
| WaitTargetObject | [UO.WaitTargetObject](KO-API-UO-WaitTargetObject) |
| WaitTargetType | [UO.WaitTargetType](KO-API-UO-WaitTargetType) |
| WaitTargetTile | [UO.WaitTargetTile](KO-API-UO-WaitTargetTile) |
| WaitTargetXYZ | [UO.WaitTargetXYZ](KO-API-UO-WaitTargetXYZ) |
| WaitTargetSelf | [UO.WaitTargetSelf](KO-API-UO-WaitTargetSelf) |
| LastTarget | [UO.LastTarget](KO-API-UO-LastTarget) |
| CancelTarget | [UO.CancelTarget](KO-API-UO-CancelTarget) |
| Client Target Response | [UO.ClientRequestObjectTarget](KO-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](KO-API-UO-ClientRequestTileTarget) · [UO.WaitForClientTargetResponse](KO-API-UO-WaitForClientTargetResponse) · [UO.ClientTargetResponse](KO-API-UO-ClientTargetResponse) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 대상

[UO.Target](KO-API-UO-Target) · [UO.TargetID](KO-API-UO-TargetID) · [UO.Targeting](KO-API-UO-Targeting) · [UO.TargetPresent](KO-API-UO-TargetPresent) · [UO.TargetToObject](KO-API-UO-TargetToObject) · [UO.TargetToTile](KO-API-UO-TargetToTile) · [UO.TargetToXYZ](KO-API-UO-TargetToXYZ) · [UO.TargetByResource](KO-API-UO-TargetByResource) · [UO.LastTarget](KO-API-UO-LastTarget) · [UO.LastTargetX](KO-API-UO-LastTargetX) · [UO.LastTargetY](KO-API-UO-LastTargetY) · [UO.LastTile](KO-API-UO-LastTile) · [UO.TicksTarget](KO-API-UO-TicksTarget)

### Waiting / 취소

[UO.WaitTarget](KO-API-UO-WaitTarget) · [UO.WaitTargetObject](KO-API-UO-WaitTargetObject) · [UO.WaitTargetType](KO-API-UO-WaitTargetType) · [UO.WaitTargetObjectType](KO-API-UO-WaitTargetObjectType) · [UO.WaitTargetTile](KO-API-UO-WaitTargetTile) · [UO.WaitTargetXYZ](KO-API-UO-WaitTargetXYZ) · [UO.WaitTargetSelf](KO-API-UO-WaitTargetSelf) · [UO.WaitTargetGround](KO-API-UO-WaitTargetGround) · [UO.WaitTargetLast](KO-API-UO-WaitTargetLast) · [UO.WaitForTarget](KO-API-UO-WaitForTarget) · [UO.IsWaitTargetActive](KO-API-UO-IsWaitTargetActive) · [UO.CancelTarget](KO-API-UO-CancelTarget) · [UO.CancelWaitTarget](KO-API-UO-CancelWaitTarget)

### 클라이언트 Target 응답

[UO.ClientRequestObjectTarget](KO-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](KO-API-UO-ClientRequestTileTarget) · [UO.ClientTargetResponse](KO-API-UO-ClientTargetResponse) · [UO.ClientTargetResponsePresent](KO-API-UO-ClientTargetResponsePresent) · [UO.WaitForClientTargetResponse](KO-API-UO-WaitForClientTargetResponse)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.WaitTargetObject

[매개변수, 결과 및 모든 시나리오](KO-API-UO-WaitTargetObject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[매개변수, 결과 및 모든 시나리오](KO-API-UO-TargetToXYZ)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
