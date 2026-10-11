[Українська](API-UO-WaitingForMenu) · [Русский](RU-API-UO-WaitingForMenu) · [English](EN-API-UO-WaitingForMenu) · [Deutsch](DE-API-UO-WaitingForMenu) · [Français](FR-API-UO-WaitingForMenu) · [Italiano](IT-API-UO-WaitingForMenu) · [Español](ES-API-UO-WaitingForMenu) · [繁體中文](ZH-TW-API-UO-WaitingForMenu) · [日本語](JA-API-UO-WaitingForMenu) · [한국어](KO-API-UO-WaitingForMenu)

# UO.WaitingForMenu

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.WaitingForMenu(object? arg0);
int UO.WaitingForMenu(object? arg0, object? arg1);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

El número requerido de apariciones del menú del servidor es limitado.

## Parámetros

- `delay`: tiempo de espera int en milisegundos, negativo se convierte en 0. Incluso con 0 se realiza una verificación.
- `delayValue`: tiempo de espera int en milisegundos, negativo se convierte en 0. Incluso con 0 se realiza una verificación.
- `menuCount` — Número opcional de apariciones, mínimo 1; el valor predeterminado es 1. Este no es el número de elementos del menú.
- `menuCountValue` — Número opcional de apariciones, mínimo 1; el valor predeterminado es 1. Este no es el número de elementos del menú.
- `blockMenu`: un número opcional distinto de cero cierra el menú cuando se cumple la condición; 0 lo deja.
- `blockMenuValue`: un número opcional distinto de cero cierra el menú cuando se cumple la condición; 0 lo deja.
- `menuName` - Título exacto opcional, distingue entre mayúsculas y minúsculas; vacío lo permite cualquiera.
- `menuNameValue` - Título exacto opcional, distingue entre mayúsculas y minúsculas; vacío lo permite cualquiera.
- `skillOrSerial` - Último argumento opcional: TriggerWaitAction puede usar la habilidad nombrada o el objeto llamado serial primero. De forma predeterminada, 0 no es ninguna acción.

## Valor devuelto

Bandera numérica int: 1 - se notan al menos menuCount apariciones diferentes y la última tiene el título deseado; 0 - tiempo de espera. El menú existente se puede contar inmediatamente.

## Comportamiento

- Después de TriggerWaitAction se lee GetLastMenuIdentity; la nueva identidad aumenta el contador. Una identidad vacía restablece la memoria de la anterior, por lo que el mismo menú se puede volver a contar después de cerrar/reabrir.
- El límite de conteo se verifica solo con una nueva identidad. Si y coincide, blockMenu cierra el menú. Entre controles UO.Wait a 25 ms; el encabezado lo verifica el ordinal, no la subcadena.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- El número requerido de apariciones del menú del servidor es limitado.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Después de TriggerWaitAction se lee GetLastMenuIdentity; la nueva identidad aumenta el contador. Una identidad vacía restablece la memoria de la anterior, por lo que el mismo menú se puede volver a contar después de cerrar/reabrir.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El límite de conteo se verifica solo con una nueva identidad. Si y coincide, blockMenu cierra el menú. Entre controles UO.Wait a 25 ms; el encabezado lo verifica el ordinal, no la subcadena.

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
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
