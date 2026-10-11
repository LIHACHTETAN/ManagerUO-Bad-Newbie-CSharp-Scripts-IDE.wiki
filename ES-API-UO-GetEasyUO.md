[Українська](API-UO-GetEasyUO) · [Русский](RU-API-UO-GetEasyUO) · [English](EN-API-UO-GetEasyUO) · [Deutsch](DE-API-UO-GetEasyUO) · [Français](FR-API-UO-GetEasyUO) · [Italiano](IT-API-UO-GetEasyUO) · [Español](ES-API-UO-GetEasyUO) · [繁體中文](ZH-TW-API-UO-GetEasyUO) · [日本語](JA-API-UO-GetEasyUO) · [한국어](KO-API-UO-GetEasyUO)

# UO.GetEasyUO

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GetEasyUO(object? arg0);
```

Lee una cadena del registro de Windows del usuario EasyUO.

## Parámetros

- `number` es el int/valor que será convertido por NumberConversions.ToInt. Forma el valor del registro de nombres decimales.

## Valor devuelto

string — valor HKCU\Software\EasyUO\<número>; si no está presente, se marca el nombre *<número>. Si falta la clave/valor o está fuera de Windows, se devuelve una cadena vacía.

## Comportamiento

- La lectura no crea una clave ni accede al mundo del juego. La interfaz de registro heredada es diferente de GetGlobal. El error de acceso al registro del sistema puede extenderse; no hay cierre separado en el puente.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer entrada 1 - guión directo

**Parámetros y flujo de ejecución:**

- El nombre se lee primero 1, luego *1.

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

### 2. Comprobar si hay resultados vacíos: función de script

**Parámetros y flujo de ejecución:**

- Una cadena vacía puede no tener valor o contener texto vacío almacenado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Número guardado - clase de script

**Parámetros y flujo de ejecución:**

- El número define el valor del registro, no el serial del objeto.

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```
