[Українська](CSharp-Syntax) · [Русский](RU-CSharp-Syntax) · [English](EN-CSharp-Syntax) · [Deutsch](DE-CSharp-Syntax) · [Français](FR-CSharp-Syntax) · [Italiano](IT-CSharp-Syntax) · [Español](ES-CSharp-Syntax) · [繁體中文](ZH-TW-CSharp-Syntax) · [日本語](JA-CSharp-Syntax) · [한국어](KO-CSharp-Syntax)

# Sintassi, commenti e nomi

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

I nomi fanno distinzione tra maiuscole e minuscole: `value` e `Value` sono identificatori diversi. La parola chiave può essere utilizzata come nome con `@`, ad esempio `@event`. Gli spazi in genere separano i token e `{ }` definisce un blocco. Commenti `//` continua fino alla fine della riga, `/* */` si estende su più righe.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
// A statement ends with a semicolon.
int count = 3;
System.Console.WriteLine(count);
```

Risultato:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```csharp
// A short local report.
int @event = 1;
/* This block does not execute. */
UO.Print($"Event number: {@event}");
```

I valori letterali specificano numeri, stringhe, caratteri, `true`, `false` e `null`. Unicode è accettabile in stringhe e nomi. Non confondere il carattere `'A'` con la stringa `"A"`.

```csharp
int graphic = 0x0EED;
int mask = 0b0011;
long large = 1_000_000L;
char letter = 'A';
bool ready = true;
UO.Print($"{graphic}, {mask}, {large}, {letter}, {ready}");
```

Documentazione ufficiale: [Sintassi, commenti e nomi - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/).

