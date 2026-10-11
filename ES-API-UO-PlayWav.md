[Українська](API-UO-PlayWav) · [Русский](RU-API-UO-PlayWav) · [English](EN-API-UO-PlayWav) · [Deutsch](DE-API-UO-PlayWav) · [Français](FR-API-UO-PlayWav) · [Italiano](IT-API-UO-PlayWav) · [Español](ES-API-UO-PlayWav) · [繁體中文](ZH-TW-API-UO-PlayWav) · [日本語](JA-API-UO-PlayWav) · [한국어](KO-API-UO-PlayWav)

# UO.PlayWav

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.PlayWav(object? arg0);
```

Reproduce un archivo de audio local.

## Parámetros

- `file`: ruta al archivo de audio. La ruta absoluta se conserva, la ruta relativa se resuelve desde CUOEnviroment.ExecutablePath. La extensión en sí no está marcada: el archivo dice SoundEffect.FromStream.
- `FileName`: ruta al archivo de audio. La ruta absoluta se conserva, la ruta relativa se resuelve desde CUOEnviroment.ExecutablePath. La extensión en sí no está marcada: el archivo dice SoundEffect.FromStream.

## Valor devuelto

Indicador numérico int: 1 - sonido.Play() aceptado, 0 - no hay archivo, la reproducción falló o se detectó un error. Este no es el final de la reproducción.

## Comportamiento

- Bridge abre el archivo para leerlo, decodifica SoundEffect.FromStream, almacena los sonidos recibidos en una lista limitada de _sonidos y elimina/elimina los antiguos cuando se alcanza el límite.
- Si un archivo/error no existe, se muestra un mensaje y el resultado es 0. El comando no espera a que finalice el sonido y no transfiere el archivo al servidor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Reproduce un archivo de audio local.

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge abre el archivo para leerlo, decodifica SoundEffect.FromStream, almacena los sonidos recibidos en una lista limitada de _sonidos y elimina/elimina los antiguos cuando se alcanza el límite.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Si un archivo/error no existe, se muestra un mensaje y el resultado es 0. El comando no espera a que finalice el sonido y no transfiere el archivo al servidor.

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
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
