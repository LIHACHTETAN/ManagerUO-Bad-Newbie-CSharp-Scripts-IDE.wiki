[Українська](API-UO-GetShopList) · [Русский](RU-API-UO-GetShopList) · [English](EN-API-UO-GetShopList) · [Deutsch](DE-API-UO-GetShopList) · [Français](FR-API-UO-GetShopList) · [Italiano](IT-API-UO-GetShopList) · [Español](ES-API-UO-GetShopList) · [繁體中文](ZH-TW-API-UO-GetShopList) · [日本語](JA-API-UO-GetShopList) · [한국어](KO-API-UO-GetShopList)

# UO.GetShopList

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetShopList();
```

Lee los productos de la última oferta activa del vendedor NPC. Le permite consultar el tipo, cantidad y precio antes de comprar o vender.

## Parámetros

No hay parámetros.

## Valor devuelto

Matriz de string: matriz de cadenas, índices de 0. Cada línea: serial|graphic|hue|monto|precio|nombre. Serie - ID posición específica, graphic - tipo, hue - color; los primeros tres campos están escritos en formato 0x. Cantidad: unidades disponibles menos el borrador en la ventana, precio: precio de una unidad, nombre: nombre. Esta no es una lista serial ni una lista bool. Si no hay oferta, la matriz está vacía. El nombre puede contener |: los primeros cinco delimitadores definen los campos, el resto es el nombre.

## Comportamiento

- Primero, como acción normal del juego, abra una compra o venta desde el NPC deseado y espere a que el servidor ofrezca. Estos equipos en sí no buscan un vendedor, no abren comercio, no fijan un precio para un vendedor personal y no transfieren artículos entre cofres. ID del vendedor no se pasa como parámetro: en caso de varias ofertas se utiliza la última.
- En el administrador, la oferta se almacena en la sesión de juego. Al cerrar el cliente gráfico se guarda la propuesta y el borrador, al abrirlo se restaura la ventana. Cerrar la tienda, responder, cerrar el servidor o desconectar la conexión elimina la oferta. Autocompra/autoventa Bad Newbie puede procesarlo antes del script.
- La lectura no envía solicitudes al servidor. Esta es una instantánea del suministro ya recibido, no una garantía del stock actual de NPC. El campo de cantidad refleja las unidades, no el número de filas/pilas. ArrayLength(filas) cuenta las posiciones. Los precios aquí leen GetShopList; SendShopReply no acepta el precio.
- La lista explícita reemplaza el borrador y no se agrega al mismo. Repitiendo uno serial suma la cantidad; el total está limitado por la cantidad total del artículo en la oferta. Desconocido serial, cantidad incorrecta o no positiva rechaza la respuesta completa antes de enviarla, guardando la oferta. Si no hay frase, SendShopReply informa un error. La línea "0" no es un comando de deshacer; usar "".

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Analizar la primera posición: guión directo

**Parámetros y flujo de ejecución:**

- GetWord utiliza el índice de 0: 0 - serial, 1 - graphic, 2 - hue, 3 - cantidad, 4 - precio. Antes de las filas [0] se verifica la longitud de la matriz.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2. Compra hasta diez vendajes a precio limitado - función script

**Parámetros y flujo de ejecución:**

- Solo para oferta de COMPRA preapertura. 0x0E21 — vendas, 5 — precio unitario máximo, 10 — cantidad requerida. Se toma la primera posición adecuada; exacto serial se lee de la oración. El código no inicia la compra en sí.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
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

### 3. Calcular el stock disponible del tipo seleccionado - clase de escenario

**Parámetros y flujo de ejecución:**

- La función auxiliar se proporciona en su totalidad: suma el campo de importe de todas las posiciones del tipo especificado. Si la cláusula está vacía, devuelve 0; Esta es la cantidad de unidades disponibles, no la cantidad de animales o elementos del personaje.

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
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```
