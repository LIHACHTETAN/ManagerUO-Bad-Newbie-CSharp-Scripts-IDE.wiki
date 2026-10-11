[Українська](API-UO-SkillVal) · [Русский](RU-API-UO-SkillVal) · [English](EN-API-UO-SkillVal) · [Deutsch](DE-API-UO-SkillVal) · [Français](FR-API-UO-SkillVal) · [Italiano](IT-API-UO-SkillVal) · [Español](ES-API-UO-SkillVal) · [繁體中文](ZH-TW-API-UO-SkillVal) · [日本語](JA-API-UO-SkillVal) · [한국어](KO-API-UO-SkillVal)

# UO.SkillVal

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.SkillVal(object? arg0);
int UO.SkillVal(object? arg0, object? arg1);
```

Lee el valor heredado de una habilidad o su modo/crecimiento.

## Parámetros

- `variant` - Opcional int: 0 - valor efectivo (predeterminado), 1 - valor base, 2 - aumento en el valor base desde la primera lectura de esta habilidad en tiempo de ejecución, 3 - modo de bloqueo.
- `skillName`: nombre del diccionario de tiempo de ejecución skillNameToSkillId, por ejemplo, "Minería". Las mayúsculas y minúsculas no son importantes, pero los espacios no se recortan y _ no se reemplaza. El texto numérico de esta función heredada no es un índice; El nombre desconocido muestra un mensaje y da 0.
- `skill`: nombre del diccionario de tiempo de ejecución skillNameToSkillId, por ejemplo, "Minería". Las mayúsculas y minúsculas no son importantes, pero los espacios no se recortan y _ no se reemplaza. El texto numérico de esta función heredada no es un índice; El nombre desconocido muestra un mensaje y da 0.

## Valor devuelto

int: opciones 0/1/2 - décimas de puntos de habilidad (951 = 95.1); opción 3 - modo 0/1/2 o -1 si no hay ningún jugador/habilidad. El nombre/variante desconocido da 0. La opción 2 puede ser negativa si la base es menor que el tiempo de ejecución de referencia guardado, incluso en ausencia de Player y base=0. Este no es bool.

## Comportamiento

- Antes de elegir la variante, se toma SkillBaseVal y, si la habilidad se lee por primera vez, se guarda la línea base. Por lo tanto, incluso leer variante=0/1/3 establece el punto de partida para el crecimiento futuro variante=2.
- Una variante incorrecta muestra un mensaje y muestra 0, pero es posible que la línea base ya se haya creado. Los valores GetSkillValue/GetSkillCurrentValue se miden con gafas double y tienen una escala diferente.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee el valor heredado de una habilidad o su modo/crecimiento.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Antes de elegir la variante, se toma SkillBaseVal y, si la habilidad se lee por primera vez, se guarda la línea base. Por lo tanto, incluso leer variante=0/1/3 establece el punto de partida para el crecimiento futuro variante=2.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Una variante incorrecta muestra un mensaje y muestra 0, pero es posible que la línea base ya se haya creado. Los valores GetSkillValue/GetSkillCurrentValue se miden con gafas double y tienen una escala diferente.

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
