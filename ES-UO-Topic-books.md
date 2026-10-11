[Українська](UO-Topic-books) · [Русский](RU-UO-Topic-books) · [English](EN-UO-Topic-books) · [Deutsch](DE-UO-Topic-books) · [Français](FR-UO-Topic-books) · [Italiano](IT-UO-Topic-books) · [Español](ES-UO-Topic-books) · [繁體中文](ZH-TW-UO-Topic-books) · [日本語](JA-UO-Topic-books) · [한국어](KO-UO-Topic-books)

# Libros

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Lectura y edición de libros de juegos: título, páginas y texto. Consulte la tarjeta para conocer los números de página válidos y el efecto de grabación.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Read Page | [UO.BookGetPageText](ES-API-UO-BookGetPageText) |
| Set Page | [UO.BookSetPageText](ES-API-UO-BookSetPageText) |
| Set Header | [UO.BookSetHeader](ES-API-UO-BookSetHeader) |
| Set Text | [UO.BookSetText](ES-API-UO-BookSetText) |
| Clear Text | [UO.BookClearText](ES-API-UO-BookClearText) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Páginas de libros

[UO.BookGetPageText](ES-API-UO-BookGetPageText) · [UO.BookSetPageText](ES-API-UO-BookSetPageText) · [UO.BookSetHeader](ES-API-UO-BookSetHeader) · [UO.BookSetText](ES-API-UO-BookSetText) · [UO.BookClearText](ES-API-UO-BookClearText)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.BookGetPageText

[Parámetros, resultado y todos los escenarios](ES-API-UO-BookGetPageText)

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.BookSetPageText

[Parámetros, resultado y todos los escenarios](ES-API-UO-BookSetPageText)

```csharp
UO.BookSetPageText(2, "Camp A");
```
