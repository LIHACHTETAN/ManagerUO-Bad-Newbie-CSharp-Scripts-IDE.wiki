[Українська](API-UO-Notoriety) · [Русский](RU-API-UO-Notoriety) · [English](EN-API-UO-Notoriety) · [Deutsch](DE-API-UO-Notoriety) · [Français](FR-API-UO-Notoriety) · [Italiano](IT-API-UO-Notoriety) · [Español](ES-API-UO-Notoriety) · [繁體中文](ZH-TW-API-UO-Notoriety) · [日本語](JA-API-UO-Notoriety) · [한국어](KO-API-UO-Notoriety)

# UO.Notoriety

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Notoriety();
```

Lee la reputación del personaje desde el modelo del cliente.

## Parámetros

No hay parámetros.

## Valor devuelto

int — 0=desconocido, 1=inocente, 2=aliado, 3=gris, 4=criminal, 5=enemigo, 6=asesino, 7=invulnerable. Este es un código de estado, no hue, karma o fama. Desconocido mobile da 0.

## Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Muestra el valor actual de tu personaje - script directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos hace referencia a self. La reputación del personaje se almacena en valor.
- Convertir.ToString convierte el número que se generará y no cambia el significado del resultado.

```csharp
var value = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(value));
```

### 2. Usar valor en la validación de la aplicación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El valor se lee una vez sin ningún argumento. La reputación del personaje se utiliza en el cálculo o condición mostrada.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Notoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Mira el cambio en un segundo - clase de guión

**Parámetros y flujo de ejecución:**

- Ambas llamadas sin argumento leen su valor actual. UO.Wait(1000) da una pausa de milisegundos entre disparos.
- El cambio que se compara es la reputación del personaje. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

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
        var before = UO.Notoriety();
        await Delay(1000);
        var after = UO.Notoriety();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
