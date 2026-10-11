[Українська](CSharp-Patterns) · [Русский](RU-CSharp-Patterns) · [English](EN-CSharp-Patterns) · [Deutsch](DE-CSharp-Patterns) · [Français](FR-CSharp-Patterns) · [Italiano](IT-CSharp-Patterns) · [Español](ES-CSharp-Patterns) · [繁體中文](ZH-TW-CSharp-Patterns) · [日本語](JA-CSharp-Patterns) · [한국어](KO-CSharp-Patterns)

# Corrispondenza del modello

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

Il modello controlla contemporaneamente il valore e può recuperare i dati. Sono disponibili modelli per costanti, tipi, proprietà, posizioni, relazioni, elenchi e combinazioni logiche `and`, `or`, `not`. `_` denota un valore scartato.

```csharp
object value = "backpack";
if (value is string { Length: > 0 } name)
{
    UO.Print(name);
}
```

```csharp
int[] numbers = [1, 2, 3];
string shape = numbers switch
{
    [1, .., 3] => "starts with 1 and ends with 3",
    [] => "empty",
    _ => "other"
};
UO.Print(shape);
```

Documentazione ufficiale: [Corrispondenza dei modelli - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns).
