[Українська](CSharp-Attributes-Reflection) · [Русский](RU-CSharp-Attributes-Reflection) · [English](EN-CSharp-Attributes-Reflection) · [Deutsch](DE-CSharp-Attributes-Reflection) · [Français](FR-CSharp-Attributes-Reflection) · [Italiano](IT-CSharp-Attributes-Reflection) · [Español](ES-CSharp-Attributes-Reflection) · [繁體中文](ZH-TW-CSharp-Attributes-Reflection) · [日本語](JA-CSharp-Attributes-Reflection) · [한국어](KO-CSharp-Attributes-Reflection)

# Attributi, riflessione e dinamica

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

L'attributo memorizza i metadati dell'annuncio; non esegue necessariamente l'azione stessa. La riflessione legge le informazioni sui tipi e sui membri in fase di esecuzione. `nameof` restituisce il nome dell'elemento, `typeof` restituisce l'oggetto `Type`. `dynamic` posticipa l'operazione di associazione fino all'esecuzione.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Type type = typeof(string);
System.Console.WriteLine(type.Name);
System.Console.WriteLine(type.IsValueType);
```

Risultato:

```text
String
False
```

<!-- SIMPLE-CSharp-END -->

```csharp
sealed class Example
{
    public string Name { get; set; } = "sample";
}
Type type = typeof(Example);
foreach (var property in type.GetProperties())
{
    UO.Print(property.Name);
}
```

```csharp
dynamic value = new { Name = "Ore", Amount = 3 };
UO.Print($"{value.Name}: {value.Amount}");
```

La riflessione e la dinamica non forniscono l'accesso ai dati di gioco che il client non ha ricevuto. Quando si chiama un membro sconosciuto tramite dinamico, si verifica un errore in fase di runtime; il codice digitato normale spesso lo rileva prima dell'esecuzione.

Documentazione ufficiale: [Attributi, riflessione e dinamica - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/reflection-and-attributes/).

