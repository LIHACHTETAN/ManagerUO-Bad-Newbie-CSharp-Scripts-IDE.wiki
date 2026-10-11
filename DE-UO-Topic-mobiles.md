[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# Charaktere und Kreaturen

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Charaktere, NPC, Monster und Haustiere, die dem Kunden bereits bekannt sind. Serial definiert eine bestimmte Kreatur, body/type ihre Grafiken; das sind unterschiedliche Bedeutungen.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Players | [UO.GetMobiles](DE-API-UO-GetMobiles) · [UO.FindMobile](DE-API-UO-FindMobile) |
| NPC | [UO.IsNpc](DE-API-UO-IsNpc) · [UO.FindMobile](DE-API-UO-FindMobile) |
| Monsters | [UO.FindType](DE-API-UO-FindType) · [UO.FindMobile](DE-API-UO-FindMobile) |
| Pets | [UO.GetPetsCurrent](DE-API-UO-GetPetsCurrent) · [UO.GetPetsMax](DE-API-UO-GetPetsMax) |
| Followers | [UO.GetFollowers](DE-API-UO-GetFollowers) · [UO.GetFollowersMax](DE-API-UO-GetFollowersMax) |
| Name / Serial / Body | [UO.GetName](DE-API-UO-GetName) · [UO.GetSerial](DE-API-UO-GetSerial) · [UO.GetType](DE-API-UO-GetType) |
| Koordinaten | [UO.GetX](DE-API-UO-GetX) · [UO.GetY](DE-API-UO-GetY) · [UO.GetZ](DE-API-UO-GetZ) |
| Distance | [UO.GetDistance](DE-API-UO-GetDistance) |
| Notoriety | [UO.Notoriety](DE-API-UO-Notoriety) |
| Status | [UO.GetStatus](DE-API-UO-GetStatus) · [UO.Alive](DE-API-UO-Alive) · [UO.Dead](DE-API-UO-Dead) · [UO.Hidden](DE-API-UO-Hidden) · [UO.Poisoned](DE-API-UO-Poisoned) · [UO.Paralyzed](DE-API-UO-Paralyzed) |
| Rename | [UO.Rename](DE-API-UO-Rename) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Spieler / NPC / Monster

[UO.GetMobile](DE-API-UO-GetMobile) · [UO.GetMobiles](DE-API-UO-GetMobiles) · [UO.IsNpc](DE-API-UO-IsNpc)

### Haustiere / Followers

[UO.Followers](DE-API-UO-Followers) · [UO.GetFollowers](DE-API-UO-GetFollowers) · [UO.FollowersMax](DE-API-UO-FollowersMax) · [UO.GetFollowersMax](DE-API-UO-GetFollowersMax) · [UO.PetsCurrent](DE-API-UO-PetsCurrent) · [UO.GetPetsCurrent](DE-API-UO-GetPetsCurrent) · [UO.PetsMax](DE-API-UO-PetsMax) · [UO.GetPetsMax](DE-API-UO-GetPetsMax)

### Notoriety

[UO.Notoriety](DE-API-UO-Notoriety) · [UO.GetNotoriety](DE-API-UO-GetNotoriety)

### Rename

[UO.CanChangeName](DE-API-UO-CanChangeName) · [UO.MobileCanBeRenamed](DE-API-UO-MobileCanBeRenamed) · [UO.Rename](DE-API-UO-Rename) · [UO.RenameMobile](DE-API-UO-RenameMobile)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetMobiles

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetMobiles)

```csharp
var radius = 12;
var allyStatus = 2;
var anyBody = -1;
var maxHeight = 8;
dynamic nearestFirst = true;
dynamic includeMe = false;
dynamic livingOnly = true;
dynamic visibleOnly = true;
var allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly);
if (Truth(ArrayLength(allies) == 0))
{
    return null;
}
UO.AddObject("leader", allies[0]);
UO.Follow(allies[0], 2, false);

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetNotoriety

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetNotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```
