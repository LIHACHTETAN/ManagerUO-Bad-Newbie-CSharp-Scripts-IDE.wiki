[Українська](API-UO-SetEasyUO) · [Русский](RU-API-UO-SetEasyUO) · [English](EN-API-UO-SetEasyUO) · [Deutsch](DE-API-UO-SetEasyUO) · [Français](FR-API-UO-SetEasyUO) · [Italiano](IT-API-UO-SetEasyUO) · [Español](ES-API-UO-SetEasyUO) · [繁體中文](ZH-TW-API-UO-SetEasyUO) · [日本語](JA-API-UO-SetEasyUO) · [한국어](KO-API-UO-SetEasyUO)

# UO.SetEasyUO

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetEasyUO(object? arg0, object? arg1);
```

Escribe un valor de cadena en el registro de Windows EasyUO.

## Parámetros

- `number`: número de valor int, formato double sin prefijo *.
- `value` — Texto a través de ToString; guardado como transmitido.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- En Windows, abre/crea HKCU\Software\EasyUO con permiso de escritura, SetValue(decimalNumber,valor,RegistryValueKind.string). En otros sistemas operativos muestra un mensaje y no lo graba.
- Esta es una entrada externa permanente en el registro del usuario actual, sin alcance del tiempo de ejecución global ni del serial del juego. Esta función no oculta los errores de acceso al registro.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Escribe un valor de cadena en el registro de Windows EasyUO.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- En Windows, abre/crea HKCU\Software\EasyUO con permiso de escritura, SetValue(decimalNumber,valor,RegistryValueKind.String). En otros sistemas operativos muestra un mensaje y no lo graba.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Esta es una entrada externa permanente en el registro del usuario actual, sin alcance del tiempo de ejecución global ni del serial del juego. Esta función no oculta los errores de acceso al registro.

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```
