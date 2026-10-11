[Українська](API-UO-GetSkillCurrentValue) · [Русский](RU-API-UO-GetSkillCurrentValue) · [English](EN-API-UO-GetSkillCurrentValue) · [Deutsch](DE-API-UO-GetSkillCurrentValue) · [Français](FR-API-UO-GetSkillCurrentValue) · [Italiano](IT-API-UO-GetSkillCurrentValue) · [Español](ES-API-UO-GetSkillCurrentValue) · [繁體中文](ZH-TW-API-UO-GetSkillCurrentValue) · [日本語](JA-API-UO-GetSkillCurrentValue) · [한국어](KO-API-UO-GetSkillCurrentValue)

# UO.GetSkillCurrentValue

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
double UO.GetSkillCurrentValue(object? arg0);
```

Lee el valor efectivo de la habilidad con modificadores.

## Parámetros

- `SkillName` - Habilidad requerida: un nombre de los datos del cliente, como "Minería" o "Conocimiento de animales", o un índice decimal de 0 a Skills.Length−1, número o cadena. El caso del nombre no es importante, los espacios finales se eliminan y _ se reemplaza por un espacio. El índice no es el ID de la materia ni el índice de 1. Una cadena numérica siempre significa un índice.

## Valor devuelto

double (Double): puntos de habilidad en incrementos de 0,1, por ejemplo 95,1, no 951. El campo ValueFixed se divide por 10 directamente en Double. 0 significa cero habilidad o ningún personaje/habilidad. El resultado no es bool. Legacy SkillVal/BaseVal tiene una escala diferente; no mezcle estas familias.

## Comportamiento

- La lectura se realiza mediante Invoke en el hilo del juego en función de los datos ya recibidos; Los paquetes de red no se envían. La habilidad no se utiliza ni se entrena. Dos solicitudes, dos instantáneas separadas.
- Habilidad requerida: un nombre de los datos del cliente, como "Minería" o "Conocimiento de animales", o un índice decimal de 0 a Skills.Length−1, número o cadena. El caso del nombre no es importante, los espacios finales se eliminan y _ se reemplaza por un espacio. El índice no es el ID del sujeto ni el índice de 1. Una cadena numérica siempre significa un índice.
- ExecuteClientApiCompatibility selecciona la rama de comando. El texto lee el selector de habilidades, Arg lee los números y modos numéricos. Un argumento no convertible puede fallar en la llamada con un error de conversión.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Lectura y salida: guión directo

**Parámetros y flujo de ejecución:**

- En el ejemplo, el selector y, al grabar, el modo se especifican explícitamente. La primera línea selecciona una habilidad por nombre o una característica por número. Print solo muestra el resultado.

```csharp
var selector = "Mining";
var value = UO.GetSkillCurrentValue(selector);
UO.Print(Convert.ToString(value));
```

### 2. Aplicar en condición o comparación - función de script

**Parámetros y flujo de ejecución:**

- El umbral 95.1 y los modos 0/1/2 se dan como ejemplo. −1 se marca antes de cambiar de modo. Después de escribir, sólo se lee la copia local; no está esperando que el servidor responda.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCurrentValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Todo el código de ayuda se proporciona debajo de Principal. El selector selecciona una habilidad/característica, el modo establece el modo de grabación. ReadValue/ReadMode devuelve el número original; ApplyMode verifica los argumentos, realiza la acción y no devuelve ningún valor. UO.Wait(1000) en el ejemplo de lectura separa dos imágenes.

## Habilidades

[Habilidades](ES-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCurrentValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
