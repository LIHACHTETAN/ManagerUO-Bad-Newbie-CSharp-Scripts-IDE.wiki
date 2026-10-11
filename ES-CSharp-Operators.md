[Українська](CSharp-Operators) · [Русский](RU-CSharp-Operators) · [English](EN-CSharp-Operators) · [Deutsch](DE-CSharp-Operators) · [Français](FR-CSharp-Operators) · [Italiano](IT-CSharp-Operators) · [Español](ES-CSharp-Operators) · [繁體中文](ZH-TW-CSharp-Operators) · [日本語](JA-CSharp-Operators) · [한국어](KO-CSharp-Operators)

# Operadores y orden de evaluación.

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

| Grupo | Operadores |
| --- | --- |
| Aritmética | `+ - * / % ++ --` |
| Comparación | `== != < > <= >=` |
| Lógica | `! && ||` |
| Puntas | `~ & | ^ << >> >>>` |
| Prisvaivanie | `= += -= *= /= %= &= |= ^= <<= >>= >>>= ??=` |
| Condiciones y null | `?: ?? ?. ?[]` |
| Tipos y objetos | `is as typeof sizeof new default` |
| Accesos y alcances | `. [] ^ ..` |

La división de números enteros descarta la parte fraccionaria. `&&` y `||` evalúan el segundo operando solo cuando es necesario. Los paréntesis hacen explícito el orden de expresión. `&` y `|` también se pueden aplicar a `bool`, evaluando ambos operandos.




<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(2 + 3 * 4);
System.Console.WriteLine((2 + 3) * 4);
```

Resultado:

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

Documentación oficial: [Operadores y evaluación - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).

