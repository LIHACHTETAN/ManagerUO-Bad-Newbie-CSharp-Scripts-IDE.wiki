[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# Персонажи и существа

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Персонажи, NPC, монстры и питомцы, уже известные клиенту. Serial определяет конкретное существо, body/type — его графику; это разные значения.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Players | [UO.GetMobiles](RU-API-UO-GetMobiles) · [UO.FindMobile](RU-API-UO-FindMobile) |
| NPC | [UO.IsNpc](RU-API-UO-IsNpc) · [UO.FindMobile](RU-API-UO-FindMobile) |
| Monsters | [UO.FindType](RU-API-UO-FindType) · [UO.FindMobile](RU-API-UO-FindMobile) |
| Pets | [UO.GetPetsCurrent](RU-API-UO-GetPetsCurrent) · [UO.GetPetsMax](RU-API-UO-GetPetsMax) |
| Followers | [UO.GetFollowers](RU-API-UO-GetFollowers) · [UO.GetFollowersMax](RU-API-UO-GetFollowersMax) |
| Name / Serial / Body | [UO.GetName](RU-API-UO-GetName) · [UO.GetSerial](RU-API-UO-GetSerial) · [UO.GetType](RU-API-UO-GetType) |
| Координаты | [UO.GetX](RU-API-UO-GetX) · [UO.GetY](RU-API-UO-GetY) · [UO.GetZ](RU-API-UO-GetZ) |
| Distance | [UO.GetDistance](RU-API-UO-GetDistance) |
| Notoriety | [UO.Notoriety](RU-API-UO-Notoriety) |
| Status | [UO.GetStatus](RU-API-UO-GetStatus) · [UO.Alive](RU-API-UO-Alive) · [UO.Dead](RU-API-UO-Dead) · [UO.Hidden](RU-API-UO-Hidden) · [UO.Poisoned](RU-API-UO-Poisoned) · [UO.Paralyzed](RU-API-UO-Paralyzed) |
| Rename | [UO.Rename](RU-API-UO-Rename) |

<a id="все-команды-темы"></a>
## Все команды темы

### Игроки / NPC / Монстры

[UO.GetMobile](RU-API-UO-GetMobile) · [UO.GetMobiles](RU-API-UO-GetMobiles) · [UO.IsNpc](RU-API-UO-IsNpc)

### Домашние животные / Followers

[UO.Followers](RU-API-UO-Followers) · [UO.GetFollowers](RU-API-UO-GetFollowers) · [UO.FollowersMax](RU-API-UO-FollowersMax) · [UO.GetFollowersMax](RU-API-UO-GetFollowersMax) · [UO.PetsCurrent](RU-API-UO-PetsCurrent) · [UO.GetPetsCurrent](RU-API-UO-GetPetsCurrent) · [UO.PetsMax](RU-API-UO-PetsMax) · [UO.GetPetsMax](RU-API-UO-GetPetsMax)

### Notoriety

[UO.Notoriety](RU-API-UO-Notoriety) · [UO.GetNotoriety](RU-API-UO-GetNotoriety)

### Rename

[UO.CanChangeName](RU-API-UO-CanChangeName) · [UO.MobileCanBeRenamed](RU-API-UO-MobileCanBeRenamed) · [UO.Rename](RU-API-UO-Rename) · [UO.RenameMobile](RU-API-UO-RenameMobile)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetMobiles

[Параметры, результат и все сценарии](RU-API-UO-GetMobiles)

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

[Параметры, результат и все сценарии](RU-API-UO-GetNotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```
