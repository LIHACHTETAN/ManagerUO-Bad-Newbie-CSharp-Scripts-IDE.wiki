[Українська](API-UO-UOSayColor) · [Русский](RU-API-UO-UOSayColor) · [English](EN-API-UO-UOSayColor) · [Deutsch](DE-API-UO-UOSayColor) · [Français](FR-API-UO-UOSayColor) · [Italiano](IT-API-UO-UOSayColor) · [Español](ES-API-UO-UOSayColor) · [繁體中文](ZH-TW-API-UO-UOSayColor) · [日本語](JA-API-UO-UOSayColor) · [한국어](KO-API-UO-UOSayColor)

# UO.UOSayColor

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.UOSayColor(object? arg0, object? arg1);
```

Envía el discurso normal del personaje al servidor: por ejemplo, una dirección a un banquero o una orden a una mascota.

## Parámetros

- `Color` - UO hue, no RGB. Número o cadena hexadecimal; el puente utiliza los bits 16 bajos. No confundir con graphic/type. 0x0044 en el ejemplo es el hue seleccionado. Para la versión del protocolo 2.0.0 y posteriores, el cliente envía voz Unicode; para el mayor - ASCII discurso. El nombre SayU no fuerza el protocolo antiguo a Unicode. Sin un color evidente, se toma SpeechHue del perfil; 0xFFFF en UO.UOSayColor también selecciona este color. El texto se envía al servidor, pero el script no lo ejecuta como código.

## Valor devuelto

Una llamada a un método con un tipo de retorno `void` se escribe como una declaración independiente C#; el resultado no se puede asignar ni comprobar. Completar la declaración no constituye una confirmación por parte del servidor del juego.

## Comportamiento

- Para la versión del protocolo 2.0.0 y posteriores, el cliente envía voz Unicode; para el mayor - ASCII discurso. El nombre SayU no obliga al antiguo protocolo a Unicode. Sin un color explícito, se toma SpeechHue del perfil; 0xFFFF en UO.UOSayColor también selecciona este color. El texto se envía al servidor, pero el script no lo ejecuta como código.
- [UO.Print](ES-API-UO-Print) · [UO.CharPrint](ES-API-UO-CharPrint) · [UO.Say](ES-API-UO-Say) · [UO.ConColor](ES-API-UO-ConColor)

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Póngase en contacto con un banquero - guión directo

**Parámetros y flujo de ejecución:**

- Connected se comprueba antes del envío. banco es una línea de expresión, no el nombre API. Para abrir un banco normalmente se necesita un NPC adecuado cerca; si el servidor usa una frase diferente, reemplácela.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Comando a una mascota seleccionada por nombre - función de script

**Parámetros y flujo de ejecución:**

- petName es el nombre de tu mascota, aquí Sombra. Constituye una línea. Sombra, sígueme. Esta es una orden para que tu mascota te siga, en lugar de UO.Follow, que mueve a tu personaje.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Preguntar al banco sólo cuando esté sobrecargado - clase de script

**Parámetros y flujo de ejecución:**

- RequestBankIfHeavy comprueba la conexión y el peso máximo positivo fiable. Solo cuando está sobrecargado envía banco y devuelve 1 como señal de solicitud enviada. 0: solicitud no enviada. Este resultado pertenece al asistente, no al comando de voz.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
