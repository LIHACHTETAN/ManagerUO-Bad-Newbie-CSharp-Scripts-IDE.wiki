[Українська](API-UO-Morph) · [Русский](RU-API-UO-Morph) · [English](EN-API-UO-Morph) · [Deutsch](DE-API-UO-Morph) · [Français](FR-API-UO-Morph) · [Italiano](IT-API-UO-Morph) · [Español](ES-API-UO-Morph) · [繁體中文](ZH-TW-API-UO-Morph) · [日本語](JA-API-UO-Morph) · [한국어](KO-API-UO-Morph)

# UO.Morph

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Morph(object? arg0);
```

Cambia localmente el graphic del personaje actual.

## Parámetros

- `type` - int body graphic o la cadena type resuelta por ResolveType. 0 restaura graphic guardado con el primer Morph; un número distinto de cero se reduce a ushort.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Puente.Morph sin Player no cambia nada. La primera vez que se llama, guarda _originalGraphic y luego lo asigna a Player.Graphic. Actualizaciones en tiempo de ejecución ticksAnim=Timer incluso si falta el reproductor.
- Esta es una apariencia local, no una transformación del servidor o un cambio en la raza/habilidades disponibles. Esta función de puente no verifica los valores fuera de ushort y se reducen a bits 16.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia localmente el graphic del personaje actual.

```csharp
UO.Morph("0x0190");
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Puente.Morph sin Player no cambia nada. La primera vez que se llama, guarda _originalGraphic y luego lo asigna a Player.Graphic. Actualizaciones en tiempo de ejecución ticksAnim=Timer incluso si falta el reproductor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Morph(0);
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Esta es una apariencia local, no una transformación del servidor o un cambio en la raza/habilidades disponibles. Esta función de puente no verifica los valores fuera de ushort y se reducen a bits 16.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```
