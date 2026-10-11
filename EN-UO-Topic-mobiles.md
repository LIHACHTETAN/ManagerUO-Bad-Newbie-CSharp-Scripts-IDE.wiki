[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# Characters and creatures

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Characters, NPC, monsters and pets already known to the client. Serial defines a specific creature, body/type – its graphics; these are different meanings.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Players | [UO.GetMobiles](EN-API-UO-GetMobiles) · [UO.FindMobile](EN-API-UO-FindMobile) |
| NPC | [UO.IsNpc](EN-API-UO-IsNpc) · [UO.FindMobile](EN-API-UO-FindMobile) |
| Monsters | [UO.FindType](EN-API-UO-FindType) · [UO.FindMobile](EN-API-UO-FindMobile) |
| Pets | [UO.GetPetsCurrent](EN-API-UO-GetPetsCurrent) · [UO.GetPetsMax](EN-API-UO-GetPetsMax) |
| Followers | [UO.GetFollowers](EN-API-UO-GetFollowers) · [UO.GetFollowersMax](EN-API-UO-GetFollowersMax) |
| Name / Serial / Body | [UO.GetName](EN-API-UO-GetName) · [UO.GetSerial](EN-API-UO-GetSerial) · [UO.GetType](EN-API-UO-GetType) |
| Coordinates | [UO.GetX](EN-API-UO-GetX) · [UO.GetY](EN-API-UO-GetY) · [UO.GetZ](EN-API-UO-GetZ) |
| Distance | [UO.GetDistance](EN-API-UO-GetDistance) |
| Notoriety | [UO.Notoriety](EN-API-UO-Notoriety) |
| Status | [UO.GetStatus](EN-API-UO-GetStatus) · [UO.Alive](EN-API-UO-Alive) · [UO.Dead](EN-API-UO-Dead) · [UO.Hidden](EN-API-UO-Hidden) · [UO.Poisoned](EN-API-UO-Poisoned) · [UO.Paralyzed](EN-API-UO-Paralyzed) |
| Rename | [UO.Rename](EN-API-UO-Rename) |

<a id="все-команды-темы"></a>
## All theme commands

### Players / NPC / Monsters

[UO.GetMobile](EN-API-UO-GetMobile) · [UO.GetMobiles](EN-API-UO-GetMobiles) · [UO.IsNpc](EN-API-UO-IsNpc)

### Pets / Followers

[UO.Followers](EN-API-UO-Followers) · [UO.GetFollowers](EN-API-UO-GetFollowers) · [UO.FollowersMax](EN-API-UO-FollowersMax) · [UO.GetFollowersMax](EN-API-UO-GetFollowersMax) · [UO.PetsCurrent](EN-API-UO-PetsCurrent) · [UO.GetPetsCurrent](EN-API-UO-GetPetsCurrent) · [UO.PetsMax](EN-API-UO-PetsMax) · [UO.GetPetsMax](EN-API-UO-GetPetsMax)

### Notoriety

[UO.Notoriety](EN-API-UO-Notoriety) · [UO.GetNotoriety](EN-API-UO-GetNotoriety)

### Rename

[UO.CanChangeName](EN-API-UO-CanChangeName) · [UO.MobileCanBeRenamed](EN-API-UO-MobileCanBeRenamed) · [UO.Rename](EN-API-UO-Rename) · [UO.RenameMobile](EN-API-UO-RenameMobile)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetMobiles

[Parameters, result and all scenarios](EN-API-UO-GetMobiles)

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

[Parameters, result and all scenarios](EN-API-UO-GetNotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```
