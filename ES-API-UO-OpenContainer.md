[Українська](API-UO-OpenContainer) · [Русский](RU-API-UO-OpenContainer) · [English](EN-API-UO-OpenContainer) · [Deutsch](DE-API-UO-OpenContainer) · [Français](FR-API-UO-OpenContainer) · [Italiano](IT-API-UO-OpenContainer) · [Español](ES-API-UO-OpenContainer) · [繁體中文](ZH-TW-API-UO-OpenContainer) · [日本語](JA-API-UO-OpenContainer) · [한국어](KO-API-UO-OpenContainer)

# UO.OpenContainer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.OpenContainer(object? id);
void UO.OpenContainer(object? id, object? timeout);
```

Solicitudes para abrir un contenedor.

## Parámetros

- `id` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `timeout` — Opcional int, milisegundos; el valor predeterminado es 0. Un valor negativo no añade anticipación.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge.OpenContainer llama a UseObject(id), luego UO.Wait(timeout) solo si se agota el tiempo de espera>0. La pausa es fija; no se comprueba la presencia/contenido del contenedor.
- Sin tiempo de espera no hay pausa. El final de la pausa no debe tomarse como evidencia de que el contenido se ha abierto o cargado por completo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.OpenContainer");
UO.OpenContainer("lasttarget");
```

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicitudes para abrir un contenedor.

```csharp
UO.OpenContainer("lasttarget");
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge.OpenContainer llama a UseObject(id), luego UO.Wait(timeout) solo si se agota el tiempo de espera>0. La pausa es fija; no se comprueba la presencia/contenido del contenedor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.OpenContainer("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Sin tiempo de espera no hay pausa. El final de la pausa no debe tomarse como evidencia de que el contenido se ha abierto o cargado por completo.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.OpenContainer(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

### `UO.OpenContainer(id)` — `UO.OpenContainer(Any)`

**Parámetros:** `id` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenContainer`](ES-Runtime-Helpers-1#helper-16d312481b015d81).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](ES-Runtime-Helpers-8#helper-84a5017954c13902): `bridge.OpenContainer(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id) => bridge.OpenContainer(GetObject(id), 0);
```

### `UO.OpenContainer(id, timeout)` — `UO.OpenContainer(Any,Any)`

**Parámetros:** `id` (Any), `timeout` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenContainer`](ES-Runtime-Helpers-4#helper-420f7647ab5de84e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](ES-Runtime-Helpers-8#helper-84a5017954c13902): `bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id, InjectionValue timeout) => bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
