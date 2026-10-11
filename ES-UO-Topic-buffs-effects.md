[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# Mejoras y efectos

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Panel de verificación de efectos y estado. Una verificación de estado negativa no significa que todos los efectos posibles estén ausentes.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](ES-API-UO-GetBuffBarInfo) |
| Poison | [UO.Poisoned](ES-API-UO-Poisoned) |
| Paralyze | [UO.Paralyzed](ES-API-UO-Paralyzed) |
| Frozen | [UO.Frozen](ES-API-UO-Frozen) |
| Flying | [UO.Flying](ES-API-UO-Flying) |
| Resistencia | [UO.GetResist](ES-API-UO-GetResist) · [UO.GetPhysicalResist](ES-API-UO-GetPhysicalResist) · [UO.GetFireResist](ES-API-UO-GetFireResist) · [UO.GetColdResist](ES-API-UO-GetColdResist) · [UO.GetPoisonResist](ES-API-UO-GetPoisonResist) · [UO.GetEnergyResist](ES-API-UO-GetEnergyResist) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Barra de mejora

[UO.GetBuffBarInfo](ES-API-UO-GetBuffBarInfo)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetBuffBarInfo

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetBuffBarInfo)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[Parámetros, resultado y todos los escenarios](ES-API-UO-Paralyzed)

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
