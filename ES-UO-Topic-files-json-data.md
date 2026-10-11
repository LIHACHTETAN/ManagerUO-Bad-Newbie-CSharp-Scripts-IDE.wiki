[Українська](UO-Topic-files-json-data) · [Русский](RU-UO-Topic-files-json-data) · [English](EN-UO-Topic-files-json-data) · [Deutsch](DE-UO-Topic-files-json-data) · [Français](FR-UO-Topic-files-json-data) · [Italiano](IT-UO-Topic-files-json-data) · [Español](ES-UO-Topic-files-json-data) · [繁體中文](ZH-TW-UO-Topic-files-json-data) · [日本語](JA-UO-Topic-files-json-data) · [한국어](KO-UO-Topic-files-json-data)

# Archivos / JSON / Datos

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Archivos, JSON, matrices y colecciones C# y ayudantes compatibles UO. Las funciones integradas C# se escriben sin UO.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Archivo | [C# y biblioteca estándar](ES-CSharp-Language-Manual) |
| JSON Analizar | [C# y biblioteca estándar](ES-CSharp-Language-Manual) |
| JSON Cargar | [C# y biblioteca estándar](ES-CSharp-Language-Manual))) |
| JSON Guardar | [C# y biblioteca estándar](ES-CSharp-Language-Manual) |
| JSON Stringificar | [C# y biblioteca estándar](ES-CSharp-Language-Manual) |
| Lista | [C# y biblioteca estándar](ES-CSharp-Language-Manual) |
| Diccionario | [C# y biblioteca estándar](ES-CSharp-Language-Manual) |
| Matrices | [C# y biblioteca estándar](ES-CSharp-Language-Manual) · [C# y biblioteca estándar](ES-CSharp-Language-Manual) |
| MemoryStream | [C# y biblioteca estándar](ES-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Colecciones de compatibilidad

UO.GetArrayLength · [UO.GetWord](ES-API-UO-GetWord) · [UO.GetWordCount](ES-API-UO-GetWordCount)

### Random Valores

[UO.Random](ES-API-UO-Random)

[C# y biblioteca estándar](ES-CSharp-Language-Manual) · [C# y biblioteca estándar](ES-CSharp-Language-Manual) · [C# y biblioteca estándar](ES-CSharp-Language-Manual)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetArrayLength

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetArrayLength)

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

### UO.GetWord

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetWord)

```csharp
return ReadX("move   1445 1690");

dynamic ReadX(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return -1;
    }
    if (Truth(UO.GetWord(text, 0) != "move"))
    {
        return -1;
    }
    var xText = UO.GetWord(text, 1);
    if (!(Truth(IsNumeric(xText))))
    {
        return -1;
    }
    var x = Convert.ToDouble(xText);
    if (Truth(Convert.ToString(x) == "NaN") || Truth(x < 0) || Truth(x > 65535))
    {
        return -1;
    }
    if (Truth(x != Math.Truncate(x)))
    {
        return -1;
    }
    return Convert.ToInt32(x);
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
