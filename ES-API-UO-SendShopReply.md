[Українська](API-UO-SendShopReply) · [Русский](RU-API-UO-SendShopReply) · [English](EN-API-UO-SendShopReply) · [Deutsch](DE-API-UO-SendShopReply) · [Français](FR-API-UO-SendShopReply) · [Italiano](IT-API-UO-SendShopReply) · [Español](ES-API-UO-SendShopReply) · [繁體中文](ZH-TW-API-UO-SendShopReply) · [日本語](JA-API-UO-SendShopReply) · [한국어](KO-API-UO-SendShopReply)

# UO.SendShopReply

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SendShopReply(object? arg0);
```

Envía la selección de productos a la última oferta activa del vendedor NPC. La dirección de la transacción está determinada por la oferta: comprarle a NPC o venderle.

## Parámetros

- `reply` — Cadena: "serial:cantidad"; varias posiciones están separadas por |, ; o coma. En lugar de : digamos =. Serie: posiciones ID de GetShopList, decimal o 0x, no graphic ni ID vendedor. La cantidad es un número entero positivo de unos, no el número de pilas; sin él, se toma 1. "aceptar" no distingue entre mayúsculas y minúsculas o "1" confirma la ventana de borrador; una línea vacía cancela la transacción con una respuesta vacía.

## Valor devuelto

void - No hay valor de devolución: ni true/false, ni el importe, ni la confirmación de compra. El servidor decide si la transacción es válida. Después de enviar, verifique si hay elementos actualizados, oro o mensajes del servidor.

## Comportamiento

- Primero, como acción normal del juego, abra una compra o venta desde el NPC deseado y espere a que el servidor ofrezca. Estos equipos en sí no buscan un vendedor, no abren comercio, no fijan un precio para un vendedor personal y no transfieren artículos entre cofres. ID del vendedor no se pasa como parámetro: en caso de varias ofertas se utiliza la última.
- En el administrador, la oferta se almacena en la sesión de juego. Al cerrar el cliente gráfico se guarda la propuesta y el borrador, al abrirlo se restaura la ventana. Cerrar la tienda, responder, cerrar el servidor o desconectar la conexión elimina la oferta. Autocompra/autoventa Bad Newbie puede procesarlo antes del script.
- La lectura no envía solicitudes al servidor. Esta es una instantánea del suministro ya recibido, no una garantía del stock actual de NPC. El campo de cantidad refleja las unidades, no el número de filas/pilas. ArrayLength(filas) cuenta las posiciones. Los precios aquí leen GetShopList; SendShopReply no acepta el precio.
- La lista explícita reemplaza el borrador y no se agrega al mismo. Repitiendo uno serial suma la cantidad; el total está limitado por la cantidad total del artículo en la oferta. Desconocido serial, cantidad incorrecta o no positiva rechaza la respuesta completa antes de enviarla, guardando la oferta. Si no hay frase, SendShopReply informa un error. La línea "0" no es un comando de deshacer; usar "".

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Selecciona hasta tres unidades de la primera posición - guión directo

**Parámetros y flujo de ejecución:**

- Se seleccionan hasta 3 unidades de primera posición; serial no tiene piel dura. Para una oferta de compra es una compra, para una oferta de venta es una venta. Comprueba qué oferta tienes abierta.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2. Seleccione un artículo a la vez dentro del presupuesto - función de script

**Parámetros y flujo de ejecución:**

- Sólo para oferta de COMPRA: presupuesto 30, tipo 0x0E21. Se selecciona una unidad de cada artículo elegible si el precio es positivo y está dentro del presupuesto restante. La cadena se concatena usando |; uno SendShopReply envía la selección completa.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

### 3. Confirmar borrador de ventana - Clase de script

**Parámetros y flujo de ejecución:**

- Preselecciona cantidades en el escaparate de la tienda. "aceptar" envía exactamente este borrador; Después de cerrar la ventana del juego, se guarda. Si no se selecciona nada, se enviará una respuesta vacía. "1" es sinónimo de confirmación, no de serial asunto.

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
        UO.SendShopReply("accept");
        return null;
    }
}
```

### 4. Cancelar oferta - guión directo

**Parámetros y flujo de ejecución:**

- Una línea vacía envía una respuesta vacía y cierra la oferta activa. El cheque GetShopList evita ser llamado cuando no hay bienes, pero no distingue entre una oración vacía y una ausente.

## Listas Shop / Listas de compra y venta

[Shop listas / Listas de compra y venta](ES-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
