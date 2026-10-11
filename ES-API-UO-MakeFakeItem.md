[Українська](API-UO-MakeFakeItem) · [Русский](RU-API-UO-MakeFakeItem) · [English](EN-API-UO-MakeFakeItem) · [Deutsch](DE-API-UO-MakeFakeItem) · [Français](FR-API-UO-MakeFakeItem) · [Italiano](IT-API-UO-MakeFakeItem) · [Español](ES-API-UO-MakeFakeItem) · [繁體中文](ZH-TW-API-UO-MakeFakeItem) · [日本語](JA-API-UO-MakeFakeItem) · [한국어](KO-API-UO-MakeFakeItem)

# UO.MakeFakeItem

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.MakeFakeItem(object? arg0);
void UO.MakeFakeItem(object? arg0, object? arg1);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Crea o modifica solo un elemento de cliente local.

## Parámetros

- `type` - Obligatorio graphic 1..65535; sin nombre type a ResolveType: esta rama heredada usa Arg/int.
- `serial` - Elemento serial opcional. 0 (predeterminado) asigna un ID libre del rango local alrededor de 0x7FFEFFFF; un elemento explícito serial puede coincidir con un elemento ya cargado y cambiar su modelo local.
- `count` - Cantidad opcional, predeterminada 1. Lo no positivo se convierte en 1; máximo 65535.
- `color` - Opcional hue, predeterminado 0; limitado a 0..65535.
- `x` — Coordenadas mundiales opcionales, predeterminadas self; los negativos usan self, luego se limitan a 0...65535. Z es siempre el jugador actual.Z.
- `y` — Coordenadas mundiales opcionales, predeterminadas self; los negativos usan self, luego se limitan a 0...65535. Z es siempre el jugador actual.Z.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- CreateFakeItem requiere jugador y graphic/artículo serial válido. GetOrCreateItem devuelve el modelo local; si está en un contenedor, elimina la conexión. Asigna ground contenedor 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false y IsMulti=false.
- El comando Legacy descarta el serial devuelto. Cuando 0 muestra un mensaje de error. El servidor no crea el artículo: la acción no proporciona un artículo real, botín ni derechos de transferencia. Por ejemplo, deje serial=0.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Crea o modifica solo un elemento de cliente local.

```csharp
UO.MakeFakeItem(0x0E21);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- CreateFakeItem requiere jugador y graphic/artículo serial válido. GetOrCreateItem devuelve el modelo local; si está en un contenedor, elimina la conexión. Asigna ground contenedor 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false y IsMulti=false.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El comando Legacy descarta el serial devuelto. Cuando 0 muestra un mensaje de error. El servidor no crea el artículo: la acción no proporciona un artículo real, botín ni derechos de transferencia. Por ejemplo, deje serial=0.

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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```
