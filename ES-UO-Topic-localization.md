[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# Localización

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Recuperar texto cliloc localizado e información de codificación. Los nombres de los comandos API no se traducen al cambiar el idioma.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Cliloc | [UO.GetCliloc](ES-API-UO-GetCliloc) |
| Cliloc by ID | [UO.GetClilocByID](ES-API-UO-GetClilocByID) |
| Codepage | [UO.GetUserCodepage](ES-API-UO-GetUserCodepage) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Localización

[UO.GetCliloc](ES-API-UO-GetCliloc) · [UO.GetClilocByID](ES-API-UO-GetClilocByID) · [UO.GetUserCodepage](ES-API-UO-GetUserCodepage)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetCliloc

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetCliloc)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetClilocByID)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```
