[Українська](API-UO-Dress) · [Русский](RU-API-UO-Dress) · [English](EN-API-UO-Dress) · [Deutsch](DE-API-UO-Dress) · [Français](FR-API-UO-Dress) · [Italiano](IT-API-UO-Dress) · [Español](ES-API-UO-Dress) · [繁體中文](ZH-TW-API-UO-Dress) · [日本語](JA-API-UO-Dress) · [한국어](KO-API-UO-Dress)

# UO.Dress

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Dress(object? arg0);
```

Restaura un conjunto de ropa con nombre previamente guardado.

## Parámetros

- `name`: nombre de cadena del conjunto, como "viaje" o "batalla". Los nombres no distinguen entre mayúsculas y minúsculas. Los conjuntos de ropa y armas se almacenan por separado: se permite el mismo nombre en ambos. Esto no es una cosa ID ni un nombre de archivo. Sólo SetDress permite la ausencia de un nombre: entonces se registra un conjunto separado para DressSavedSet/EquipDressSet.

## Valor devuelto

void - sin valor. Llame en una línea separada; no asigne el resultado ni lo compare con true. Guardar y eliminar cambia la entrada, no el equipo.

## Comportamiento

- Ropa: capas 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armas: 1 y 2 únicamente. Pelo, barba, mochila, animal y banco no están incluidos en estos sets.
- Los elementos específicos serial ya cargados se registran en sus propias capas. Guardar el mismo nombre nuevamente reemplaza la entrada. Las capas vacías también tienen sentido: cuando se restauren, la capa ocupada correspondiente se liberará en su propia mochila. Por lo tanto, un conjunto guardado completamente vacío elimina elementos de sus capas.
- El conjunto se almacena en el estado de tiempo de ejecución. La llamada en sí no crea un archivo y no garantiza que el conjunto se transfiera a otro perfil o a un nuevo tiempo de ejecución. Primero, guarde el conjunto deseado en su estado usado. Cargar/guardar el estado general del cliente es un mecanismo separado.
- Se omite una coincidencia exacta entre el ID actual y el guardado, sin volver a utilizarlo o generarlo. Un elemento faltante no se reemplaza por un type similar. El fracaso de una operación no anula las exitosas ni interfiere con los intentos de otras; No hay reversión automática. Necesita conexión y cosas cargadas. Cuando se retira, se utiliza una mochila real.
- UO.Set("equipfordress", 0) selecciona la solicitud para utilizar el elemento (modo inicial); valor distinto de cero - recogida/equipamiento. La capa portátil deseada se comprueba en ambos modos. Un artículo ya usado no se puede cambiar mediante un uso repetido. DressSpeed es válido después de la solicitud aceptada, el retiro respeta adicionalmente DropDelay.
- Dress y Arm devuelven void incluso en caso de falla. El mensaje de que las solicitudes han sido aceptadas no significa confirmación por parte del servidor. Para una continuación que depende de la colocación, verifique las capas reales con expectativas limitadas.
- [UO.SetDress](ES-API-UO-SetDress) · [UO.Dress](ES-API-UO-Dress) · [UO.DressSavedSet](ES-API-UO-DressSavedSet) · [UO.SetArm](ES-API-UO-SetArm) · [UO.Arm](ES-API-UO-Arm) · [UO.DressSpeed](ES-API-UO-DressSpeed)

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Uso directo - guión directo

**Parámetros y flujo de ejecución:**

- El conjunto requerido debe guardarse anteriormente en el mismo estado de ejecución. No llame a SetDress/SetArm justo antes de cada restauración: esto sobrescribirá el objetivo con los elementos actuales.

```csharp
UO.Dress("travel");
```

### 2. Nombres y modo de consulta: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Un equipo distinto de cero selecciona recoger/equipar; 350 — milisegundos DressSpeed. Estas configuraciones permanecen en tiempo de ejecución después del ejemplo. La retirada y colocación la decide el servidor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Dress("travel");
    return null;
}
```

### 3. Script auxiliar completo - Clase de script

**Parámetros y flujo de ejecución:**

- lasttarget: ID cosas que deberían incluirse en un conjunto previamente guardado. La capa de control 3 significa zapatos, 1 significa mano derecha. AwaitSlot compensa hasta 20 comprobaciones con una pausa de 100 ms y no repite el comando. Esto confirma sólo el elemento seleccionado, no todo el conjunto.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Dress("travel");
        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
