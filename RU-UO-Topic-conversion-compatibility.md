[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# Преобразование и совместимость

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Преобразования чисел, serial и старых форматов скриптов. Совместимое имя может иметь ограничения или явно запрещённую операцию — это указано в карточке.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Hex / int | [UO.Hex2Int](RU-API-UO-Hex2Int) · [UO.Int2Hex](RU-API-UO-Int2Hex) |
| EUO ↔ Injection | [UO.EUO2ID](RU-API-UO-EUO2ID) · [UO.EUO2Type](RU-API-UO-EUO2Type) · [UO.EUO2Inj](RU-API-UO-EUO2Inj) · [UO.Inj2EUO](RU-API-UO-Inj2EUO) |
| EasyUO | [UO.GetEasyUO](RU-API-UO-GetEasyUO) · [UO.SetEasyUO](RU-API-UO-SetEasyUO) |
| Type Conversion | [C# и стандартная библиотека](RU-CSharp-Language-Manual) · [C# и стандартная библиотека](RU-CSharp-Language-Manual) · [C# и стандартная библиотека](RU-CSharp-Language-Manual) · [C# и стандартная библиотека](RU-CSharp-Language-Manual) · [C# и стандартная библиотека](RU-CSharp-Language-Manual) · [C# и стандартная библиотека](RU-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Все команды темы

### Конверсия

[UO.Hex2Int](RU-API-UO-Hex2Int) · [UO.Int2Hex](RU-API-UO-Int2Hex) · [UO.ScanInt](RU-API-UO-ScanInt) · [UO.EUO2ID](RU-API-UO-EUO2ID) · [UO.EUO2Inj](RU-API-UO-EUO2Inj) · [UO.EUO2Type](RU-API-UO-EUO2Type) · [UO.Inj2EUO](RU-API-UO-Inj2EUO)

### Ограничения совместимости

[UO.BoxHack](RU-API-UO-BoxHack) · [UO.ShutdownWindows](RU-API-UO-ShutdownWindows)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.Int2Hex

[Параметры, результат и все сценарии](RU-API-UO-Int2Hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[Параметры, результат и все сценарии](RU-API-UO-EUO2ID)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```
