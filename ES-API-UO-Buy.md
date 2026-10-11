[Українська](API-UO-Buy) · [Русский](RU-API-UO-Buy) · [English](EN-API-UO-Buy) · [Deutsch](DE-API-UO-Buy) · [Français](FR-API-UO-Buy) · [Italiano](IT-API-UO-Buy) · [Español](ES-API-UO-Buy) · [繁體中文](ZH-TW-API-UO-Buy) · [日本語](JA-API-UO-Buy) · [한국어](KO-API-UO-Buy)

# UO.Buy

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Buy(object? arg0);
void UO.Buy(object? arg0, object? arg1);
void UO.Buy(object? arg0, object? arg1, object? arg2);
void UO.Buy(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.Buy(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Crea, actualiza o elimina una regla de compra automática en la lista principal predeterminada del perfil actual de Bad Newbie. El comando configura el procesamiento futuro de la oferta del vendedor NPC; no dice compra/venta, no abre tienda y no confirma la transacción. Procedimiento completo: [listados de tiendas](ES-Shop-Lists).

## Parámetros

- `type` - Producto gráfico 0..65535: por ejemplo 0x0F7A - Perla Negra, 0x0F51 - daga. Este no es el serial del vendedor/artículo ni el body del personaje. Se rechaza un número negativo o un número mayor que 65535. Aquí 0xFFFF es un graphic específico, no una máscara de todos los productos.
- `color` — Tono del producto: número negativo o 0xFFFF — cualquiera; 0 - sólo artículos sin pintar. Para hue preciso, utilice 0...65534. No utilice colores fuera de este rango: un valor positivo se convierte en ushort. El valor predeterminado es 1.
- `quantity`: la cantidad de UNIDADES de productos por oferta de tienda recibida, no la cantidad de pilas ni el saldo deseado en la mochila. Lo positivo se limita a 65535. 0/negativo elimina la regla de coincidencia type+color del valor predeterminado; no es "toda la cantidad". El valor predeterminado es 1.
- `maxPrice` — Precio máximo de UNA unidad, no de toda la transacción. 0/negativo – sin precio máximo. Se permiten productos que sean más caros que el límite positivo. El precio no se negocia ni cambia en el servidor. El valor predeterminado es 0.
- `name` — Subcadena del nombre del PRODUCTO, sin distinguir entre mayúsculas y minúsculas; Se eliminan los espacios de los bordes, línea vacía: sin filtro. Este no es el nombre del vendedor ni el nombre del anuncio. Por ejemplo, "Black Pearl" verifica el texto de la posición de la tienda si el servidor envió exactamente ese nombre. El valor predeterminado es una cadena vacía.

## Valor devuelto

void - sin valor. Llame en una línea separada, sin var resultado = y sin if. El final de la llamada significa el final de la configuración, no una transacción exitosa. Si no hay perfil o graphic no válido no se crea la regla; No hay resultado numérico del error. Verifique la transacción real según el contenido de la mochila, el oro y la respuesta del servidor.

## Comportamiento

- Buy acepta argumentos de 1 a 5; falta el color correcto=-1, cantidad=1, maxPrice=0, nombre="".
- La clave de regla es graphic y la máscara hue en Predeterminado. La llamada repetida reemplaza la cantidad y otros campos de esta regla; no añade otro límite además del anterior. Sin precio/nombre, se eliminan las restricciones anteriores en estos campos.
- Regla nueva/actualizada Habilitada=true. El cambio general de compra/venta se establece en función de la presencia de reglas y el perfil se guarda. La lista predeterminada deshabilitada en sí no se habilita automáticamente: tanto el modo general como la lista deben estar habilitados en la configuración. Otras listas con nombres no se modifican.
- El procesamiento comienza cuando llega una lista de mercancías. El límite se gasta en total en las filas que coinciden con una regla. Para cada posición, se utiliza la primera regla habilitada coincidente. La reapertura de la tienda ofrece una nueva oferta y un nuevo límite mientras la regla esté activa.
- Trabaja a tope con Bad Newbie; en Classic esta automatización está deshabilitada. No sustituya el nombre NPC ni el nombre de la lista guardada en los parámetros. [AutoBuyEx](ES-API-UO-AutoBuyEx) agrega filtros de precio/nombre al comprar; [ClearShopList](ES-API-UO-ClearShopList) restablece ambas automatizaciones por completo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Preparar la compra de una unidad de reactivo - guión directo

**Parámetros y flujo de ejecución:**

- 0x0F7A - graphic reactivo, no ID NPC. Cantidad - 1; color - cualquiera. No se especifica ningún precio máximo en este formulario. El script en sí no dice nada y no abre la tienda. La regla continúa aplicándose para oraciones posteriores hasta que la cambie o la desactive.

```csharp
UO.Buy(0x0F7A);
```

### 2. Configurar un suministro de reactivos para una oferta de tienda: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 20: máximo en respuesta de una tienda, y no "llevar la cantidad a 20". 5 — precio por unidad, “Black Pearl” — subcadena del nombre del producto. Si el servidor llama al reactivo de manera diferente, cambie el filtro o pase "". La falta de bienes, dinero y reglas del servidor determinan el resultado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Buy(0x0F7A, 0, 20, 5, "Black Pearl");
    return null;
}
```

### 3. Eliminar reglas seleccionadas sin restablecer otras listas - clase de script

**Parámetros y flujo de ejecución:**

- El asistente acepta graphic. Sólo se eliminan las reglas predeterminadas con AnyHue; se mantienen las reglas individuales hue=0. Esto no cancela una oferta ya enviada al servidor. Para eliminar un color exacto pasa el mismo hue con el que se creó la regla.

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
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.Buy(itemType, -1, 0);
    }
}
```
