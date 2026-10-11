[Українська](CSharp-Collections) · [Русский](RU-CSharp-Collections) · [English](EN-CSharp-Collections) · [Deutsch](DE-CSharp-Collections) · [Français](FR-CSharp-Collections) · [Italiano](IT-CSharp-Collections) · [Español](ES-CSharp-Collections) · [繁體中文](ZH-TW-CSharp-Collections) · [日本語](JA-CSharp-Collections) · [한국어](KO-CSharp-Collections)

# Elenco, Dizionario, HashSet, Code e Stack

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

Le raccolte vengono selezionate tramite operazioni: `List<T>` memorizza un elenco mutabile ordinato, `Dictionary<TKey,TValue>` - valori per chiave, `HashSet<T>` - valori univoci, `Queue<T>` - ordine FIFO, `Stack<T>` - LIFO. Il parametro generico specifica il tipo di elemento.

```csharp
var visited = new HashSet<string>(StringComparer.OrdinalIgnoreCase);
visited.Add("backpack");
visited.Add("BACKPACK");
UO.Print($"Unique names: {visited.Count}");
```

```csharp
var delays = new Dictionary<string, int>
{
    ["short"] = 100,
    ["long"] = 500
};
if (delays.TryGetValue("short", out int delay))
{
    await WaitAsync(delay);
}
var queue = new Queue<string>();
queue.Enqueue("first");
queue.Enqueue("second");
UO.Print(queue.Dequeue());
```

Non modificare una raccolta regolare durante il suo `foreach` senza un algoritmo adatto. Per il funzionamento simultaneo dei thread, esistono raccolte simultanee separate; non rendono le operazioni di gioco thread-safe da sole.

Documentazione ufficiale: [Elenco, dizionario, HashSet, code e stack - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/collections).
