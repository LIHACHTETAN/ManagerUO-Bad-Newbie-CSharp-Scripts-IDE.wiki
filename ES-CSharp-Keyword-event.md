[Українська](CSharp-Keyword-event) · [Русский](RU-CSharp-Keyword-event) · [English](EN-CSharp-Keyword-event) · [Deutsch](DE-CSharp-Keyword-event) · [Français](FR-CSharp-Keyword-event) · [Italiano](IT-CSharp-Keyword-event) · [Español](ES-CSharp-Keyword-event) · [繁體中文](ZH-TW-CSharp-Keyword-event) · [日本語](JA-CSharp-Keyword-event) · [한국어](KO-CSharp-Keyword-event)

# C#: `event`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Declare un mensaje al que el código externo se suscribe con += y cancela la suscripción con -=. La llamada suele pertenecer al tipo propietario.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var source = new Source();
source.Changed += () => System.Console.WriteLine("Changed");
source.Raise();
class Source { public event System.Action? Changed; public void Raise() => Changed?.Invoke(); }
```

Resultado:

```text
Changed
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
public event Action? Changed;
```

## Ejemplo 1: forma básica

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Notifier source = new();
        Action<string> handler = text => Console.WriteLine(text);
        source.Message += handler; source.Publish("Ready");
        source.Message -= handler;
    }
}
public class Notifier { public event Action<string>? Message; public void Publish(string text) { Message?.Invoke(text); } }
```

## Ejemplo 2: otra forma práctica

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Notifier source = new();
        Action handler = () => Console.WriteLine("Changed");
        source.Changed += handler; source.Publish(); source.Changed -= handler; source.Publish();
    }
}
public class Notifier { private Action? handlers; public event Action Changed { add { handlers += value; } remove { handlers -= value; } } public void Publish() { handlers?.Invoke(); } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/event).
