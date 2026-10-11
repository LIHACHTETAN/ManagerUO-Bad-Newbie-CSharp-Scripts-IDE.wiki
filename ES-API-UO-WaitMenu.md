[Українська](API-UO-WaitMenu) · [Русский](RU-API-UO-WaitMenu) · [English](EN-API-UO-WaitMenu) · [Deutsch](DE-API-UO-WaitMenu) · [Français](FR-API-UO-WaitMenu) · [Italiano](IT-API-UO-WaitMenu) · [Español](ES-API-UO-WaitMenu) · [繁體中文](ZH-TW-API-UO-WaitMenu) · [日本語](JA-API-UO-WaitMenu) · [한국어](KO-API-UO-WaitMenu)

# UO.WaitMenu

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.WaitMenu(object? arg0, object? arg1);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Registra hasta tres ganchos de menú de un solo uso.

## Parámetros

- `prompt`: cadena de plantilla de título del menú del servidor. Los pares se pasan en orden encabezado, elemento.
- `MenuCaption`: cadena de plantilla de título del menú del servidor. Los pares se pasan en orden encabezado, elemento.
- `prompt1`: cadena de plantilla de título del menú del servidor. Los pares se pasan en orden encabezado, elemento.
- `prompt2`: cadena de plantilla de título del menú del servidor. Los pares se pasan en orden encabezado, elemento.
- `prompt3`: cadena de plantilla de título del menú del servidor. Los pares se pasan en orden encabezado, elemento.
- `choice` — Línea para seleccionar un elemento para el encabezado correspondiente. No el botón de goma normal ID.
- `ElementCaption` — Línea para seleccionar un elemento para el encabezado correspondiente. No el botón de goma normal ID.
- `choice1` — Línea para seleccionar un elemento para el encabezado correspondiente. No el botón de goma normal ID.
- `choice2` — Línea para seleccionar un elemento para el encabezado correspondiente. No el botón de goma normal ID.
- `choice3` — Línea para seleccionar un elemento para el encabezado correspondiente. No el botón de goma normal ID.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Cada par se pasa a _manager.AddMenuHook(mensaje, elección, false). Los formularios registrados son argumentos 2/4/6. false indica gancho desechable; AutoMenu/dos argumentos VendorMenu usa un gancho constante.
- No bloquea el script hasta que aparece el menú. El gerente consume el gancho cuando el menú es adecuado; el resultado de la ejecución por parte del servidor no se devuelve. Para un menú use WaitingMenu, para ganchos - MenuHookPresent.
- Para formularios de menú/opción, el administrador selecciona el primer menú cuyo título contiene mensajes, sin distinguir entre mayúsculas y minúsculas; SessionMenu selecciona el primer elemento cuyo nombre contiene opciones, y tampoco distingue entre mayúsculas y minúsculas. El texto en blanco es adecuado para cualquier persona; El texto numérico es un fragmento del nombre, no un índice. Una selección exitosa envía una respuesta y cierra el menú local. Un enlace único se elimina sólo después de una selección exitosa; queda un gancho permanente.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Registra hasta tres ganchos de menú de un solo uso.

```csharp
UO.WaitMenu("Craft", "Tools");
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Cada par se pasa a _manager.AddMenuHook(mensaje, elección, false). Los formularios registrados son argumentos 2/4/6. false indica gancho desechable; AutoMenu/dos argumentos VendorMenu usa un gancho constante.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No bloquea el script hasta que aparece el menú. El gerente consume el gancho cuando el menú es adecuado; el resultado de la ejecución por parte del servidor no se devuelve. Para un menú use WaitingMenu, para ganchos - MenuHookPresent.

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```
