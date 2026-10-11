[Українська](API-UO-Target) · [Русский](RU-API-UO-Target) · [English](EN-API-UO-Target) · [Deutsch](DE-API-UO-Target) · [Français](FR-API-UO-Target) · [Italiano](IT-API-UO-Target) · [Español](ES-API-UO-Target) · [繁體中文](ZH-TW-API-UO-Target) · [日本語](JA-API-UO-Target) · [한국어](KO-API-UO-Target)

# UO.Target

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Target();
void UO.Target(object? arg0);
void UO.Target(object? arg0, object? arg1);
void UO.Target(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Cancela/establece el objetivo esperado o envía un paquete de destino explícito.

## Parámetros

- `object`: un argumento: serial/alias se coloca a través de WaitTargetObject. Sin argumentos - CancelTarget.
- `targetKey`: en las formas 2/7 de los argumentos int de la consulta de destino ID, generalmente UO.TargetID(). Se pasa directamente al paquete y no es una pulsación de tecla.
- `target` — Formulario 2: serial/alias o "lasttile". Forma 7: objeto serial; "ground" deja serial=0.
- `targetType` - 7 solo formulario: destino de tipo de protocolo, generalmente objeto 0, mosaico 1. Reducible a byte.
- `type` - 7 solo forma: graphic y coordenadas mundiales para mosaico/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para un puente de entidad conocido, reemplácelos con los campos de entidad reales.
- `x` - 7 solo forma: graphic y coordenadas mundiales para mosaico/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para un puente de entidad conocido, reemplácelos con los campos de entidad reales.
- `y` - 7 solo forma: graphic y coordenadas mundiales para mosaico/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para un puente de entidad conocido, reemplácelos con los campos de entidad reales.
- `z` - 7 solo forma: graphic y coordenadas mundiales para mosaico/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para un puente de entidad conocido, reemplácelos con los campos de entidad reales.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Los formularios sin ningún argumento van junto con ExecuteLegacyManualAlias y controlan la cola. Los formularios 2/7 llaman a Target directamente y envían Send_TargetObject, no la cola del siguiente objetivo.
- En la forma 2, "lasttile" toma el graphic/X/Y/Z del mosaico de destino almacenado; su ausencia muestra un mensaje. Un alias de objeto desconocido también muestra un mensaje. El formulario 7 con targetType=0 intenta resolver serial; otros tipos dejan serial=0.
- Bridge.Target no comprueba el cursor activo/coincidencia targetKey; pase el ID actual. No utilice la llave antigua de la solicitud anterior. La llamada no espera a ser aceptada por el servidor.
- Las formas explícitas de los argumentos 2/7 envían el paquete directamente: el serial negativo se convierte en 0, targetKey se convierte en uint; esta rama no borra el cursor/cola local ni actualiza TicksTarget. TargetToObject/TargetToTile utilizan una ruta diferente para la vista activa del cliente.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cancela/establece el objetivo esperado o envía un paquete de destino explícito.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Los formularios sin ningún argumento van junto con ExecuteLegacyManualAlias y controlan la cola. Los formularios 2/7 llaman a Target directamente y envían Send_TargetObject, no la cola del siguiente objetivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Bridge.Target no comprueba el cursor activo/coincidencia targetKey; pase el ID actual. No utilice la llave antigua de la solicitud anterior. La llamada no espera a ser aceptada por el servidor.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
