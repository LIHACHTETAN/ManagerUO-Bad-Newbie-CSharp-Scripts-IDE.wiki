[Українська](API-UO-AllPrice) · [Русский](RU-API-UO-AllPrice) · [English](EN-API-UO-AllPrice) · [Deutsch](DE-API-UO-AllPrice) · [Français](FR-API-UO-AllPrice) · [Italiano](IT-API-UO-AllPrice) · [Español](ES-API-UO-AllPrice) · [繁體中文](ZH-TW-API-UO-AllPrice) · [日本語](JA-API-UO-AllPrice) · [한국어](KO-API-UO-AllPrice)

# UO.AllPrice

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.AllPrice();
void UO.AllPrice(object? arg0);
void UO.AllPrice(object? arg0, object? arg1);
```

Permite el ingreso automático de precios después de colocar un artículo en el inventario de su proveedor. El equipo no transporta artículos por sí mismo. Primero active el modo, luego arrastre el elemento. El precio se envía sólo después de la correspondiente solicitud del servidor. El segundo parámetro filtra el TYPE del artículo.

## Parámetros

- `price`: el primer parámetro es el precio total de todo el artículo/pila expuesto, desde 0 hasta 2147483647. 125 significa precio 125. 0: precio claramente cero (gratis si el servidor lo permite), sin cierre. Un valor negativo desactiva el modo; Se recomienda UO.AllPrice() sin argumentos.
- `type`: el segundo parámetro opcional es TYPE/Gráfico de 0 a 65535, un número o una cadena hexadecimal, por ejemplo 0x0EED. 0 o ausencia - cualquier tipo. El número de serie del artículo y el nombre del objeto no son apropiados. El color no se filtra.

## Valor devuelto

void: sin valor. Activar AllPrice activación de informes. La línea de precio enviado indica que se envió la respuesta, no la aceptación del precio confirmada por el servidor.

## Comportamiento

- El modo se aplica a transferencias posteriores hasta que se desactiva. Una solicitud de precio que ya estaba pendiente antes de la inclusión/transferencia no se completa automáticamente. No responde a las solicitudes de cambio de nombre de proveedor/tienda.
- Requiere que el contenedor pertenezca a otro carácter/NPC conocido por el cliente. El servidor controla el derecho de gestión del vendedor y la aceptabilidad del precio. La mochila normal del personaje, el cofre en el suelo y la tierra no reciben un precio automático.
- Para un proveedor estándar, la solicitud de precio cliloc 1043303 se reconoce independientemente del idioma del cliente. También se admiten mensajes de texto del sistema que comienzan con Escriba un precio, Ingrese un precio, Ingrese el precio, Ingrese un precio o Ingrese un precio. Se deja una invitación desconocida para respuesta manual.
- Se admiten consultas de servidor ASCII y Unicode. Si la invitación no llega en 10 segundos, se cancela la respuesta retrasada. Durante un traslado masivo, la cola también se detiene. Las respuestas ya enviadas no serán recuperadas.
- El otro artículo TYPE no recibe precio. Si MassMove está habilitado, el siguiente envío espera a que se procese la solicitud de precio; una solicitud desconocida o inapropiada detiene la cola para evitar mezclar elementos.
- AllPrice() borra los precios pendientes y desactiva el modo. TerminateAll(), abandonar, morir o cambiar de tarjeta también restablece el precio automático. Este comando no cambia los precios de los productos ya listados.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Un precio para artículos posteriores de cualquier tipo - guión directo

**Parámetros y flujo de ejecución:**

- precio=125: el precio total de cada artículo. type ausente: todos los tipos son adecuados.
- Después del lanzamiento, agregue manualmente el artículo al inventario de su proveedor. El cliente responderá a una solicitud de precio con 125. Cada artículo posterior recibe el mismo precio hasta que se apaga.
- Print sólo se parece a la acción; Este procedimiento en sí no transfiere nada.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### 2. Precio automático solo para un tipo determinado: función de script

**Parámetros y flujo de ejecución:**

- salePrice se transmite como precio=250. itemType se transmite como type=0x0F7A, no serial de un producto separado.
- El precio 250 se refiere a la pila completa que se muestra. El comando no multiplica el precio por el número de unidades que contiene.
- Otros tipos se quedan sin respuesta automática. Para estos, ingrese el precio manualmente o incluya AllPrice con un filtro diferente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

### 3. Exponer explícitamente elementos de forma gratuita: clase de script

**Parámetros y flujo de ejecución:**

- precio=0: envía la cadena 0 al servidor como precio. Esto no es cancelar el diálogo ni cerrarlo.
- type=0x0F7A limita el precio gratuito a este tipo. El comportamiento de la venta gratuita depende de las reglas del servidor.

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
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

### 4. Desactivar precios automáticos: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- Sin argumentos: se desactiva el modo y se eliminan las respuestas pendientes.
- El precio ya fijado por el servidor no cambia. El usuario rellena él mismo la siguiente solicitud de precio.

## Listas Shop / Listas de compra y venta

[Shop listas / Listas de compra y venta](ES-Shop-Lists)

```csharp
UO.AllPrice();
```
