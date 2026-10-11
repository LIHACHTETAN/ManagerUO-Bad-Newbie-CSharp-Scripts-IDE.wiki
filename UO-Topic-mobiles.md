[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# Персонажі та істоти

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Персонажі, NPC, монстри та вихованці, вже відомі клієнту. Serial визначає конкретну істоту, body/type - її графіку; це різні значення.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Players | [UO.GetMobiles](API-UO-GetMobiles) · [UO.FindMobile](API-UO-FindMobile) |
| NPC | [UO.IsNpc](API-UO-IsNpc) · [UO.FindMobile](API-UO-FindMobile) |
| Monsters | [UO.FindType](API-UO-FindType) · [UO.FindMobile](API-UO-FindMobile) |
| Pets | [UO.GetPetsCurrent](API-UO-GetPetsCurrent) · [UO.GetPetsMax](API-UO-GetPetsMax) |
| Followers | [UO.GetFollowers](API-UO-GetFollowers) · [UO.GetFollowersMax](API-UO-GetFollowersMax) |
| Name / Serial / Body | [UO.GetName](API-UO-GetName) · [UO.GetSerial](API-UO-GetSerial) · [UO.GetType](API-UO-GetType) |
| Координати | [UO.GetX](API-UO-GetX) · [UO.GetY](API-UO-GetY) · [UO.GetZ](API-UO-GetZ) |
| Distance | [UO.GetDistance](API-UO-GetDistance) |
| Notoriety | [UO.Notoriety](API-UO-Notoriety) |
| Status | [UO.GetStatus](API-UO-GetStatus) · [UO.Alive](API-UO-Alive) · [UO.Dead](API-UO-Dead) · [UO.Hidden](API-UO-Hidden) · [UO.Poisoned](API-UO-Poisoned) · [UO.Paralyzed](API-UO-Paralyzed) |
| Rename | [UO.Rename](API-UO-Rename) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Гравці / NPC / Монстри

[UO.GetMobile](API-UO-GetMobile) · [UO.GetMobiles](API-UO-GetMobiles) · [UO.IsNpc](API-UO-IsNpc)

### Домашні тварини / Followers

[UO.Followers](API-UO-Followers) · [UO.GetFollowers](API-UO-GetFollowers) · [UO.FollowersMax](API-UO-FollowersMax) · [UO.GetFollowersMax](API-UO-GetFollowersMax) · [UO.PetsCurrent](API-UO-PetsCurrent) · [UO.GetPetsCurrent](API-UO-GetPetsCurrent) · [UO.PetsMax](API-UO-PetsMax) · [UO.GetPetsMax](API-UO-GetPetsMax)

### Notoriety

[UO.Notoriety](API-UO-Notoriety) · [UO.GetNotoriety](API-UO-GetNotoriety)

### Rename

[UO.CanChangeName](API-UO-CanChangeName) · [UO.MobileCanBeRenamed](API-UO-MobileCanBeRenamed) · [UO.Rename](API-UO-Rename) · [UO.RenameMobile](API-UO-RenameMobile)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.GetMobiles

[Параметри, результат та всі сценарії](API-UO-GetMobiles)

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

[Параметри, результат та всі сценарії](API-UO-GetNotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```
