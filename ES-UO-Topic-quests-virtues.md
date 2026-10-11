[Українська](UO-Topic-quests-virtues) · [Русский](RU-UO-Topic-quests-virtues) · [English](EN-UO-Topic-quests-virtues) · [Deutsch](DE-UO-Topic-quests-virtues) · [Français](FR-UO-Topic-quests-virtues) · [Italiano](IT-UO-Topic-quests-virtues) · [Español](ES-UO-Topic-quests-virtues) · [繁體中文](ZH-TW-UO-Topic-quests-virtues) · [日本語](JA-UO-Topic-quests-virtues) · [한국어](KO-UO-Topic-quests-virtues)

# Misiones y virtudes

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Solicitudes generales de clientes sobre misiones y virtudes. Las misiones del servidor Age of Power se describen en una sección separada de la Wiki.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| QuestRequest | [UO.QuestRequest](ES-API-UO-QuestRequest) |
| Quest Arrow | [UO.GetQuestArrow](ES-API-UO-GetQuestArrow) |
| Virtues Gump | [UO.ReqVirtuesGump](ES-API-UO-ReqVirtuesGump) |
| UseVirtue | [UO.UseVirtue](ES-API-UO-UseVirtue) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Misiones / Virtudes

[UO.QuestRequest](ES-API-UO-QuestRequest) · [UO.GetQuestArrow](ES-API-UO-GetQuestArrow) · [UO.ReqVirtuesGump](ES-API-UO-ReqVirtuesGump) · [UO.UseVirtue](ES-API-UO-UseVirtue)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetQuestArrow

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetQuestArrow)

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.UseVirtue

[Parámetros, resultado y todos los escenarios](ES-API-UO-UseVirtue)

```csharp
UO.Print(UO.UseVirtue("Honor"));
```
