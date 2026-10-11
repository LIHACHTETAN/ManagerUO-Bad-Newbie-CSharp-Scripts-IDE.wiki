[Українська](API-UO-MFGI) · [Русский](RU-API-UO-MFGI) · [English](EN-API-UO-MFGI) · [Deutsch](DE-API-UO-MFGI) · [Français](FR-API-UO-MFGI) · [Italiano](IT-API-UO-MFGI) · [Español](ES-API-UO-MFGI) · [繁體中文](ZH-TW-API-UO-MFGI) · [日本語](JA-API-UO-MFGI) · [한국어](KO-API-UO-MFGI)

# UO.MFGI

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.MFGI();
```

Imprime la lista actual de resultados de búsqueda.

## Parámetros

No hay parámetros.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias lee GetFoundItems, formatea cada serial como 0xXXXXXXXX y concatena las líneas con un "|" delimitador. No se realiza ninguna nueva búsqueda; una lista vacía da una cadena vacía.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Imprime la lista actual de resultados de búsqueda.

```csharp
UO.MFGI();
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias lee GetFoundItems, formatea cada serial como 0xXXXXXXXX y concatena las líneas con un "|" delimitador. No se realiza ninguna nueva búsqueda; una lista vacía da una cadena vacía.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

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
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```
