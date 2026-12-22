[Українська](CSharp-Events) · [Русский](RU-CSharp-Events) · [English](EN-CSharp-Events) · [Deutsch](DE-CSharp-Events) · [Français](FR-CSharp-Events) · [Italiano](IT-CSharp-Events) · [Español](ES-CSharp-Events) · [繁體中文](ZH-TW-CSharp-Events) · [日本語](JA-CSharp-Events) · [한국어](KO-CSharp-Events)

# Eventos y controladores

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

`event` permite firmar controladores mediante `+=` y eliminarlos mediante `-=`. El evento es planteado por el tipo que lo declaró. Un controlador de propiedad externa retiene al suscriptor, por lo que la suscripción debe cancelarse cuando ya no sea necesaria.


[Eventos del cliente de juego](ES-CSharp-Events#uo-client-events)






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

```csharp
sealed class Progress
{
    public event Action<int>? Changed;
    public void Report(int value) => Changed?.Invoke(value);
}

var progress = new Progress();
Action<int> handler = value => UO.Print($"Progress={value}");
progress.Changed += handler;
progress.Report(1);
progress.Changed -= handler;
```

```csharp
sealed class Signal
{
    public event EventHandler? Ready;
    public void Raise() => Ready?.Invoke(this, EventArgs.Empty);
}

var signal = new Signal();
signal.Ready += (_, _) => UO.Print("Ready");
signal.Raise();
```

Estos ejemplos describen eventos de sus propias clases C#. Los eventos del juego los proporciona por separado el anfitrión API; sus nombres, argumentos y ciclos de vida deben coincidir con la documentación del evento específico.

Documentación oficial: [Eventos y controladores - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/).

<a name="uo-client-events"></a>
## Eventos del cliente de juego

Suscríbete con `SubscribeEvent`. El controlador recibe un arreglo de argumentos en el orden indicado.

```csharp
IDisposable SubscribeEvent(string name, Action<object?[]> handler);
IDisposable SubscribeEvent(string name, Func<object?[], Task> handler);
```

<a name="uo-journalentry"></a>
### UO.JournalEntry

`string text, int serial, string name, int hue`. Nueva entrada del diario. serial contiene los 32 bits del identificador del hablante y hue indica el color del texto.

<a name="uo-hitpointschanged"></a>
### UO.HitPointsChanged

`int current, int previous`. Cambiaron los puntos de vida del personaje actual.

<a name="uo-manachanged"></a>
### UO.ManaChanged

`int current, int previous`. Cambió el maná del personaje actual.

<a name="uo-staminachanged"></a>
### UO.StaminaChanged

`int current, int previous`. Cambió la resistencia del personaje actual.

<a name="uo-connectionchanged"></a>
### UO.ConnectionChanged

`int online`. El personaje entró o salió del mundo de juego. 1 indica que está en juego y 0 que está fuera.

La suscripción recibe eventos nuevos. El estado inicial y las entradas previas no se reproducen. Cambiar de personaje establece nuevos valores de referencia. `using` cancela la suscripción al salir del bloque.

### Ejemplo para los puntos de vida

```csharp
using var subscription = SubscribeEvent("UO.HitPointsChanged", args =>
{
    int current = (int)args[0]!;
    int previous = (int)args[1]!;
    UO.Print($"HP: {previous} -> {current}");
});
await WaitAsync(10_000);
```
