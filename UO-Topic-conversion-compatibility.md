[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# Перетворення та сумісність

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Перетворення чисел, serial та старих форматів скриптів. Сумісне ім'я може мати обмеження або явно заборонену операцію – це зазначено у картці.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Hex / int | [UO.Hex2Int](API-UO-Hex2Int) · [UO.Int2Hex](API-UO-Int2Hex) |
| EUO ↔ Injection | [UO.EUO2ID](API-UO-EUO2ID) · [UO.EUO2Type](API-UO-EUO2Type) · [UO.EUO2Inj](API-UO-EUO2Inj) · [UO.Inj2EUO](API-UO-Inj2EUO) |
| EasyUO | [UO.GetEasyUO](API-UO-GetEasyUO) · [UO.SetEasyUO](API-UO-SetEasyUO) |
| Type Conversion | [C# та стандартна бібліотека](CSharp-Language-Manual) · [C# та стандартна бібліотека](CSharp-Language-Manual) · [C# та стандартна бібліотека](CSharp-Language-Manual) · [C# та стандартна бібліотека](CSharp-Language-Manual) · [C# та стандартна бібліотека](CSharp-Language-Manual) · [C# та стандартна бібліотека](CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Перетворення

[UO.Hex2Int](API-UO-Hex2Int) · [UO.Int2Hex](API-UO-Int2Hex) · [UO.ScanInt](API-UO-ScanInt) · [UO.EUO2ID](API-UO-EUO2ID) · [UO.EUO2Inj](API-UO-EUO2Inj) · [UO.EUO2Type](API-UO-EUO2Type) · [UO.Inj2EUO](API-UO-Inj2EUO)

### Обмеження сумісності

[UO.BoxHack](API-UO-BoxHack) · [UO.ShutdownWindows](API-UO-ShutdownWindows)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.Int2Hex

[Параметри, результат та всі сценарії](API-UO-Int2Hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[Параметри, результат та всі сценарії](API-UO-EUO2ID)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```
