[Українська](API-UO-SetARExtParams) · [Русский](RU-API-UO-SetARExtParams) · [English](EN-API-UO-SetARExtParams) · [Deutsch](DE-API-UO-SetARExtParams) · [Français](FR-API-UO-SetARExtParams) · [Italiano](IT-API-UO-SetARExtParams) · [Español](ES-API-UO-SetARExtParams) · [繁體中文](ZH-TW-API-UO-SetARExtParams) · [日本語](JA-API-UO-SetARExtParams) · [한국어](KO-API-UO-SetARExtParams)

# UO.SetARExtParams

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? arg0);
void UO.SetARExtParams(object? arg0, object? arg1);
void UO.SetARExtParams(object? arg0, object? arg1, object? arg2);
```

Especifica un servidor de la lista de fragmentos y un carácter para el inicio de sesión posterior. Útil cuando un determinado personaje de la misma cuenta necesita volver a conectar el script.

## Parámetros

- `ShardName`: nombre para mostrar opcional del servidor de la lista de inicio de sesión, no IP ni puerto. El ShardName actual toma un valor vacío o faltante. Se eliminan los espacios en blanco alrededor de los bordes.
- `CharName`: nombre opcional de un personaje de cuenta existente. Un valor vacío o faltante toma el nombre self si se conoce. Este es el nombre, no el número de ranura o serial; un nombre que no esté vacío tiene prioridad sobre un espacio de perfil.
- `UseAtEveryConnect` - Bandera opcional: false/0 por defecto - selección única; true/1 u otro número entero distinto de cero: guarde la selección para futuros inicios de sesión en esta sesión.

## Valor devuelto

void - sin valor. Esto configura la siguiente entrada, no confirma la conexión o existencia del personaje.

## Comportamiento

- En el administrador, los nonces se guardan en intentos fallidos de red y solo se consumen después de ingresar al mundo. La siguiente conexión vuelve a la configuración del perfil. Una elección persistente dura hasta que finaliza una nueva configuración o el propietario de la sesión; El archivo de perfil del administrador no se sobrescribe. La nueva configuración durante el inicio de sesión se aplica al siguiente inicio de sesión y no se pierde cuando se completa el actual.
- En un cliente gráfico independiente, el servidor se guarda como LastServerName, el carácter se guarda como LastCharacterManager. Después de un inicio de sesión exitoso, el personaje también se convierte en el último utilizado: la desechabilidad no significa un retorno automático al personaje anterior. La anulación permanente vive en el proceso actual.
- El comando en sí no habilita la reconexión automática y no interrumpe la conexión. Para hacer esto, use SetARStatus, Connect y Disconnect por separado. Los nombres deben estar presentes en las listas de servidores; la comparación no distingue entre mayúsculas y minúsculas. Si la entrada automática de caracteres está desactivada en el administrador, la selección manual permanece. Es posible que no se conozca el nombre sin conexión self: especifique los nombres explícitamente. El comando no cambia la cuenta, contraseña, IP, puerto y cifrado; Los valores vacíos sin un nombre actual disponible no borran la selección establecida previamente.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. SetARExtParams - 1 - guión directo

**Parámetros y flujo de ejecución:**

- El primer ejemplo sólo funciona en línea. Las dos líneas vacías toman los nombres actuales; true los guarda para inicios de sesión repetidos, SetARStatus(true) habilita la política de reconexión automática. No hay reconexión inmediata.

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. SetARExtParams — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El segundo ejemplo selecciona Carácter de ejemplo solo si este nombre está en el GetCharsListForShard real. La matriz está indexada con 0; ToLowerInvariant compara nombres sin distinguir entre mayúsculas y minúsculas. false significa una entrada exitosa; después de la configuración, se habilita la reconexión automática y se llama a Disconnect. Reemplaza el nombre por el tuyo. Si no hay ningún nombre, la conexión se conserva. La pausa automática puede retrasar el regreso hasta que se restablezca la conexión.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. SetARExtParams - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- El tercer ejemplo se inicia desde un script en ejecución sin conexión. El fragmento de ejemplo y el carácter de ejemplo se especifican explícitamente; reemplácelos con nombres reales. true guarda la selección, false en SetARStatus desactiva las repeticiones automáticas, Connect solicita una entrada. Necesita los detalles de su cuenta guardada. Connect no espera a que el mundo esté preparado; Un script pausado automáticamente no llegará a estas líneas sin continuar.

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
