[Українська](API-UO-TicksAnim) · [Русский](RU-API-UO-TicksAnim) · [English](EN-API-UO-TicksAnim) · [Deutsch](DE-API-UO-TicksAnim) · [Français](FR-API-UO-TicksAnim) · [Italiano](IT-API-UO-TicksAnim) · [Español](ES-API-UO-TicksAnim) · [繁體中文](ZH-TW-API-UO-TicksAnim) · [日本語](JA-API-UO-TicksAnim) · [한국어](KO-API-UO-TicksAnim)

# UO.TicksAnim

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.TicksAnim();
```

Lee la marca guardada TicksAnim.

## Parámetros

No hay parámetros.

## Valor devuelto

int: marca UO.Timer en décimas de segundo desde el inicio del tiempo de ejecución. 0 - la marca aún no se ha fijado o el evento ocurrió en la primera décima de segundo; No son milisegundos ni tiempo calendario.

## Comportamiento

- Devuelve el campo ticksAnim. Se actualiza mediante Morph o mediante un resultado distinto de cero Move; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.
- UO.Timer() - la marca calcula la edad en décimas de segundo. Las marcas no se comparan entre diferentes tiempos de ejecución.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.TicksAnim();
UO.Print("TicksAnim: " + Convert.ToString(result));
```

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee la marca guardada TicksAnim.

```csharp
var stamp = UO.TicksAnim();
UO.Print(stamp);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Devuelve el campo ticksAnim. Se actualiza mediante Morph o mediante un resultado distinto de cero Move; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksAnim();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- UO.Timer() - la marca calcula la edad en décimas de segundo. Las marcas no se comparan entre diferentes tiempos de ejecución.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.TicksAnim();
        UO.Wait(250);
        var after = UO.TicksAnim();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

### `UO.TicksAnim()` — `UO.TicksAnim()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksAnim`](ES-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoticksanim).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TicksAnim() => ticksAnim;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
