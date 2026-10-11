[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# Conversión y compatibilidad

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Convierte números, serial y formatos de secuencias de comandos heredados. Un nombre compatible puede tener restricciones o una operación explícitamente prohibida; esto se indica en la tarjeta.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Hex / int | [UO.Hex2Int](ES-API-UO-Hex2Int) · [UO.Int2Hex](ES-API-UO-Int2Hex) |
| EUO ↔ Injection | [UO.EUO2ID](ES-API-UO-EUO2ID) · [UO.EUO2Type](ES-API-UO-EUO2Type) · [UO.EUO2Inj](ES-API-UO-EUO2Inj) · [UO.Inj2EUO](ES-API-UO-Inj2EUO) |
| EasyUO | [UO.GetEasyUO](ES-API-UO-GetEasyUO) · [UO.SetEasyUO](ES-API-UO-SetEasyUO) |
| Conversión de tipo | [C# y biblioteca estándar](ES-CSharp-Language-Manual) [C# y biblioteca estándar](ES-CSharp-Language-Manual) [C# y biblioteca estándar](ES-CSharp-Language-Manual) [C# y biblioteca estándar](ES-CSharp-Language-Manual) [C# y biblioteca estándar](ES-CSharp-Language-Manual) · [C# y biblioteca estándar](ES-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Conversión

[UO.Hex2Int](ES-API-UO-Hex2Int) · [UO.Int2Hex](ES-API-UO-Int2Hex) · [UO.ScanInt](ES-API-UO-ScanInt) · [UO.EUO2ID](ES-API-UO-EUO2ID) · [UO.EUO2Inj](ES-API-UO-EUO2Inj) · [UO.EUO2Type](ES-API-UO-EUO2Type) · [UO.Inj2EUO](ES-API-UO-Inj2EUO)

### Límites de compatibilidad

[UO.BoxHack](ES-API-UO-BoxHack) · [UO.ShutdownWindows](ES-API-UO-ShutdownWindows)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.Int2Hex

[Parámetros, resultado y todos los escenarios](ES-API-UO-Int2Hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[Parámetros, resultado y todos los escenarios](ES-API-UO-EUO2ID)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```
