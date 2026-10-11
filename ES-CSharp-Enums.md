[Українська](CSharp-Enums) · [Русский](RU-CSharp-Enums) · [English](EN-CSharp-Enums) · [Deutsch](DE-CSharp-Enums) · [Français](FR-CSharp-Enums) · [Italiano](IT-CSharp-Enums) · [Español](ES-CSharp-Enums) · [繁體中文](ZH-TW-CSharp-Enums) · [日本語](JA-CSharp-Enums) · [한국어](KO-CSharp-Enums)

# Enumeraciones y banderas de bits

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

`enum` especifica valores enteros con nombre. Es conveniente utilizarlo para estados de escenario. Los indicadores de bits suelen tener potencias de dos valores y un atributo `[Flags]`. Convertir un número en una enumeración no garantiza en sí mismo que se declare el valor.




<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
State state = State.Ready;
System.Console.WriteLine(state);
enum State { Idle, Ready }
```

Resultado:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

```csharp
enum ScriptMode { Idle, Searching, Completed }
ScriptMode mode = ScriptMode.Searching;
UO.Print(mode.ToString());
```

```csharp
[Flags]
enum Checks { None = 0, Health = 1, Weight = 2, Target = 4 }
Checks enabled = Checks.Health | Checks.Weight;
bool checkHealth = (enabled & Checks.Health) != 0;
UO.Print($"Enabled={enabled}, health={checkHealth}");
```

Para la interfaz, utilice nombres de estado claros. El valor `Completed` describe el estado de su algoritmo y no confirma automáticamente la respuesta del servidor del juego.

Documentación oficial: [Enumeraciones e indicadores de bits - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum).

