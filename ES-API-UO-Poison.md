[Українська](API-UO-Poison) · [Русский](RU-API-UO-Poison) · [English](EN-API-UO-Poison) · [Deutsch](DE-API-UO-Poison) · [Français](FR-API-UO-Poison) · [Italiano](IT-API-UO-Poison) · [Español](ES-API-UO-Poison) · [繁體中文](ZH-TW-API-UO-Poison) · [日本語](JA-API-UO-Poison) · [한국어](KO-API-UO-Poison)

# UO.Poison

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Poison();
void UO.Poison(object? arg0);
```

Utiliza la habilidad Envenenamiento, si es necesario, en un objetivo determinado.

## Parámetros

- `target` - Opcional serial/alias de destino. Sin argumentos, sólo UseSkill("Envenenamiento"). Con argumento - UseSkillAtTarget("Envenenamiento", objetivo).

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- El comando heredado registrado no capta la resistencia al veneno ni el estado del veneno. La rama invoca la habilidad y la descarta 1/0.
- En una forma con un objetivo, UseSkillAtTarget comprueba si hay un serial positivo, prepara el objetivo antes de solicitar la habilidad; si la habilidad no es aceptada, cancela el objetivo. No se garantiza el envenenamiento del objetivo por parte del servidor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Utiliza la habilidad Envenenamiento, si es necesario, en un objetivo determinado.

```csharp
UO.Poison();
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- El comando heredado registrado no capta la resistencia al veneno ni el estado del veneno. La rama invoca la habilidad y la descarta 1/0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- En una forma con un objetivo, UseSkillAtTarget comprueba si hay un serial positivo, prepara el objetivo antes de solicitar la habilidad; si la habilidad no es aceptada, cancela el objetivo. No se garantiza el envenenamiento del objetivo por parte del servidor.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Poison(id);
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
