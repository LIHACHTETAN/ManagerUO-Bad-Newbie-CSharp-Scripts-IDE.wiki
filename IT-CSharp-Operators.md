[Українська](CSharp-Operators) · [Русский](RU-CSharp-Operators) · [English](EN-CSharp-Operators) · [Deutsch](DE-CSharp-Operators) · [Français](FR-CSharp-Operators) · [Italiano](IT-CSharp-Operators) · [Español](ES-CSharp-Operators) · [繁體中文](ZH-TW-CSharp-Operators) · [日本語](JA-CSharp-Operators) · [한국어](KO-CSharp-Operators)

# Operatori e ordine di valutazione

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

| Gruppo | Operatori |
| --- | --- |
| Aritmetica | `+ - * / % ++ --` |
| Confronto | `== != < > <= >=` |
| Logica | `! && ||` |
| Bit | `~ & | ^ << >> >>>` |
| Prisvaivanie | `= += -= *= /= %= &= |= ^= <<= >>= >>>= ??=` |
| Condizioni e null | `?: ?? ?. ?[]` |
| Tipi e oggetti | `is as typeof sizeof new default` |
| Accesso e intervalli | `. [] ^ ..` |

La divisione intera elimina la parte frazionaria. `&&` e `||` valutano il secondo operando solo quando necessario. Le parentesi rendono esplicito l'ordine di espressione. `&` e `|` possono essere applicati anche a `bool`, valutando entrambi gli operandi.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(2 + 3 * 4);
System.Console.WriteLine((2 + 3) * 4);
```

Risultato:

```text
14
20
```

<!-- SIMPLE-CSharp-END -->

```csharp
int hp = 50;
int maximum = 100;
bool shouldWait = maximum > 0 && hp * 100 / maximum < 60;
string state = shouldWait ? "low" : "ready";
UO.Print(state);
```

```csharp
int flags = 0b0010;
flags |= 0b0100;
bool hasFlag = (flags & 0b0100) != 0;
UO.Print($"Mask={flags}, enabled={hasFlag}");
```

Documentazione ufficiale: [Operatori e valutazione - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).

