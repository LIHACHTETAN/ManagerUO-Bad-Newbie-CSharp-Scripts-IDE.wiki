# Mobiles

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Персонажи, NPC, монстры и питомцы, уже известные клиенту. Serial определяет конкретное существо, body/type — его графику; это разные значения.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Players | [UO.GetMobiles](API-UO-GetMobiles) · [UO.FindMobile](API-UO-FindMobile) |
| NPC | [UO.IsNpc](API-UO-IsNpc) · [UO.FindMobile](API-UO-FindMobile) |
| Monsters | [UO.FindType](API-UO-FindType) · [UO.FindMobile](API-UO-FindMobile) |
| Pets | [UO.GetPetsCurrent](API-UO-GetPetsCurrent) · [UO.GetPetsMax](API-UO-GetPetsMax) |
| Followers | [UO.GetFollowers](API-UO-GetFollowers) · [UO.GetFollowersMax](API-UO-GetFollowersMax) |
| Name / Serial / Body | [UO.GetName](API-UO-GetName) · [UO.GetSerial](API-UO-GetSerial) · [UO.GetType](API-UO-GetType) |
| Coordinates | [UO.GetX](API-UO-GetX) · [UO.GetY](API-UO-GetY) · [UO.GetZ](API-UO-GetZ) |
| Distance | [UO.GetDistance](API-UO-GetDistance) |
| Notoriety | [UO.Notoriety](API-UO-Notoriety) |
| Status | [UO.GetStatus](API-UO-GetStatus) · [UO.Alive](API-UO-Alive) · [UO.Dead](API-UO-Dead) · [UO.Hidden](API-UO-Hidden) · [UO.Poisoned](API-UO-Poisoned) · [UO.Paralyzed](API-UO-Paralyzed) |
| Rename | [UO.Rename](API-UO-Rename) |


<a id="все-команды-темы"></a>
## Все команды темы


### Players / NPC / Monsters


[UO.GetMobile](API-UO-GetMobile) · [UO.GetMobiles](API-UO-GetMobiles) · [UO.IsNpc](API-UO-IsNpc)


### Pets / Followers


[UO.Followers](API-UO-Followers) · [UO.GetFollowers](API-UO-GetFollowers) · [UO.FollowersMax](API-UO-FollowersMax) · [UO.GetFollowersMax](API-UO-GetFollowersMax) · [UO.PetsCurrent](API-UO-PetsCurrent) · [UO.GetPetsCurrent](API-UO-GetPetsCurrent) · [UO.PetsMax](API-UO-PetsMax) · [UO.GetPetsMax](API-UO-GetPetsMax)


### Notoriety


[UO.Notoriety](API-UO-Notoriety) · [UO.GetNotoriety](API-UO-GetNotoriety)


### Rename


[UO.CanChangeName](API-UO-CanChangeName) · [UO.MobileCanBeRenamed](API-UO-MobileCanBeRenamed) · [UO.Rename](API-UO-Rename) · [UO.RenameMobile](API-UO-RenameMobile)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.GetMobiles

[Полная карточка: параметры, возврат и разбор](API-UO-GetMobiles)

```vb
SUB Main()
    # Параметров нет: используются FindDistance/FindVertical, без self.
    # Количество — число подходящих Mobile. Вещи и тайлы не включаются.

    VAR mobiles = UO.GetMobiles()
    UO.Print(STR(GetArrayLength(mobiles)))
END SUB
```

### UO.GetNotoriety

[Полная карточка: параметры, возврат и разбор](API-UO-GetNotoriety)

```vb
SUB Main()
    # Вызов без аргументов относится к self. Репутацию персонажа сохраняется в value.
    # STR преобразует число для вывода и не меняет смысл результата.

    VAR value = UO.GetNotoriety()
    UO.Print('GetNotoriety: ' + STR(value))
END SUB
```
