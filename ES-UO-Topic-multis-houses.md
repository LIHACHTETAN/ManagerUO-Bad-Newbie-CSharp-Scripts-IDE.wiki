[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# Multis y Casas

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Objetos compuestos del mundo: casas y otros objetos múltiples, sus partes y posición en el mapa.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| GetMultis | [UO.GetMultis](ES-API-UO-GetMultis) |
| Multi Parts | [UO.GetMultiAllParts](ES-API-UO-GetMultiAllParts) |
| Parts at Position | [UO.GetMultiPartsAtPosition](ES-API-UO-GetMultiPartsAtPosition) |
| IsHouse | [UO.IsHouse](ES-API-UO-IsHouse) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Multis / Casas

[UO.GetMultis](ES-API-UO-GetMultis) · [UO.GetMultiAllParts](ES-API-UO-GetMultiAllParts) · [UO.GetMultiPartsAtPosition](ES-API-UO-GetMultiPartsAtPosition) · [UO.IsHouse](ES-API-UO-IsHouse)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetMultis

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetMultis)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetMultiAllParts)

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
