[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# Personaggi e creature

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Personaggi, NPC, mostri e animali domestici già conosciuti dal cliente. Serial definisce una creatura specifica, body/type la sua grafica; questi sono significati diversi.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Players | [UO.GetMobiles](IT-API-UO-GetMobiles) · [UO.FindMobile](IT-API-UO-FindMobile) |
| NPC | [UO.IsNpc](IT-API-UO-IsNpc) · [UO.FindMobile](IT-API-UO-FindMobile) |
| Monsters | [UO.FindType](IT-API-UO-FindType) · [UO.FindMobile](IT-API-UO-FindMobile) |
| Pets | [UO.GetPetsCurrent](IT-API-UO-GetPetsCurrent) · [UO.GetPetsMax](IT-API-UO-GetPetsMax) |
| Followers | [UO.GetFollowers](IT-API-UO-GetFollowers) · [UO.GetFollowersMax](IT-API-UO-GetFollowersMax) |
| Name / Serial / Body | [UO.GetName](IT-API-UO-GetName) · [UO.GetSerial](IT-API-UO-GetSerial) · [UO.GetType](IT-API-UO-GetType) |
| Coordinate | [UO.GetX](IT-API-UO-GetX) · [UO.GetY](IT-API-UO-GetY) · [UO.GetZ](IT-API-UO-GetZ) |
| Distance | [UO.GetDistance](IT-API-UO-GetDistance) |
| Notoriety | [UO.Notoriety](IT-API-UO-Notoriety) |
| Status | [UO.GetStatus](IT-API-UO-GetStatus) · [UO.Alive](IT-API-UO-Alive) · [UO.Dead](IT-API-UO-Dead) · [UO.Hidden](IT-API-UO-Hidden) · [UO.Poisoned](IT-API-UO-Poisoned) · [UO.Paralyzed](IT-API-UO-Paralyzed) |
| Rename | [UO.Rename](IT-API-UO-Rename) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Giocatori / NPC / Mostri

[UO.GetMobile](IT-API-UO-GetMobile) · [UO.GetMobiles](IT-API-UO-GetMobiles) · [UO.IsNpc](IT-API-UO-IsNpc)

### Animali domestici / Followers

[UO.Followers](IT-API-UO-Followers) · [UO.GetFollowers](IT-API-UO-GetFollowers) · [UO.FollowersMax](IT-API-UO-FollowersMax) · [UO.GetFollowersMax](IT-API-UO-GetFollowersMax) · [UO.PetsCurrent](IT-API-UO-PetsCurrent) · [UO.GetPetsCurrent](IT-API-UO-GetPetsCurrent) · [UO.PetsMax](IT-API-UO-PetsMax) · [UO.GetPetsMax](IT-API-UO-GetPetsMax)

### Notoriety

[UO.Notoriety](IT-API-UO-Notoriety) · [UO.GetNotoriety](IT-API-UO-GetNotoriety)

### Rename

[UO.CanChangeName](IT-API-UO-CanChangeName) · [UO.MobileCanBeRenamed](IT-API-UO-MobileCanBeRenamed) · [UO.Rename](IT-API-UO-Rename) · [UO.RenameMobile](IT-API-UO-RenameMobile)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.GetMobiles

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetMobiles)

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

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetNotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```
