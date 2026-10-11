[Українська](API-UO-Sell) · [Русский](RU-API-UO-Sell) · [English](EN-API-UO-Sell) · [Deutsch](DE-API-UO-Sell) · [Français](FR-API-UO-Sell) · [Italiano](IT-API-UO-Sell) · [Español](ES-API-UO-Sell) · [繁體中文](ZH-TW-API-UO-Sell) · [日本語](JA-API-UO-Sell) · [한국어](KO-API-UO-Sell)

# UO.Sell

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Sell(object? arg0);
void UO.Sell(object? arg0, object? arg1);
void UO.Sell(object? arg0, object? arg1, object? arg2);
```

Crea, actualiza o elimina una regla de venta automática en la lista principal predeterminada del perfil actual de Bad Newbie. El comando configura el procesamiento futuro de la oferta del vendedor NPC; no dice compra/venta, no abre tienda y no confirma la transacción. Procedimiento completo: [listados de tiendas](ES-Shop-Lists).

## Parámetros

- `type` - Producto gráfico 0..65535: por ejemplo 0x0F7A - Perla Negra, 0x0F51 - daga. Este no es el serial del vendedor/artículo ni el body del personaje. Se rechaza un número negativo o un número mayor que 65535. Aquí 0xFFFF es un graphic específico, no una máscara de todos los productos.
- `color` — Tono del producto: número negativo o 0xFFFF — cualquiera; 0 - sólo artículos sin pintar. Para hue preciso, utilice 0...65534. No utilice colores fuera de este rango: un valor positivo se convierte en ushort. El valor predeterminado es 1.
- `quantity`: la cantidad de UNIDADES de productos por oferta de tienda recibida, no la cantidad de pilas ni el saldo deseado en la mochila. Lo positivo se limita a 65535. 0/negativo elimina la regla de coincidencia type+color del valor predeterminado; no es "toda la cantidad". El valor predeterminado es 1.

## Valor devuelto

void - sin valor. Llame en una línea separada, sin var resultado = y sin if. El final de la llamada significa el final de la configuración, no una transacción exitosa. Si no hay perfil o graphic no válido no se crea la regla; No hay resultado numérico del error. Verifique la transacción real según el contenido de la mochila, el oro y la respuesta del servidor.

## Comportamiento

- Sell ​​toma de los argumentos 1 a 3; Falta el color correcto=-1, cantidad=1.
- La clave de regla es graphic y la máscara hue en Predeterminado. La llamada repetida reemplaza la cantidad y otros campos de esta regla; no añade otro límite además del anterior. Sin precio/nombre, se eliminan las restricciones anteriores en estos campos.
- Regla nueva/actualizada Habilitada=true. El cambio general de compra/venta se establece en función de la presencia de reglas y el perfil se guarda. La lista predeterminada deshabilitada en sí no se habilita automáticamente: tanto el modo general como la lista deben estar habilitados en la configuración. Otras listas con nombres no se modifican.
- El procesamiento comienza cuando llega una lista de mercancías. El límite se gasta en total en las filas que coinciden con una regla. Para cada posición, se utiliza la primera regla habilitada coincidente. La reapertura de la tienda ofrece una nueva oferta y un nuevo límite mientras la regla esté activa.
- Trabaja a tope con Bad Newbie; en Classic esta automatización está deshabilitada. No sustituya el nombre NPC ni el nombre de la lista guardada en los parámetros. [AutoBuyEx](ES-API-UO-AutoBuyEx) agrega filtros de precio/nombre al comprar; [ClearShopList](ES-API-UO-ClearShopList) restablece ambas automatizaciones por completo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Permitir la venta de una daga - guión directo

**Parámetros y flujo de ejecución:**

- 0x0F51 - graphic daga, cualquiera hue, 1 - una por frase. El equipo no selecciona un serial específico y no prueba la utilidad/valor del artículo. Seleccione el type/color exacto de su artículo.

```csharp
UO.Sell(0x0F51);
```

### 2. Vender sólo una bata de un determinado color es función del guión.

**Parámetros y flujo de ejecución:**

- 0x1F03 es un ejemplo de una bata graphic estándar, 0x0044 es un ejemplo de hue. Reemplace ambos con su producto. 5 — unidades, no precio; No se aceptan los parámetros de precio mínimo y nombre Sell/AutoSell. El servidor debe incluir el artículo en la oferta de venta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Sell(0x1F03, 0x0044, 5);
    return null;
}
```

### 3. Deshabilite dos tipos de ventas antes de ir a NPC - clase de script

**Parámetros y flujo de ejecución:**

- El nombre del procedimiento es arbitrario; itemType y hue son sus parámetros. Se conservan otras reglas, compras y listas de nombres personalizados. Si otra lista habilitada también vende estos artículos, desactive la regla correspondiente a través de la configuración.

## Listas Shop / Listas de compra y venta

[Shop listas / Listas de compra y venta](ES-Shop-Lists)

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
        RemoveSaleRule(0x0F51, -1);
        RemoveSaleRule(0x1F03, 0x0044);
        return null;
    }

    void RemoveSaleRule(dynamic itemType, dynamic hue)
    {
        UO.Sell(itemType, hue, 0);
    }
}
```
