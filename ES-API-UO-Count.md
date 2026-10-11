[Українська](API-UO-Count) · [Русский](RU-API-UO-Count) · [English](EN-API-UO-Count) · [Deutsch](DE-API-UO-Count) · [Français](FR-API-UO-Count) · [Italiano](IT-API-UO-Count) · [Español](ES-API-UO-Count) · [繁體中文](ZH-TW-API-UO-Count) · [日本語](JA-API-UO-Count) · [한국어](KO-API-UO-Count)

# UO.Count

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

Realiza una búsqueda y resume las unidades de los elementos encontrados.

## Parámetros

- `type`: Gráfico/type de un elemento (por ejemplo, 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `ObjType`: Gráfico/type de un elemento (por ejemplo, 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `color` — Tono del artículo; -1 o 0xFFFF - cualquier color. En Count(type) y CountGround(type), el valor predeterminado es 1.
- `Color` — Tono del artículo; -1 o 0xFFFF - cualquier color. En Count(type) y CountGround(type), el valor predeterminado es 1.
- `container` - En Count(type,color,contenedor): my o numérico -1 - todos los elementos cuyo propietario raíz es self (incluidos equipos y bolsas anidadas); backpack/serial — el contenido del contenedor especificado es recursivo; UO.Ground(), explícito 0/"0", ground o 1 - elementos y móviles en tierra. En CountEx los numéricos -1 y 0xFFFFFFFF también significan terreno, pero el serial concreto solo significa contenido directo. CountEx toma backpack y nombra AddObject; El nombre desconocido provoca un error en el script. Verifique el serial resultante antes de llamar: un nulo explícito selecciona el terreno en lugar del contenedor que falta.
- `Container` - En Count(type,color,contenedor): my o numérico -1 - todos los elementos cuyo propietario raíz es self (incluidos equipos y bolsas anidadas); backpack/serial — el contenido del contenedor especificado es recursivo; UO.Ground(), explícito 0/"0", ground o 1 - elementos y móviles en tierra. En CountEx los numéricos -1 y 0xFFFFFFFF también significan terreno, pero el serial concreto solo significa contenido directo. CountEx toma backpack y nombra AddObject; El nombre desconocido provoca un error en el script. Verifique el serial resultante antes de llamar: un nulo explícito selecciona el terreno en lugar del contenedor que falta.

## Valor devuelto

int — suma máxima(1, Cantidad) de elementos encontrados; Cada móvil agrega 1. 0 no hay coincidencias. Este es el número de unidades, no el número de pilas. FindItem, FindCount, FindFullQuantity y GetFoundItems se actualizan al mismo tiempo.

## Comportamiento

- Count, con uno o dos argumentos, busca artículos propiedad de self, incluidos equipos y bolsas anidadas. CountGround siempre busca terrenos, incluidos los móviles coincidentes, pero excluyendo a self.
- Count(type,color,serial) omite las bolsas anidadas, CountEx(type,color,serial) - solo contenido directo. Las restricciones FindDistance/FindVertical se aplican a la tierra; Ignore se aplica a los objetos encontrados.
- El resultado depende del contenido de los contenedores ya recibidos. No hay apertura automática ni solicitud del servidor para el inventario completo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Calcular unidades de oro - guión directo

**Parámetros y flujo de ejecución:**

- type=0x0EED, color=-1. Área - mochila; considere la diferencia de recursividad Count/CountEx.
- Un pie de 1000 dos unidades = 1000, no 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

### 2. Mostrar unidades y número de objetos por separado: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- FindCount se lee inmediatamente después de Count, antes de otra búsqueda.
- Dos pilas de 50 producen 2 artículos y 100 unidades.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

### 3. Continuar sólo si hay suficiente cantidad - clase de escenario

**Parámetros y flujo de ejecución:**

- 100 es el umbral de unidades en este ejemplo.
- Esta es una verificación instantánea, no una reserva de artículos. Las cantidades pueden cambiar entre revisión y transferencia.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
