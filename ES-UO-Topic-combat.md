[Українська](UO-Topic-combat) · [Русский](RU-UO-Topic-combat) · [English](EN-UO-Topic-combat) · [Deutsch](DE-UO-Topic-combat) · [Français](FR-UO-Topic-combat) · [Italiano](IT-UO-Topic-combat) · [Español](ES-UO-Topic-combat) · [繁體中文](ZH-TW-UO-Topic-combat) · [日本語](JA-UO-Topic-combat) · [한국어](KO-UO-Topic-combat)

# Combatir

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Ataque, modo de combate, habilidades con armas y curación con vendajes. La solicitud del cliente y la acción realizada por el servidor son diferentes.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Attack | [UO.Attack](ES-API-UO-Attack) |
| AttackNearest | [UO.AttackNearest](ES-API-UO-AttackNearest) |
| LastAttack | [UO.LastAttack](ES-API-UO-LastAttack) |
| WarMode | [UO.WarMode](ES-API-UO-WarMode) |
| WarTarget | [UO.WarTargetID](ES-API-UO-WarTargetID) |
| Habilidades de armas | [UO.GetWeaponAbilities](ES-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](ES-API-UO-GetAbilityID) · [UO.GetAbilityName](ES-API-UO-GetAbilityName) · [UO.GetActiveAbility](ES-API-UO-GetActiveAbility) |
| Primary Ability | [UO.UsePrimaryAbility](ES-API-UO-UsePrimaryAbility) |
| Secondary Ability | [UO.UseSecondaryAbility](ES-API-UO-UseSecondaryAbility) |
| Special Moves | [UO.Specmove](ES-API-UO-Specmove) |
| BandageSelf | [UO.BandageSelf](ES-API-UO-BandageSelf) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Attack

[UO.Attack](ES-API-UO-Attack) · [UO.AttackNearest](ES-API-UO-AttackNearest) · [UO.LastAttack](ES-API-UO-LastAttack) · [UO.WarMode](ES-API-UO-WarMode) · [UO.IsWarMode](ES-API-UO-IsWarMode) · [UO.SetWarMode](ES-API-UO-SetWarMode) · [UO.WarTargetID](ES-API-UO-WarTargetID)

### Habilidades de armas

[UO.GetWeaponAbilities](ES-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](ES-API-UO-GetAbilityID) · [UO.GetAbilityName](ES-API-UO-GetAbilityName) · [UO.GetActiveAbility](ES-API-UO-GetActiveAbility) · [UO.UseAbility](ES-API-UO-UseAbility) · [UO.UsePrimaryAbility](ES-API-UO-UsePrimaryAbility) · [UO.UseSecondaryAbility](ES-API-UO-UseSecondaryAbility) · [UO.Specmove](ES-API-UO-Specmove)

### BandageSelf

[UO.BandageSelf](ES-API-UO-BandageSelf)

## Clases de equipos personalizados

[UO.SetClassMask](ES-API-UO-SetClassMask) · [UO.ClearClassMask](ES-API-UO-ClearClassMask) · [UO.AttackNearest](ES-API-UO-AttackNearest)

Los nombres de los grupos y los tipos de prendas que se usan están especificados en el guión; el orden de los nombres hasta `|` especifica la prioridad.

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.Attack

[Parámetros, resultado y todos los escenarios](ES-API-UO-Attack)

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetWeaponAbilities

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetWeaponAbilities)

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```
