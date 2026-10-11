[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# Variabili, costanti e ambito

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

Una variabile deve essere dichiarata prima di essere utilizzata e assegnarle un valore prima di essere letta. Il nome locale è visibile all'interno del suo blocco; parametro - all'interno del metodo. `const` specifica un valore in fase di compilazione, `readonly` limita l'assegnazione del campo a un costruttore o una dichiarazione.

```csharp
const int MaximumAttempts = 3;
int completed = 0;
for (int attempt = 0; attempt < MaximumAttempts; attempt++)
{
    completed++;
}
UO.Print($"Completed: {completed}");
```

In uno script si preferiscono variabili regolari e istanze di classi individuali. I campi statici sono di proprietà del tipo, quindi lo script compilato memorizzato nella cache può conservarli tra le esecuzioni. Non utilizzare `static` per dati di caratteri specifici.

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
