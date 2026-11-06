[Українська](API-UO-ShardName) · [Русский](RU-API-UO-ShardName) · [English](EN-API-UO-ShardName) · [Deutsch](DE-API-UO-ShardName) · [Français](FR-API-UO-ShardName) · [Italiano](IT-API-UO-ShardName) · [Español](ES-API-UO-ShardName) · [繁體中文](ZH-TW-API-UO-ShardName) · [日本語](JA-API-UO-ShardName) · [한국어](KO-API-UO-ShardName)

# UO.ShardName

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.ShardName();
```

Lee el nombre del fragmento.

## Parámetros

No hay parámetros.

## Valor devuelto

string — texto del campo puente.ShardName; sin datos disponibles, es posible una cadena vacía. Este no es un signo de conexión y no es un ID numérico.

## Comportamiento

- ExecuteClientApiCompatibility devuelve el puente.ShardName sin cambiar el perfil o la selección del servidor.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee el nombre del fragmento.

```csharp
var value = UO.ShardName();
UO.Print(value);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteClientApiCompatibility devuelve el puente.ShardName sin cambiar el perfil o la selección del servidor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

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
        var before = UO.ShardName();
        UO.Wait(500);
        var after = UO.ShardName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

### `UO.ShardName()` — `UO.ShardName()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-20).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](ES-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeshardname): `bridge.ShardName`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
