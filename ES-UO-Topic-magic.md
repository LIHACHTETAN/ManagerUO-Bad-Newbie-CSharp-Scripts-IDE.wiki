[Українська](UO-Topic-magic) · [Русский](RU-UO-Topic-magic) · [English](EN-UO-Topic-magic) · [Deutsch](DE-UO-Topic-magic) · [Français](FR-UO-Topic-magic) · [Italiano](IT-UO-Topic-magic) · [Español](ES-UO-Topic-magic) · [繁體中文](ZH-TW-UO-Topic-magic) · [日本語](JA-UO-Topic-magic) · [한국어](KO-UO-Topic-magic)

# Magia

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Hechizos, habilidades y movimiento con magia. Para una acción específica, establezca el objetivo con anticipación y verifique las condiciones de la aplicación.

## Hechizos: todos los nombres y números.

[Abrir catálogo completo y ejemplos](ES-Spell-Catalog)

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Cast | [UO.Cast](ES-API-UO-Cast) |
| CastToObject | [UO.CastToObject](ES-API-UO-CastToObject) |
| CastAbility | [UO.CastAbility](ES-API-UO-CastAbility) |
| Active Spell Ability | [UO.IsActiveSpellAbility](ES-API-UO-IsActiveSpellAbility) |
| Spell Timers | [UO.TicksSpell](ES-API-UO-TicksSpell) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Fundición

[UO.Cast](ES-API-UO-Cast) · [UO.CastToObject](ES-API-UO-CastToObject) · [UO.CastAbility](ES-API-UO-CastAbility) · [UO.IsActiveSpellAbility](ES-API-UO-IsActiveSpellAbility) · [UO.TicksSpell](ES-API-UO-TicksSpell)

### Viajar

[UO.AddRecall](ES-API-UO-AddRecall) · [UO.AddGate](ES-API-UO-AddGate)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.Cast

[Parámetros, resultado y todos los escenarios](ES-API-UO-Cast)

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.CastToObject

[Parámetros, resultado y todos los escenarios](ES-API-UO-CastToObject)

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```
