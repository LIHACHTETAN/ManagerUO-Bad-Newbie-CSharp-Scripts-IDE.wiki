[Українська](CSharp-Loops) · [Русский](RU-CSharp-Loops) · [English](EN-CSharp-Loops) · [Deutsch](DE-CSharp-Loops) · [Français](FR-CSharp-Loops) · [Italiano](IT-CSharp-Loops) · [Español](ES-CSharp-Loops) · [繁體中文](ZH-TW-CSharp-Loops) · [日本語](JA-CSharp-Loops) · [한국어](KO-CSharp-Loops)

# Bucles, romper, continuar y regresar.

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

`for` especifica la acción, condición y cambio inicial; `foreach` itera a través de la secuencia; `while` verifica la condición antes de la iteración; `do` - después de eso. `break` finaliza el ciclo, `continue` pasa a la siguiente iteración, `return` sale del método o script.




<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
    System.Console.WriteLine(i);
```

Resultado:

```text
0
1
2
```

<!-- SIMPLE-CSharp-END -->

```csharp
for (int attempt = 1; attempt <= 3; attempt++)
{
    UO.Print($"Attempt {attempt}");
    await WaitAsync(100);
}
```

```csharp
string[] names = ["self", "backpack", "lasttarget"];
foreach (string name in names)
{
    if (name == "backpack") continue;
    UO.Print(UO.GetSerial(name));
}
```

```csharp
int left = 3;
while (left > 0)
{
    left--;
    await WaitAsync(50);
}
do
{
    UO.Print("Runs at least once");
} while (false);
```

Los scripts en segundo plano infinitos deben tener una condición clara de parada y espera cuando se espera un estado externo. `goto` existe en el lenguaje, pero los bucles y métodos regulares suelen ser más claros.

Documentación oficial: [Bucles, pausas, continuar y regresar - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements).

