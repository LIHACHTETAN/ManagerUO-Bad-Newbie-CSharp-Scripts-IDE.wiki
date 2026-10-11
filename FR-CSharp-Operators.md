[Українська](CSharp-Operators) · [Русский](RU-CSharp-Operators) · [English](EN-CSharp-Operators) · [Deutsch](DE-CSharp-Operators) · [Français](FR-CSharp-Operators) · [Italiano](IT-CSharp-Operators) · [Español](ES-CSharp-Operators) · [繁體中文](ZH-TW-CSharp-Operators) · [日本語](JA-CSharp-Operators) · [한국어](KO-CSharp-Operators)

# Opérateurs et ordre d'évaluation

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

| Groupe | Opérateurs |
| --- | --- |
| Arithmétique | `+ - * / % ++ --` |
| Comparaison | `== != < > <= >=` |
| Logique | `! && ||` |
| Morceaux | `~ & | ^ << >> >>>` |
| Prisvaïvanie | `= += -= *= /= %= &= |= ^= <<= >>= >>>= ??=` |
| Conditions et null | `?: ?? ?. ?[]` |
| Types et objets | `is as typeof sizeof new default` |
| Accès et gammes | `. [] ^ ..` |

La division entière supprime la partie fractionnaire. `&&` et `||` évaluent le deuxième opérande uniquement lorsque cela est nécessaire. Les parenthèses explicitent l’ordre d’expression. `&` et `|` peuvent également être appliqués à `bool`, évaluant les deux opérandes.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(2 + 3 * 4);
System.Console.WriteLine((2 + 3) * 4);
```

Résultat:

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

Documentation officielle : [Opérateurs et évaluation - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).

