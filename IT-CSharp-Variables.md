[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# Variabili, costanti e ambito

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

Una variabile deve essere dichiarata prima di essere utilizzata e assegnarle un valore prima di essere letta. Il nome locale è visibile all'interno del suo blocco; parametro - all'interno del metodo. `const` specifica un valore in fase di compilazione, `readonly` limita l'assegnazione del campo a un costruttore o una dichiarazione.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
const int Limit = 10;
System.Console.WriteLine($"{count}/{Limit}");
```

Risultato:

```text
5/10
```

<!-- SIMPLE-CSharp-END -->

```csharp
const int MaximumAttempts = 3;
int completed = 0;
for (int attempt = 0; attempt < MaximumAttempts; attempt++)
{
    completed++;
}
UO.Print($"Completed: {completed}");
```

Un campo statico appartiene al tipo ed è condiviso dalle sue istanze durante una singola esecuzione. Ogni avvio di `.csx`, `.cs` o `.csproj` isola i tipi definiti dall’utente e i loro campi statici; la cache del codice compilato non conserva questi campi tra gli avvii. I dati statici delle librerie .NET e dell’host condivise rimangono comuni: non usarli per dati di un singolo personaggio.

```csharp
sealed class Options
{
    public readonly int Delay;
    public Options(int delay) => Delay = delay;
}

var options = new Options(100);
await WaitAsync(options.Delay);
```

Documentazione ufficiale: [Variabili, costanti e ambito - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations).

