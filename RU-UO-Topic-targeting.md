[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Targeting

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Ручной ответ курсором цели и заранее установленный ответ WaitTarget. Установка ожидаемой цели и выполнение действия — отдельные операции.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Target | [UO.Target](RU-API-UO-Target) |
| TargetID | [UO.TargetID](RU-API-UO-TargetID) |
| TargetToObject | [UO.TargetToObject](RU-API-UO-TargetToObject) |
| TargetToTile | [UO.TargetToTile](RU-API-UO-TargetToTile) |
| TargetToXYZ | [UO.TargetToXYZ](RU-API-UO-TargetToXYZ) |
| TargetByResource | [UO.TargetByResource](RU-API-UO-TargetByResource) |
| WaitTarget | [UO.WaitTarget](RU-API-UO-WaitTarget) |
| WaitTargetObject | [UO.WaitTargetObject](RU-API-UO-WaitTargetObject) |
| WaitTargetType | [UO.WaitTargetType](RU-API-UO-WaitTargetType) |
| WaitTargetTile | [UO.WaitTargetTile](RU-API-UO-WaitTargetTile) |
| WaitTargetXYZ | [UO.WaitTargetXYZ](RU-API-UO-WaitTargetXYZ) |
| WaitTargetSelf | [UO.WaitTargetSelf](RU-API-UO-WaitTargetSelf) |
| LastTarget | [UO.LastTarget](RU-API-UO-LastTarget) |
| CancelTarget | [UO.CancelTarget](RU-API-UO-CancelTarget) |
| Client Target Response | [UO.ClientRequestObjectTarget](RU-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](RU-API-UO-ClientRequestTileTarget) · [UO.WaitForClientTargetResponse](RU-API-UO-WaitForClientTargetResponse) · [UO.ClientTargetResponse](RU-API-UO-ClientTargetResponse) |

<a id="все-команды-темы"></a>
## Все команды темы

### Цели

[UO.Target](RU-API-UO-Target) · [UO.TargetID](RU-API-UO-TargetID) · [UO.Targeting](RU-API-UO-Targeting) · [UO.TargetPresent](RU-API-UO-TargetPresent) · [UO.TargetToObject](RU-API-UO-TargetToObject) · [UO.TargetToTile](RU-API-UO-TargetToTile) · [UO.TargetToXYZ](RU-API-UO-TargetToXYZ) · [UO.TargetByResource](RU-API-UO-TargetByResource) · [UO.LastTarget](RU-API-UO-LastTarget) · [UO.LastTargetX](RU-API-UO-LastTargetX) · [UO.LastTargetY](RU-API-UO-LastTargetY) · [UO.LastTile](RU-API-UO-LastTile) · [UO.TicksTarget](RU-API-UO-TicksTarget)

### Waiting / Отмена

[UO.WaitTarget](RU-API-UO-WaitTarget) · [UO.WaitTargetObject](RU-API-UO-WaitTargetObject) · [UO.WaitTargetType](RU-API-UO-WaitTargetType) · [UO.WaitTargetObjectType](RU-API-UO-WaitTargetObjectType) · [UO.WaitTargetTile](RU-API-UO-WaitTargetTile) · [UO.WaitTargetXYZ](RU-API-UO-WaitTargetXYZ) · [UO.WaitTargetSelf](RU-API-UO-WaitTargetSelf) · [UO.WaitTargetGround](RU-API-UO-WaitTargetGround) · [UO.WaitTargetLast](RU-API-UO-WaitTargetLast) · [UO.WaitForTarget](RU-API-UO-WaitForTarget) · [UO.IsWaitTargetActive](RU-API-UO-IsWaitTargetActive) · [UO.CancelTarget](RU-API-UO-CancelTarget) · [UO.CancelWaitTarget](RU-API-UO-CancelWaitTarget)

### Ответ клиента Target

[UO.ClientRequestObjectTarget](RU-API-UO-ClientRequestObjectTarget) · [UO.ClientRequestTileTarget](RU-API-UO-ClientRequestTileTarget) · [UO.ClientTargetResponse](RU-API-UO-ClientTargetResponse) · [UO.ClientTargetResponsePresent](RU-API-UO-ClientTargetResponsePresent) · [UO.WaitForClientTargetResponse](RU-API-UO-WaitForClientTargetResponse)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.WaitTargetObject

[Параметры, результат и все сценарии](RU-API-UO-WaitTargetObject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[Параметры, результат и все сценарии](RU-API-UO-TargetToXYZ)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
