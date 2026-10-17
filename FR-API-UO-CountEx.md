[Українська](API-UO-CountEx) · [Русский](RU-API-UO-CountEx) · [English](EN-API-UO-CountEx) · [Deutsch](DE-API-UO-CountEx) · [Français](FR-API-UO-CountEx) · [Italiano](IT-API-UO-CountEx) · [Español](ES-API-UO-CountEx) · [繁體中文](ZH-TW-API-UO-CountEx) · [日本語](JA-API-UO-CountEx) · [한국어](KO-API-UO-CountEx)

# UO.CountEx

```csharp
int UO.CountEx(object? objType, object? color, object? container);
```

Compte les unités directement dans le conteneur, sans parcourir les sacs imbriqués. Au sol, les personnages/PNJ correspondants comptent aussi chacun pour une unité. FindDistance, FindVertical et Ignore restent actifs. FindItem, FindCount, FindFullQuantity et GetFoundItems restent inchangés.

objType est le graphisme/type, pas le numéro de série ; color est la teinte. -1 ou 0xFFFF accepte tout type/teinte. container est l’ID du conteneur : UO.Backpack() pour le sac à dos, UO.Ground() pour le sol. Retour int : somme de max(1, Amount), 0 sans résultat. Seuls les contenus déjà reçus sont comptés ; les sacs ne sont pas ouverts automatiquement.

## Exemples

```csharp
int goldUnits = UO.CountEx(0x0EED, -1, UO.Backpack());
UO.Print(goldUnits.ToString());
```

```csharp
UO.FindTypeEx(0x0EED, -1, UO.Backpack(), false);
int previousFoundItem = UO.FindItem();
int bandages = UO.CountEx(0x0E21, -1, UO.Backpack());
bool searchPreserved = UO.FindItem() == previousFoundItem;
UO.Print($"{bandages}; {searchPreserved}");
```

```csharp
int units = CountBackpackUnits(0x0EED);
UO.Print(units.ToString());

int CountBackpackUnits(int graphic)
{
    return UO.CountEx(graphic, -1, UO.Backpack());
}
```

```csharp
var counter = new InventoryCounter(UO);
UO.Print(counter.CountGold().ToString());

class InventoryCounter(ClassicUO.CSharp.CSharpGameApi api)
{
    public int CountGold() => api.CountEx(0x0EED, -1, api.Backpack());
}
```

## Implémentation

[`ClassicUOInjectionApiBridge.CountDirectItems`](FR-Runtime-Helpers-7#helper-7c10a0538c670815) → `MatchesFindIdentity` / `MatchesFindContainer` / `MatchesFindMobile`.
