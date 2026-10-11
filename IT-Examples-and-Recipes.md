[Українська](Examples-and-Recipes) · [Русский](RU-Examples-and-Recipes) · [English](EN-Examples-and-Recipes) · [Deutsch](DE-Examples-and-Recipes) · [Français](FR-Examples-and-Recipes) · [Italiano](IT-Examples-and-Recipes) · [Español](ES-Examples-and-Recipes) · [繁體中文](ZH-TW-Examples-and-Recipes) · [日本語](JA-Examples-and-Recipes) · [한국어](KO-Examples-and-Recipes)

# Esempi di script C#

Tutti gli esempi vengono salvati come `.csx`. Usano i dati di gioco della sessione corrente.

## Messaggio locale

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
```

## Diversi controlli delle coordinate

```csharp
for (int i = 0; i < 3; i++)
{
    UO.Print($"Position: {UO.GetX()}, {UO.GetY()}, {UO.GetZ()}");
    await WaitAsync(500);
}
```

## Collezioni e calcoli

```csharp
var values = new List<int> { 2, 3, 4 };
int total = values.Sum();
UO.Print($"Total = {total}");
```

## Lanciare argomentazioni

```csharp
string message = Args.Length > 0 ? Args[0] : "No arguments";
UO.Print(message);
```

La sintassi, l'asincrono, le chiamate UO e la suddivisione degli argomenti vengono controllati dalla sonda C# automatica. La risposta del server reale viene controllata separatamente.
