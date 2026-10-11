[Українська](API-UO-GetSerial) · [Русский](RU-API-UO-GetSerial) · [English](EN-API-UO-GetSerial) · [Deutsch](DE-API-UO-GetSerial) · [Français](FR-API-UO-GetSerial) · [Italiano](IT-API-UO-GetSerial) · [Español](ES-API-UO-GetSerial) · [繁體中文](ZH-TW-API-UO-GetSerial) · [日本語](JA-API-UO-GetSerial) · [한국어](KO-API-UO-GetSerial)

# UO.GetSerial

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GetSerial();
string UO.GetSerial(object? arg0);
```

Resuelve el nombre del objeto en su serial y formatea serial como una cadena hexadecimal.

## Parámetros

- `id` - Cadena opcional: alias estándar, nombre AddObject o texto numérico (decimal/hexadecimal). Sin argumento, se utiliza el serial del personaje actual.

## Valor devuelto

string de la forma "0x40001234" es un objeto serial/ID único, ocho dígitos hexadecimales después de 0x. El nombre no resuelto es "0x00000000". Esto no es type. El texto numérico se formatea incluso si no se carga dicho objeto; GetSerial no comprueba por sí mismo Exists.

## Comportamiento

- Los nombres de alias se leen desde el estado actual del script/cliente. La cadena serial almacenada no cambia automáticamente si el alias posteriormente apunta a otro objeto.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Obtén ID de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- No hay parámetros, se selecciona self.
- serial — cadena hexadecimal. El valor 0x00000000 significa que no hay carácter serial.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

### 2. Utilice de forma segura el apellido seleccionado: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- id="lasttarget" se resuelve en serial último objetivo.
- Exists verifica la presencia del objeto, GetName lee su nombre conocido por el cliente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Comparar representaciones numéricas: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- id es una cadena con serial decimal 1073746484.
- El resultado 0x40001234 muestra el formato. Este es un ejemplo de número, no crea un objeto y no garantiza su existencia.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```
