[Українська](CSharp-Types) · [Русский](RU-CSharp-Types) · [English](EN-CSharp-Types) · [Deutsch](DE-CSharp-Types) · [Français](FR-CSharp-Types) · [Italiano](IT-CSharp-Types) · [Español](ES-CSharp-Types) · [繁體中文](ZH-TW-CSharp-Types) · [日本語](JA-CSharp-Types) · [한국어](KO-CSharp-Types)

# Todos los tipos incorporados

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

| Tipo | Destino |
| --- | --- |
| `bool` | Booleano |
| `byte`, `sbyte`, `short`, `ushort` | Enteros pequeños |
| `int`, `uint`, `long`, `ulong` | Enteros con y sin signo |
| `nint`, `nuint` | Enteros del tamaño de un puntero de proceso |
| `float`, `double` | Números de coma flotante |
| `decimal` | Cálculos decimales |
| `char` | Unidad de código UTF-16 |
| `string` | Texto inmutable |
| `object` | Tipo de base común |
| `dynamic` | Vinculación de operaciones en tiempo de ejecución |

Los tipos de valores incluyen números, `bool`, `char`, estructuras y enumeraciones. Las clases, matrices, cadenas, interfaces y delegados son tipos de referencia. Asignar a una estructura copia su valor; La asignación de referencia puede dejar dos variables con un objeto.




<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 3;
string name = "Ore";
bool ready = true;
System.Console.WriteLine($"{name}:{count}:{ready}");
```

Resultado:

```text
Ore:3:True
```

<!-- SIMPLE-CSharp-END -->

```csharp
int hp = 50;
double fraction = hp / 100.0;
decimal price = 12.50m;
string text = $"HP={hp}, fraction={fraction:F2}, price={price}";
UO.Print(text);
```

`var` infiere el tipo a partir de la expresión inicial; no es un tipo dinámico separado. `void` significa que no hay valor de retorno para el método. `default(T)` crea un valor predeterminado para `T`.

```csharp
var count = 3;
object boxed = count;
int restored = (int)boxed;
UO.Print(restored.ToString());
```

Documentación oficial: [Todos los tipos integrados - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/built-in-types).

