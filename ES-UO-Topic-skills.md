[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# Habilidades

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Aplicar habilidades, leer valores y gestionar bloqueos de habilidades. El nombre de la habilidad y la disponibilidad de la acción dependen de los datos soportados por el cliente/servidor.

## Habilidades: nombres y números exactos.

[Abrir catálogo completo y ejemplos](ES-Skill-Catalog)

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| UseSkill | [UO.UseSkill](ES-API-UO-UseSkill) |
| Skill Value | [UO.GetSkillValue](ES-API-UO-GetSkillValue) · [UO.SkillVal](ES-API-UO-SkillVal) |
| Skill Current Value | [UO.GetSkillCurrentValue](ES-API-UO-GetSkillCurrentValue) |
| Skill Cap | [UO.GetSkillCap](ES-API-UO-GetSkillCap) |
| Skill Locks | [UO.GetSkillLockState](ES-API-UO-GetSkillLockState) · [UO.SetSkillLockState](ES-API-UO-SetSkillLockState) |
| Tracking | [UO.Track](ES-API-UO-Track) |
| Snooping | [UO.Snoop](ES-API-UO-Snoop) |
| Stealth | [UO.StealthCnt](ES-API-UO-StealthCnt) · [UO.UseSkill](ES-API-UO-UseSkill) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Habilidades

[UO.UseSkill](ES-API-UO-UseSkill) · [UO.GetSkillCap](ES-API-UO-GetSkillCap) · [UO.GetSkillCurrentValue](ES-API-UO-GetSkillCurrentValue) · [UO.GetSkillValue](ES-API-UO-GetSkillValue) · [UO.GetSkillLockState](ES-API-UO-GetSkillLockState) · [UO.SetSkillLockState](ES-API-UO-SetSkillLockState) · [UO.SkillLockState](ES-API-UO-SkillLockState) · [UO.SkillVal](ES-API-UO-SkillVal) · [UO.Track](ES-API-UO-Track) · [UO.Snoop](ES-API-UO-Snoop) · [UO.StealthCnt](ES-API-UO-StealthCnt) · [UO.TicksSkill](ES-API-UO-TicksSkill)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.UseSkill

[Parámetros, resultado y todos los escenarios](ES-API-UO-UseSkill)

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetSkillValue

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetSkillValue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```
