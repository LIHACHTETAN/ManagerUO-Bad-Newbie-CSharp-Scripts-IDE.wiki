[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# Personnages et créatures

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Personnages, NPC, monstres et familiers déjà connus du client. Serial définit une créature spécifique, body/type ses graphismes ; ce sont des significations différentes.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Players | [UO.GetMobiles](FR-API-UO-GetMobiles) · [UO.FindMobile](FR-API-UO-FindMobile) |
| NPC | [UO.IsNpc](FR-API-UO-IsNpc) · [UO.FindMobile](FR-API-UO-FindMobile) |
| Monsters | [UO.FindType](FR-API-UO-FindType) · [UO.FindMobile](FR-API-UO-FindMobile) |
| Pets | [UO.GetPetsCurrent](FR-API-UO-GetPetsCurrent) · [UO.GetPetsMax](FR-API-UO-GetPetsMax) |
| Followers | [UO.GetFollowers](FR-API-UO-GetFollowers) · [UO.GetFollowersMax](FR-API-UO-GetFollowersMax) |
| Name / Serial / Body | [UO.GetName](FR-API-UO-GetName) · [UO.GetSerial](FR-API-UO-GetSerial) · [UO.GetType](FR-API-UO-GetType) |
| Coordonnées | [UO.GetX](FR-API-UO-GetX) · [UO.GetY](FR-API-UO-GetY) · [UO.GetZ](FR-API-UO-GetZ) |
| Distance | [UO.GetDistance](FR-API-UO-GetDistance) |
| Notoriety | [UO.Notoriety](FR-API-UO-Notoriety) |
| Status | [UO.GetStatus](FR-API-UO-GetStatus) · [UO.Alive](FR-API-UO-Alive) · [UO.Dead](FR-API-UO-Dead) · [UO.Hidden](FR-API-UO-Hidden) · [UO.Poisoned](FR-API-UO-Poisoned) · [UO.Paralyzed](FR-API-UO-Paralyzed) |
| Rename | [UO.Rename](FR-API-UO-Rename) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Joueurs / NPC / Monstres

[UO.GetMobile](FR-API-UO-GetMobile) · [UO.GetMobiles](FR-API-UO-GetMobiles) · [UO.IsNpc](FR-API-UO-IsNpc)

### Animaux / Followers

[UO.Followers](FR-API-UO-Followers) · [UO.GetFollowers](FR-API-UO-GetFollowers) · [UO.FollowersMax](FR-API-UO-FollowersMax) · [UO.GetFollowersMax](FR-API-UO-GetFollowersMax) · [UO.PetsCurrent](FR-API-UO-PetsCurrent) · [UO.GetPetsCurrent](FR-API-UO-GetPetsCurrent) · [UO.PetsMax](FR-API-UO-PetsMax) · [UO.GetPetsMax](FR-API-UO-GetPetsMax)

### Notoriety

[UO.Notoriety](FR-API-UO-Notoriety) · [UO.GetNotoriety](FR-API-UO-GetNotoriety)

### Rename

[UO.CanChangeName](FR-API-UO-CanChangeName) · [UO.MobileCanBeRenamed](FR-API-UO-MobileCanBeRenamed) · [UO.Rename](FR-API-UO-Rename) · [UO.RenameMobile](FR-API-UO-RenameMobile)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetMobiles

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetMobiles)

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

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetNotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```
