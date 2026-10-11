[Українська](API-UO-UseSelfPaperdollScroll) · [Русский](RU-API-UO-UseSelfPaperdollScroll) · [English](EN-API-UO-UseSelfPaperdollScroll) · [Deutsch](DE-API-UO-UseSelfPaperdollScroll) · [Français](FR-API-UO-UseSelfPaperdollScroll) · [Italiano](IT-API-UO-UseSelfPaperdollScroll) · [Español](ES-API-UO-UseSelfPaperdollScroll) · [繁體中文](ZH-TW-API-UO-UseSelfPaperdollScroll) · [日本語](JA-API-UO-UseSelfPaperdollScroll) · [한국어](KO-API-UO-UseSelfPaperdollScroll)

# UO.UseSelfPaperdollScroll

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.UseSelfPaperdollScroll();
```

Utiliza el personaje actual, normalmente abriendo un muñeco de papel.

## Parámetros

No hay parámetros.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteClientApiCompatibility llama al puente.UseObject(puente.Self). No se puede leer ni hacer clic por separado en el elemento paperdoll; esta es la solicitud normal UseObject para self.
- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Utiliza el personaje actual, normalmente abriendo un muñeco de papel.

```csharp
UO.UseSelfPaperdollScroll();
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteClientApiCompatibility llama al puente.UseObject(puente.Self). No se puede leer ni hacer clic por separado en el elemento paperdoll; esta es la solicitud normal UseObject para self.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Self() != 0))
    {
        UO.UseSelfPaperdollScroll();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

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
        UO.UseSelfPaperdollScroll();
        UO.Wait(500);
        UO.Print(UO.Name());
        return null;
    }
}
```
