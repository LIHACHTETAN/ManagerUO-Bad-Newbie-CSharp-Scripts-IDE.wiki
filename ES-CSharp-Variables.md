[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# Variables, constantes y alcance

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

Una variable debe declararse antes de usarse y debe asignarse un valor antes de leerse. El nombre local es visible dentro de su bloque; parámetro - dentro del método. `const` especifica un valor en tiempo de compilación, `readonly` limita la asignación de campo a un constructor o declaración.

```csharp
const int MaximumAttempts = 3;
int completed = 0;
for (int attempt = 0; attempt < MaximumAttempts; attempt++)
{
    completed++;
}
UO.Print($"Completed: {completed}");
```

En un script, se prefieren las variables regulares y las instancias de clases individuales. Los campos estáticos pertenecen al tipo, por lo que el script compilado en caché puede conservarlos entre ejecuciones. No utilice `static` para datos de caracteres específicos.

```csharp
sealed class Options
{
    public readonly int Delay;
    public Options(int delay) => Delay = delay;
}

var options = new Options(100);
await WaitAsync(options.Delay);
```

Documentación oficial: [Variables, constantes y alcance - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations).
