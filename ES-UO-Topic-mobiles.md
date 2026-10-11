[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# Personajes y criaturas

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Personajes, NPC, monstruos y mascotas ya conocidos por el cliente. Serial define una criatura específica, body/type sus gráficos; estos son significados diferentes.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Players | [UO.GetMobiles](ES-API-UO-GetMobiles) · [UO.FindMobile](ES-API-UO-FindMobile) |
| NPC | [UO.IsNpc](ES-API-UO-IsNpc) · [UO.FindMobile](ES-API-UO-FindMobile) |
| Monsters | [UO.FindType](ES-API-UO-FindType) · [UO.FindMobile](ES-API-UO-FindMobile) |
| Pets | [UO.GetPetsCurrent](ES-API-UO-GetPetsCurrent) · [UO.GetPetsMax](ES-API-UO-GetPetsMax) |
| Followers | [UO.GetFollowers](ES-API-UO-GetFollowers) · [UO.GetFollowersMax](ES-API-UO-GetFollowersMax) |
| Name / Serial / Body | [UO.GetName](ES-API-UO-GetName) · [UO.GetSerial](ES-API-UO-GetSerial) · [UO.GetType](ES-API-UO-GetType) |
| Coordenadas | [UO.GetX](ES-API-UO-GetX) · [UO.GetY](ES-API-UO-GetY) · [UO.GetZ](ES-API-UO-GetZ) |
| Distance | [UO.GetDistance](ES-API-UO-GetDistance) |
| Notoriety | [UO.Notoriety](ES-API-UO-Notoriety) |
| Status | [UO.GetStatus](ES-API-UO-GetStatus) · [UO.Alive](ES-API-UO-Alive) · [UO.Dead](ES-API-UO-Dead) · [UO.Hidden](ES-API-UO-Hidden) · [UO.Poisoned](ES-API-UO-Poisoned) · [UO.Paralyzed](ES-API-UO-Paralyzed) |
| Rename | [UO.Rename](ES-API-UO-Rename) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Jugadores / NPC / Monstruos

[UO.GetMobile](ES-API-UO-GetMobile) · [UO.GetMobiles](ES-API-UO-GetMobiles) · [UO.IsNpc](ES-API-UO-IsNpc)

### Mascotas / Followers

[UO.Followers](ES-API-UO-Followers) · [UO.GetFollowers](ES-API-UO-GetFollowers) · [UO.FollowersMax](ES-API-UO-FollowersMax) · [UO.GetFollowersMax](ES-API-UO-GetFollowersMax) · [UO.PetsCurrent](ES-API-UO-PetsCurrent) · [UO.GetPetsCurrent](ES-API-UO-GetPetsCurrent) · [UO.PetsMax](ES-API-UO-PetsMax) · [UO.GetPetsMax](ES-API-UO-GetPetsMax)

### Notoriety

[UO.Notoriety](ES-API-UO-Notoriety) · [UO.GetNotoriety](ES-API-UO-GetNotoriety)

### Rename

[UO.CanChangeName](ES-API-UO-CanChangeName) · [UO.MobileCanBeRenamed](ES-API-UO-MobileCanBeRenamed) · [UO.Rename](ES-API-UO-Rename) · [UO.RenameMobile](ES-API-UO-RenameMobile)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetMobiles

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetMobiles)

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

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetNotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```
