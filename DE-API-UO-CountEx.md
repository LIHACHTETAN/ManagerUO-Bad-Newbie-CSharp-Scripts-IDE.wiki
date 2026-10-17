[Українська](API-UO-CountEx) · [Русский](RU-API-UO-CountEx) · [English](EN-API-UO-CountEx) · [Deutsch](DE-API-UO-CountEx) · [Français](FR-API-UO-CountEx) · [Italiano](IT-API-UO-CountEx) · [Español](ES-API-UO-CountEx) · [繁體中文](ZH-TW-API-UO-CountEx) · [日本語](JA-API-UO-CountEx) · [한국어](KO-API-UO-CountEx)

# UO.CountEx

```csharp
int UO.CountEx(object? objType, object? color, object? container);
```

Zählt Gegenstandseinheiten direkt im Behälter, ohne verschachtelte Taschen zu durchsuchen. Bei Bodensuche zählen auch passende Figuren/NPCs jeweils als eine Einheit. FindDistance, FindVertical und Ignore gelten weiterhin. FindItem, FindCount, FindFullQuantity und GetFoundItems bleiben unverändert.

objType ist die Grafik/type, nicht die Seriennummer; color ist der Farbton. -1 oder 0xFFFF erlaubt jeden Typ/Farbton. container ist die Behälter-ID: UO.Backpack() für den Rucksack, UO.Ground() für den Boden. Rückgabe int: Summe von max(1, Amount), 0 bei keinem Treffer. Nur bereits empfangene Inhalte werden berücksichtigt; Taschen werden nicht automatisch geöffnet.

## Beispiele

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

## Implementierung

[`ClassicUOInjectionApiBridge.CountDirectItems`](DE-Runtime-Helpers-7#helper-7c10a0538c670815) → `MatchesFindIdentity` / `MatchesFindContainer` / `MatchesFindMobile`.
