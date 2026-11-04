[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Tiendas y vendedores

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Compra, venta, listados de tiendas, retrasos y precios comerciales personales. AllPrice y MassPriceMove usan el type del elemento donde se especifica en sus opciones.

## Compra y venta: procedimiento

[Abrir catálogo completo y ejemplos](ES-Shop-Lists)

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Buy | [UO.Buy](ES-UO-Topic-shops-vendors#uobuy) |
| Sell | [UO.Sell](ES-UO-Topic-shops-vendors#uosell) |
| AutoBuy | [UO.AutoBuy](ES-UO-Topic-shops-vendors#uoautobuy) |
| AutoSell | [UO.AutoSell](ES-UO-Topic-shops-vendors#uoautosell) |
| Shop List | [UO.GetShopList](ES-UO-Topic-shops-vendors#uogetshoplist) · [UO.ClearShopList](ES-UO-Topic-shops-vendors#uoclearshoplist) · [UO.Shop](ES-UO-Topic-shops-vendors#uoshop) |
| Prices | [UO.GetPrice](ES-UO-Topic-shops-vendors#uogetprice) · [UO.AllPrice](ES-UO-Topic-shops-vendors#uoallprice-1) · [UO.MassPriceMove](ES-UO-Topic-shops-vendors#uomasspricemove-1) |
| VendorMenu | [UO.VendorMenu](ES-UO-Topic-shops-vendors#uovendormenu) |
| SendShopReply | [UO.SendShopReply](ES-UO-Topic-shops-vendors#uosendshopreply) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Compra/Venta

[UO.Buy](ES-UO-Topic-shops-vendors#uobuy) · [UO.Sell](ES-UO-Topic-shops-vendors#uosell) · [UO.AutoBuy](ES-UO-Topic-shops-vendors#uoautobuy) · [UO.AutoBuyEx](ES-UO-Topic-shops-vendors#uoautobuyex) · [UO.AutoSell](ES-UO-Topic-shops-vendors#uoautosell) · [UO.Shop](ES-UO-Topic-shops-vendors#uoshop) · [UO.GetShopList](ES-UO-Topic-shops-vendors#uogetshoplist) · [UO.ClearShopList](ES-UO-Topic-shops-vendors#uoclearshoplist) · [UO.VendorMenu](ES-UO-Topic-shops-vendors#uovendormenu) · [UO.SendShopReply](ES-UO-Topic-shops-vendors#uosendshopreply)

### Precios

[UO.GetPrice](ES-UO-Topic-shops-vendors#uogetprice) · [UO.AllPrice](ES-UO-Topic-shops-vendors#uoallprice-1) · [UO.MassPriceMove](ES-UO-Topic-shops-vendors#uomasspricemove-1)

### Retrasos

[UO.GetAutoBuyDelay](ES-UO-Topic-shops-vendors#uogetautobuydelay) · [UO.GetAutoSellDelay](ES-UO-Topic-shops-vendors#uogetautoselldelay) · [UO.SetAutoBuyDelay](ES-UO-Topic-shops-vendors#uosetautobuydelay) · [UO.SetAutoSellDelay](ES-UO-Topic-shops-vendors#uosetautoselldelay)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.AllPrice

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-shops-vendors#uoallprice-1)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-shops-vendors#uomasspricemove-1)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

## Referencia completa de comandos

---

<a name="uo-allprice"></a>
## UO.AllPrice

[Українська](UO-Topic-shops-vendors#uoallprice-1) · [Русский](RU-UO-Topic-shops-vendors#uoallprice-1) · [English](EN-UO-Topic-shops-vendors#uoallprice-1) · [Deutsch](DE-UO-Topic-shops-vendors#uoallprice-1) · [Français](FR-UO-Topic-shops-vendors#uoallprice-1) · [Italiano](IT-UO-Topic-shops-vendors#uoallprice-1) · [Español](ES-UO-Topic-shops-vendors#uoallprice-1) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoallprice-1) · [日本語](JA-UO-Topic-shops-vendors#uoallprice-1) · [한국어](KO-UO-Topic-shops-vendors#uoallprice-1)

<a name="uo-allprice-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.AllPrice();
void UO.AllPrice(object? price);
void UO.AllPrice(object? price, object? @type);
```

Permite el ingreso automático de precios después de colocar un artículo en el inventario de su proveedor. El equipo no transporta artículos por sí mismo. Primero active el modo, luego arrastre el elemento. El precio se envía sólo después de la correspondiente solicitud del servidor. El segundo parámetro filtra el TYPE del artículo.

<a name="uo-allprice-parámetros"></a>
### Parámetros

- `price`: el primer parámetro es el precio total de todo el artículo/pila expuesto, desde 0 hasta 2147483647. 125 significa precio 125. 0: precio claramente cero (gratis si el servidor lo permite), sin cierre. Un valor negativo desactiva el modo; Se recomienda UO.AllPrice() sin argumentos.
- `type`: el segundo parámetro opcional es TYPE/Gráfico de 0 a 65535, un número o una cadena hexadecimal, por ejemplo 0x0EED. 0 o ausencia - cualquier tipo. El número de serie del artículo y el nombre del objeto no son apropiados. El color no se filtra.

<a name="uo-allprice-valor-devuelto"></a>
### Valor devuelto

void: sin valor. Activar AllPrice activación de informes. La línea de precio enviado indica que se envió la respuesta, no la aceptación del precio confirmada por el servidor.

<a name="uo-allprice-comportamiento"></a>
### Comportamiento

- El modo se aplica a transferencias posteriores hasta que se desactiva. Una solicitud de precio que ya estaba pendiente antes de la inclusión/transferencia no se completa automáticamente. No responde a las solicitudes de cambio de nombre de proveedor/tienda.
- Requiere que el contenedor pertenezca a otro carácter/NPC conocido por el cliente. El servidor controla el derecho de gestión del vendedor y la aceptabilidad del precio. La mochila normal del personaje, el cofre en el suelo y la tierra no reciben un precio automático.
- Para un proveedor estándar, la solicitud de precio cliloc 1043303 se reconoce independientemente del idioma del cliente. También se admiten mensajes de texto del sistema que comienzan con Escriba un precio, Ingrese un precio, Ingrese el precio, Ingrese un precio o Ingrese un precio. Se deja una invitación desconocida para respuesta manual.
- Se admiten consultas de servidor ASCII y Unicode. Si la invitación no llega en 10 segundos, se cancela la respuesta retrasada. Durante un traslado masivo, la cola también se detiene. Las respuestas ya enviadas no serán recuperadas.
- El otro artículo TYPE no recibe precio. Si MassMove está habilitado, el siguiente envío espera a que se procese la solicitud de precio; una solicitud desconocida o inapropiada detiene la cola para evitar mezclar elementos.
- AllPrice() borra los precios pendientes y desactiva el modo. TerminateAll(), abandonar, morir o cambiar de tarjeta también restablece el precio automático. Este comando no cambia los precios de los productos ya listados.

<a name="uo-allprice-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-allprice-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.AllPrice");
UO.AllPrice();
```

<a name="uo-allprice-1-un-precio-para-artículos-posteriores-de-cualquier-tipo---guión-directo"></a>
#### 1. Un precio para artículos posteriores de cualquier tipo - guión directo

**Parámetros y flujo de ejecución:**

- precio=125: el precio total de cada artículo. type ausente: todos los tipos son adecuados.
- Después del lanzamiento, agregue manualmente el artículo al inventario de su proveedor. El cliente responderá a una solicitud de precio con 125. Cada artículo posterior recibe el mismo precio hasta que se apaga.
- Print sólo se parece a la acción; Este procedimiento en sí no transfiere nada.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

<a name="uo-allprice-2-precio-automático-solo-para-un-tipo-determinado-función-de-script"></a>
#### 2. Precio automático solo para un tipo determinado: función de script

**Parámetros y flujo de ejecución:**

- salePrice se transmite como precio=250. itemType se transmite como type=0x0F7A, no serial de un producto separado.
- El precio 250 se refiere a la pila completa que se muestra. El comando no multiplica el precio por el número de unidades que contiene.
- Otros tipos se quedan sin respuesta automática. Para estos, ingrese el precio manualmente o incluya AllPrice con un filtro diferente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

<a name="uo-allprice-3-exponer-explícitamente-elementos-de-forma-gratuita-clase-de-script"></a>
#### 3. Exponer explícitamente elementos de forma gratuita: clase de script

**Parámetros y flujo de ejecución:**

- precio=0: envía la cadena 0 al servidor como precio. Esto no es cancelar el diálogo ni cerrarlo.
- type=0x0F7A limita el precio gratuito a este tipo. El comportamiento de la venta gratuita depende de las reglas del servidor.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

<a name="uo-allprice-4-desactivar-precios-automáticos-secuencia-de-comandos-directa"></a>
#### 4. Desactivar precios automáticos: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- Sin argumentos: se desactiva el modo y se eliminan las respuestas pendientes.
- El precio ya fijado por el servidor no cambia. El usuario rellena él mismo la siguiente solicitud de precio.

<a name="uo-allprice-listas-shop--listas-de-compra-y-venta"></a>
### Listas Shop / Listas de compra y venta

[Shop listas / Listas de compra y venta](ES-Shop-Lists)

```csharp
UO.AllPrice();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-allprice-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-allprice-uoallprice--uoallprice"></a>
#### `UO.AllPrice()` — `UO.AllPrice()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](ES-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice--uoallpriceany"></a>
#### `UO.AllPrice(price)` — `UO.AllPrice(Any)`

**Parámetros:** `price` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](ES-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice-type--uoallpriceanyany"></a>
#### `UO.AllPrice(price, type)` — `UO.AllPrice(Any,Any)`

**Parámetros:** `price` (Any), `type` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](ES-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autobuy"></a>
## UO.AutoBuy

[Українська](UO-Topic-shops-vendors#uoautobuy) · [English](EN-UO-Topic-shops-vendors#uoautobuy) · [Русский](RU-UO-Topic-shops-vendors#uoautobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uoautobuy) · [Français](FR-UO-Topic-shops-vendors#uoautobuy) · [Italiano](IT-UO-Topic-shops-vendors#uoautobuy) · [Español](ES-UO-Topic-shops-vendors#uoautobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautobuy) · [日本語](JA-UO-Topic-shops-vendors#uoautobuy) · [한국어](KO-UO-Topic-shops-vendors#uoautobuy)

### Firmas de C#

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

### Finalidad

Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.

### Parámetros

- `type` / `itemType` — Gráfico/tipo exacto del objeto, 0…65535, no su serial.
- `color` / `itemColor` — -1 o 65535 indica cualquier color;0 indica sin teñir. Use 0…65534 para un color exacto.
- `quantity` — Límite positivo de unidades por oferta, como máximo 65535. Cero o un valor negativo elimina la regla, a diferencia de Amount=0 en el DTO tipado. No es una cantidad objetivo en la mochila.

### Valor devuelto

`void`. La lectura solo consulta el estado. La escritura configura las próximas acciones correspondientes y no confirma resultados del servidor.

### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

La automatización del script funciona mientras su ejecución está activa; finalizar o Stop retira su controlador. En el ejemplo, 5000 es la espera en milisegundos durante la cual abre manualmente la oferta del PNJ deseado. Configurar una regla no abre el comercio ni confirma una transacción.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
```

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
UO.AutoBuy(0x0E21, -1, 0);
```

### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoBuy 0x0E21 -1 10
```

[Compra y venta: propietarios de reglas y ofertas del vendedor](ES-Shop-Lists)

---

<a name="uo-autobuyex"></a>
## UO.AutoBuyEx

[Українська](UO-Topic-shops-vendors#uoautobuyex) · [English](EN-UO-Topic-shops-vendors#uoautobuyex) · [Русский](RU-UO-Topic-shops-vendors#uoautobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uoautobuyex) · [Français](FR-UO-Topic-shops-vendors#uoautobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uoautobuyex) · [Español](ES-UO-Topic-shops-vendors#uoautobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautobuyex) · [日本語](JA-UO-Topic-shops-vendors#uoautobuyex) · [한국어](KO-UO-Topic-shops-vendors#uoautobuyex)

### Firmas de C#

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

### Finalidad

Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.

### Parámetros

- `type` / `itemType` — Gráfico/tipo exacto del objeto, 0…65535, no su serial.
- `color` / `itemColor` — -1 o 65535 indica cualquier color;0 indica sin teñir. Use 0…65534 para un color exacto.
- `quantity` — Límite positivo de unidades por oferta, como máximo 65535. Cero o un valor negativo elimina la regla, a diferencia de Amount=0 en el DTO tipado. No es una cantidad objetivo en la mochila.
- `maxPrice` / `price` — Precio unitario máximo de la oferta del vendedor; 0 es ilimitado. No se usa para botín.
- `name` — Fragmento opcional del nombre sin distinguir mayúsculas; vacío acepta cualquier nombre.

### Valor devuelto

`void`. La lectura solo consulta el estado. La escritura configura las próximas acciones correspondientes y no confirma resultados del servidor.

### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

La automatización del script funciona mientras su ejecución está activa; finalizar o Stop retira su controlador. En el ejemplo, 5000 es la espera en milisegundos durante la cual abre manualmente la oferta del PNJ deseado. Configurar una regla no abre el comercio ni confirma una transacción.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
UO.AutoBuyEx(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

```csharp
UO.AutoBuyEx(0x0E21, 0, 5, 4, "bandage");
UO.Wait(5000);
UO.AutoBuyEx(0x0E21, 0, 0, 0, "");
```

### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoBuyEx 0x0E21 -1 10 4 ""
```

[Compra y venta: propietarios de reglas y ofertas del vendedor](ES-Shop-Lists)

---

<a name="uo-autosell"></a>
## UO.AutoSell

[Українська](UO-Topic-shops-vendors#uoautosell) · [English](EN-UO-Topic-shops-vendors#uoautosell) · [Русский](RU-UO-Topic-shops-vendors#uoautosell) · [Deutsch](DE-UO-Topic-shops-vendors#uoautosell) · [Français](FR-UO-Topic-shops-vendors#uoautosell) · [Italiano](IT-UO-Topic-shops-vendors#uoautosell) · [Español](ES-UO-Topic-shops-vendors#uoautosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautosell) · [日本語](JA-UO-Topic-shops-vendors#uoautosell) · [한국어](KO-UO-Topic-shops-vendors#uoautosell)

### Firmas de C#

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

### Finalidad

Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.

### Parámetros

- `type` / `itemType` — Gráfico/tipo exacto del objeto, 0…65535, no su serial.
- `color` / `itemColor` — -1 o 65535 indica cualquier color;0 indica sin teñir. Use 0…65534 para un color exacto.
- `quantity` — Límite positivo de unidades por oferta, como máximo 65535. Cero o un valor negativo elimina la regla, a diferencia de Amount=0 en el DTO tipado. No es una cantidad objetivo en la mochila.

### Valor devuelto

`void`. La lectura solo consulta el estado. La escritura configura las próximas acciones correspondientes y no confirma resultados del servidor.

### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

La automatización del script funciona mientras su ejecución está activa; finalizar o Stop retira su controlador. En el ejemplo, 5000 es la espera en milisegundos durante la cual abre manualmente la oferta del PNJ deseado. Configurar una regla no abre el comercio ni confirma una transacción.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
```

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
UO.AutoSell(0x0F51, -1, 0);
```

### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,AutoSell 0x0F51 -1 3
```

[Compra y venta: propietarios de reglas y ofertas del vendedor](ES-Shop-Lists)

---

<a name="uo-buy"></a>
## UO.Buy

[Українська](UO-Topic-shops-vendors#uobuy) · [English](EN-UO-Topic-shops-vendors#uobuy) · [Русский](RU-UO-Topic-shops-vendors#uobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uobuy) · [Français](FR-UO-Topic-shops-vendors#uobuy) · [Italiano](IT-UO-Topic-shops-vendors#uobuy) · [Español](ES-UO-Topic-shops-vendors#uobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uobuy) · [日本語](JA-UO-Topic-shops-vendors#uobuy) · [한국어](KO-UO-Topic-shops-vendors#uobuy)

### Firmas de C#

```csharp
void UO.Buy(object? type);
void UO.Buy(object? type, object? color);
void UO.Buy(object? type, object? color, object? quantity);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice, object? name);
```

### Finalidad

Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.

### Parámetros

- `type` / `itemType` — Gráfico/tipo exacto del objeto, 0…65535, no su serial.
- `color` / `itemColor` — -1 o 65535 indica cualquier color;0 indica sin teñir. Use 0…65534 para un color exacto.
- `quantity` — Límite positivo de unidades por oferta, como máximo 65535. Cero o un valor negativo elimina la regla, a diferencia de Amount=0 en el DTO tipado. No es una cantidad objetivo en la mochila.
- `maxPrice` / `price` — Precio unitario máximo de la oferta del vendedor; 0 es ilimitado. No se usa para botín.
- `name` — Fragmento opcional del nombre sin distinguir mayúsculas; vacío acepta cualquier nombre.

Valor inicial: `color=-1`, `quantity=1`, `maxPrice=0`, `name=""`.

### Valor devuelto

`void`. La lectura solo consulta el estado. La escritura configura las próximas acciones correspondientes y no confirma resultados del servidor.

### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

La automatización del script funciona mientras su ejecución está activa; finalizar o Stop retira su controlador. En el ejemplo, 5000 es la espera en milisegundos durante la cual abre manualmente la oferta del PNJ deseado. Configurar una regla no abre el comercio ni confirma una transacción.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
UO.Buy(0x0E21);
UO.Wait(5000);
```

```csharp
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
UO.Buy(0x0E21, -1, 0);
```

### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,Buy 0x0E21 -1 10 4 ""
```

[Compra y venta: propietarios de reglas y ofertas del vendedor](ES-Shop-Lists)

---

<a name="uo-clearshoplist"></a>
## UO.ClearShopList

[Українська](UO-Topic-shops-vendors#uoclearshoplist) · [English](EN-UO-Topic-shops-vendors#uoclearshoplist) · [Русский](RU-UO-Topic-shops-vendors#uoclearshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uoclearshoplist) · [Français](FR-UO-Topic-shops-vendors#uoclearshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uoclearshoplist) · [Español](ES-UO-Topic-shops-vendors#uoclearshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoclearshoplist) · [日本語](JA-UO-Topic-shops-vendors#uoclearshoplist) · [한국어](KO-UO-Topic-shops-vendors#uoclearshoplist)

### Firmas de C#

```csharp
void UO.ClearShopList();
```

### Finalidad

Vacía las reglas de compra/venta de este propietario y desactiva ambas automatizaciones. Mantiene las definiciones de listas y reglas de botín. No cancela solicitudes ya enviadas al servidor.

### Parámetros

Sin parámetros.

### Valor devuelto

`void`. La lectura solo consulta el estado. La escritura configura las próximas acciones correspondientes y no confirma resultados del servidor.

### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

La automatización del script funciona mientras su ejecución está activa; finalizar o Stop retira su controlador. En el ejemplo, 5000 es la espera en milisegundos durante la cual abre manualmente la oferta del PNJ deseado. Configurar una regla no abre el comercio ni confirma una transacción.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
UO.ClearShopList();
UO.Print("Buy enabled: " + UO.BackNewbieAutoBuyEnabled());
UO.Print("Sell enabled: " + UO.BackNewbieAutoSellEnabled());
```

```csharp
UO.Buy(0x0E21, -1, 10);
UO.Wait(5000);
UO.ClearShopList();
```

### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,ClearShopList
```

[Compra y venta: propietarios de reglas y ofertas del vendedor](ES-Shop-Lists)

---

<a name="uo-getautobuydelay"></a>
## UO.GetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uogetautobuydelay) · [English](EN-UO-Topic-shops-vendors#uogetautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uogetautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uogetautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uogetautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uogetautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uogetautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uogetautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uogetautobuydelay)

### Firmas de C#

```csharp
dynamic UO.GetAutoBuyDelay();
```

### Finalidad

retraso de las compras automáticas.

### Parámetros

Sin parámetros.

### Valor devuelto

`dynamic` → CLR `int`.

Valor inicial: `3`.

### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

### Comportamiento real

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,GetAutoBuyDelay
```

---

<a name="uo-getautoselldelay"></a>
## UO.GetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uogetautoselldelay) · [English](EN-UO-Topic-shops-vendors#uogetautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uogetautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uogetautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uogetautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uogetautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uogetautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uogetautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uogetautoselldelay)

### Firmas de C#

```csharp
dynamic UO.GetAutoSellDelay();
```

### Finalidad

retraso de las ventas automáticas.

### Parámetros

Sin parámetros.

### Valor devuelto

`dynamic` → CLR `int`.

Valor inicial: `3`.

### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

### Comportamiento real

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,GetAutoSellDelay
```

---

<a name="uo-getprice"></a>
## UO.GetPrice

[Українська](UO-Topic-shops-vendors#uogetprice) · [Русский](RU-UO-Topic-shops-vendors#uogetprice) · [English](EN-UO-Topic-shops-vendors#uogetprice) · [Deutsch](DE-UO-Topic-shops-vendors#uogetprice) · [Français](FR-UO-Topic-shops-vendors#uogetprice) · [Italiano](IT-UO-Topic-shops-vendors#uogetprice) · [Español](ES-UO-Topic-shops-vendors#uogetprice) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetprice) · [日本語](JA-UO-Topic-shops-vendors#uogetprice) · [한국어](KO-UO-Topic-shops-vendors#uogetprice)

<a name="uo-getprice-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetPrice(object? objID);
```

Lee el Artículo.Precio conocido por el cliente para el artículo serial.

<a name="uo-getprice-parámetros"></a>
### Parámetros

- `objID` — Serie del objeto o nombre admitido de self/backpack/lasttarget/objeto guardado; Las cadenas numéricas y las cadenas 0x se resuelven en tiempo de ejecución.

<a name="uo-getprice-valor-devuelto"></a>
### Valor devuelto

int: conversión no verificada de uint Item.Price a int. Un elemento faltante da 0; los precios superiores a 2147483647 se muestran como int negativos.

<a name="uo-getprice-comportamiento"></a>
### Comportamiento

- El equipo no solicita una propuesta de proveedor. El valor depende de los datos recibidos previamente por el cliente. Cero puede indicar un precio desconocido/cero o la ausencia de un artículo; para probar un objeto use Exists.

<a name="uo-getprice-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getprice-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetPrice(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getprice-1-precio-del-artículo-seleccionado---guión-directo"></a>
#### 1. Precio del artículo seleccionado - guión directo

**Parámetros y flujo de ejecución:**

- El resultado es un Item.Price almacenado en caché.

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprice-2-cero-serial--función-de-script"></a>
#### 2. Cero serial – función de script

**Parámetros y flujo de ejecución:**

- Un elemento faltante da 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

<a name="uo-getprice-3-resumen-de-precios-clase-de-secuencia-de-comandos"></a>
#### 3. Resumen de precios: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Sólo una nueva llamada relee el modelo; la pausa en sí no exige un precio.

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
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprice-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getprice-uogetpriceobjid--uogetpriceany"></a>
#### `UO.GetPrice(objID)` — `UO.GetPrice(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](ES-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgegetprice): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getshoplist"></a>
## UO.GetShopList

[Українська](UO-Topic-shops-vendors#uogetshoplist) · [Русский](RU-UO-Topic-shops-vendors#uogetshoplist) · [English](EN-UO-Topic-shops-vendors#uogetshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uogetshoplist) · [Français](FR-UO-Topic-shops-vendors#uogetshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uogetshoplist) · [Español](ES-UO-Topic-shops-vendors#uogetshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetshoplist) · [日本語](JA-UO-Topic-shops-vendors#uogetshoplist) · [한국어](KO-UO-Topic-shops-vendors#uogetshoplist)

<a name="uo-getshoplist-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetShopList();
```

Lee los productos de la última oferta activa del vendedor NPC. Le permite consultar el tipo, cantidad y precio antes de comprar o vender.

<a name="uo-getshoplist-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getshoplist-valor-devuelto"></a>
### Valor devuelto

Matriz de string: matriz de cadenas, índices de 0. Cada línea: serial|graphic|hue|monto|precio|nombre. Serie - ID posición específica, graphic - tipo, hue - color; los primeros tres campos están escritos en formato 0x. Cantidad: unidades disponibles menos el borrador en la ventana, precio: precio de una unidad, nombre: nombre. Esta no es una lista serial ni una lista bool. Si no hay oferta, la matriz está vacía. El nombre puede contener |: los primeros cinco delimitadores definen los campos, el resto es el nombre.

<a name="uo-getshoplist-comportamiento"></a>
### Comportamiento

- Primero, como acción normal del juego, abra una compra o venta desde el NPC deseado y espere a que el servidor ofrezca. Estos equipos en sí no buscan un vendedor, no abren comercio, no fijan un precio para un vendedor personal y no transfieren artículos entre cofres. ID del vendedor no se pasa como parámetro: en caso de varias ofertas se utiliza la última.
- En el administrador, la oferta se almacena en la sesión de juego. Al cerrar el cliente gráfico se guarda la propuesta y el borrador, al abrirlo se restaura la ventana. Cerrar la tienda, responder, cerrar el servidor o desconectar la conexión elimina la oferta. Autocompra/autoventa Bad Newbie puede procesarlo antes del script.
- La lectura no envía solicitudes al servidor. Esta es una instantánea del suministro ya recibido, no una garantía del stock actual de NPC. El campo de cantidad refleja las unidades, no el número de filas/pilas. ArrayLength(filas) cuenta las posiciones. Los precios aquí leen GetShopList; SendShopReply no acepta el precio.
- La lista explícita reemplaza el borrador y no se agrega al mismo. Repitiendo uno serial suma la cantidad; el total está limitado por la cantidad total del artículo en la oferta. Desconocido serial, cantidad incorrecta o no positiva rechaza la respuesta completa antes de enviarla, guardando la oferta. Si no hay frase, SendShopReply informa un error. La línea "0" no es un comando de deshacer; usar "".

<a name="uo-getshoplist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getshoplist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetShopList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getshoplist-1-analizar-la-primera-posición-guión-directo"></a>
#### 1. Analizar la primera posición: guión directo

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

<a name="uo-getshoplist-2-compra-hasta-diez-vendajes-a-precio-limitado---función-script"></a>
#### 2. Compra hasta diez vendajes a precio limitado - función script

**Parámetros y flujo de ejecución:**

- Solo para oferta de COMPRA preapertura. 0x0E21 — vendas, 5 — precio unitario máximo, 10 — cantidad requerida. Se toma la primera posición adecuada; exacto serial se lee de la oración. El código no inicia la compra en sí.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-getshoplist-3-calcular-el-stock-disponible-del-tipo-seleccionado---clase-de-escenario"></a>
#### 3. Calcular el stock disponible del tipo seleccionado - clase de escenario

**Parámetros y flujo de ejecución:**

- La función auxiliar se proporciona en su totalidad: suma el campo de importe de todas las posiciones del tipo especificado. Si la cláusula está vacía, devuelve 0; Esta es la cantidad de unidades disponibles, no la cantidad de animales o elementos del personaje.

<a name="uo-getshoplist-listas-shop--listas-de-compra-y-venta"></a>
### Listas Shop / Listas de compra y venta

[Shop listas / Listas de compra y venta](ES-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getshoplist-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-getshoplist-uogetshoplist--uogetshoplist"></a>
#### `UO.GetShopList()` — `UO.GetShopList()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetShopList`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuogetshoplist).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](ES-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetshoplist): `bridge.GetShopList()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-masspricemove"></a>
## UO.MassPriceMove

[Українська](UO-Topic-shops-vendors#uomasspricemove-1) · [Русский](RU-UO-Topic-shops-vendors#uomasspricemove-1) · [English](EN-UO-Topic-shops-vendors#uomasspricemove-1) · [Deutsch](DE-UO-Topic-shops-vendors#uomasspricemove-1) · [Français](FR-UO-Topic-shops-vendors#uomasspricemove-1) · [Italiano](IT-UO-Topic-shops-vendors#uomasspricemove-1) · [Español](ES-UO-Topic-shops-vendors#uomasspricemove-1) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uomasspricemove-1) · [日本語](JA-UO-Topic-shops-vendors#uomasspricemove-1) · [한국어](KO-UO-Topic-shops-vendors#uomasspricemove-1)

<a name="uo-masspricemove-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination, object? x, object? y, object? z);
```

Permite la transferencia masiva de artículos de un TYPE con precios automáticos en el inventario de su proveedor. La fuente está determinada por la primera transferencia manual. Cada pila se transfiere en su totalidad y se considera un artículo; Después de su solicitud de precio, el cliente responde y sólo entonces continúa la cola.

<a name="uo-masspricemove-parámetros"></a>
### Parámetros

- `delay`: el primer parámetro es el retraso entre solicitudes de transferencia en milisegundos, un número entero de 0 a 2147483647. 350 significa 0,35 segundos. Con 0 no se envía más de un siguiente acarreo por cuadro de juego. No se agrega ningún retraso a GrabDelay. Un valor negativo desactiva el modo y borra la cola; para apagar, se prefiere una notación UO.MassPriceMove() clara.
- `quantity`: el segundo parámetro es el límite TOTAL de artículos individuales (artículos), incluida la primera transferencia manual. Una pila/pila se considera un artículo, independientemente de la cantidad que contenga. 50 significa hasta 50 pilas enteras o 50 artículos individuales. La pila NO se divide en este límite. 0 - todos los elementos adecuados. No se permiten valores negativos.
- `type` - El tercer parámetro es el código de tipo de artículo (Gráfico/Tipo), el número entero 0..65535, por ejemplo 0x0EED o la cadena "0x0EED" para oro. Esto NO es serial/ID y NO es el nombre AddObject. 0 determina el tipo mediante la primera transferencia manual. Con un tipo explícito, arrastrar otro tipo no activa la cola; El modo continúa esperando un elemento adecuado.
- `price`: el cuarto parámetro requerido es el precio total 0...2147483647 de cada artículo/pila completa que se muestra. 0 significa libre, sin cierre. Se rechaza el precio negativo.
- `destination`: el quinto parámetro opcional es serial o el nombre guardado del contenedor en el inventario de su proveedor. Si no está, se toma del reset manual. Una mochila normal, un cofre en el suelo y un destino=0 se desvían aquí: es imposible fijar un precio en el suelo.
- `x` - Sexto parámetro - X dentro del contenedor del proveedor: -1 o 65535 para colocación automática, en caso contrario 0..65535. Indicado sólo junto con Y y Z.
- `y` - Séptimo parámetro - Y dentro del contenedor del proveedor: -1/65535 para colocación automática, de lo contrario 0..65535. Sólo se indica junto con X y Z.
- `z` — El octavo parámetro es la altura -128...127, dentro del contenedor generalmente 0. Sin X/Y/Z explícito, con un destino determinado, se utilizan -1,-1,0; Al asignar manualmente, se toma la ubicación de reinicio.

<a name="uo-masspricemove-valor-devuelto"></a>
### Valor devuelto

void: sin valor. Activar MassPriceMove habilita la espera de muestra manual. Los mensajes de transferencia y precio indican solicitudes enviadas y no una garantía de aceptación del servidor.

<a name="uo-masspricemove-comportamiento"></a>
### Comportamiento

- Formularios con argumentos 0, 4, 5 o 8. Orden exacto: retraso, cantidad, type, precio, destino, x, y, z. No se admiten tripletas de coordenadas parciales.
- Primero, llame al comando, luego levante y arrastre todo el elemento correspondiente. El tipo 0 lo recuerda TYPE; un tipo explícito omite ajustes manuales de otros tipos. La fuente siempre se toma del primer elemento adecuado.
- La cantidad incluye el primer artículo manual. 50 significa 50 pilas completas de 100, no unidades 50 de la pila. 0 - todos los objetos rectos adecuados. El color no se filtra y los contenedores anidados no se expanden.
- Se aplican las reglas de reconocimiento de solicitud de precio AllPrice, incluidas ASCII/Unicode y 10-segundo de espera. Retraso de pausa - intervalo mínimo: un servidor lento lo aumenta para no confundir precios.
- No es necesario habilitar el modo general AllPrice. El precio de esta operación tiene prioridad sobre AllPrice. No se recomienda cambiar el precio AllPrice o transferir manualmente artículos adicionales durante la cola: una respuesta desconocida o una falla del servidor interrumpe la cola.
- MassPriceMove() desactiva la cola de transferencia actual y cancela la respuesta de precio pendiente; se conserva el AllPrice general, si se habilitó por separado. TerminateAll() desactiva ambos modos. Esta es una cola en común con MassMove: la nueva activación reemplaza a la anterior.
- Si no se reconoce la solicitud de precio, el comando abandona el cuadro de diálogo para entrada manual y detiene más transferencias. La falla del servidor, la muerte, el cambio de mapa y el elemento/contenedor no disponible también dejan de funcionar.
- Llamar repetidamente el mismo comando correctamente, mientras el modo todavía espera el primer arrastre del mouse, desactiva la espera: Desactivar MassMove/MassPriceMove aparece directamente en la ventana del juego. La siguiente llamada vuelve a activar el modo. Después de la primera transferencia, utilice el formulario sin argumentos para detener la cola restante. Las solicitudes que ya se han enviado no se revierten.

<a name="uo-masspricemove-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-masspricemove-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.MassPriceMove");
UO.MassPriceMove();
```

<a name="uo-masspricemove-1-mueva-las-pilas-50-con-el-precio-determinando-el-tipo-con-el-mouse---script-directo"></a>
#### 1. Mueva las pilas 50 con el precio, determinando el tipo con el mouse - script directo

**Parámetros y flujo de ejecución:**

- retraso=350 ms; cantidad=50 de artículos individuales, incluido el primer manual; type=0 recuerda TYPE muestra; precio=125 para cada artículo completo.
- Faltan destino y coordenadas: arrastre la muestra directamente al inventario de su proveedor.
- Si las pilas originales son 100, se transfieren un máximo de 50 pilas completas. Cada uno recibe un precio 125 después de que el servidor lo solicite.

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

<a name="uo-masspricemove-2-todos-los-artículos-de-un-tipo-conocido-en-la-bolsa-del-proveedor-seleccionado---función-de-script"></a>
#### 2. Todos los artículos de un tipo conocido en la bolsa del proveedor seleccionado - función de script

**Parámetros y flujo de ejecución:**

- AddObject le solicita que seleccione una bolsa de proveedor y la guarda como seller_bag. Este es el destino ID; type sigue siendo el código 0x0F7A.
- demora=500, cantidad=0 sin límite, type=0x0F7A, precio=250, destino=vendor_bag.
- Falta X/Y/Z: -1,-1,0. Para iniciar una cola, arrastre manualmente un elemento del tipo apropiado; a partir de ahí se determina la bolsa original.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

<a name="uo-masspricemove-3-especifique-los-ocho-parámetros-y-la-ubicación-dentro-de-la-bolsa---clase-de-escenario"></a>
#### 3. Especifique los ocho parámetros y la ubicación dentro de la bolsa - clase de escenario

**Parámetros y flujo de ejecución:**

- retraso=350 ms; cantidad=10 artículos completos; type=itemType=0x0EED; precio=1000 por cada pila completa.
- destino=vendorBag es el ID real de las bolsas de su proveedor, reemplace el ejemplo. Este es el quinto parámetro, no el cuarto.
- x=60, y=70 es el lugar dentro de esta bolsa, z=0. Estas no son las coordenadas del personaje en el mapa.
- Una vez llamado, arrastre y suelte manualmente la muestra adecuada desde la fuente. Si el servidor rechaza la ubicación, se detiene cualquier solicitud adicional.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

<a name="uo-masspricemove-4-cancelar-cola-y-respuesta-de-precio-pendiente---script-directo"></a>
#### 4. Cancelar cola y respuesta de precio pendiente - script directo

**Parámetros y flujo de ejecución:**

- Sin argumentos, el comando apaga la cola general de transferencias masivas y borra su respuesta de precio pendiente.
- Los precios y transferencias ya aceptados por el servidor no se revierten. Para detener otros procedimientos y habilitar por separado AllPrice, use UO.TerminateAll().

<a name="uo-masspricemove-listas-shop--listas-de-compra-y-venta"></a>
### Listas Shop / Listas de compra y venta

[Shop listas / Listas de compra y venta](ES-Shop-Lists)

```csharp
UO.MassPriceMove();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-masspricemove-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-masspricemove-uomasspricemove--uomasspricemove"></a>
#### `UO.MassPriceMove()` — `UO.MassPriceMove()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](ES-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](ES-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price--uomasspricemoveanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price)` — `UO.MassPriceMove(Any,Any,Any,Any)`

**Parámetros:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](ES-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](ES-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination--uomasspricemoveanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination)` — `UO.MassPriceMove(Any,Any,Any,Any,Any)`

**Parámetros:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](ES-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](ES-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination-x-y-z--uomasspricemoveanyanyanyanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination, x, y, z)` — `UO.MassPriceMove(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](ES-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](ES-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sell"></a>
## UO.Sell

[Українська](UO-Topic-shops-vendors#uosell) · [English](EN-UO-Topic-shops-vendors#uosell) · [Русский](RU-UO-Topic-shops-vendors#uosell) · [Deutsch](DE-UO-Topic-shops-vendors#uosell) · [Français](FR-UO-Topic-shops-vendors#uosell) · [Italiano](IT-UO-Topic-shops-vendors#uosell) · [Español](ES-UO-Topic-shops-vendors#uosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosell) · [日本語](JA-UO-Topic-shops-vendors#uosell) · [한국어](KO-UO-Topic-shops-vendors#uosell)

### Firmas de C#

```csharp
void UO.Sell(object? type);
void UO.Sell(object? type, object? color);
void UO.Sell(object? type, object? color, object? quantity);
```

### Finalidad

Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.

### Parámetros

- `type` / `itemType` — Gráfico/tipo exacto del objeto, 0…65535, no su serial.
- `color` / `itemColor` — -1 o 65535 indica cualquier color;0 indica sin teñir. Use 0…65534 para un color exacto.
- `quantity` — Límite positivo de unidades por oferta, como máximo 65535. Cero o un valor negativo elimina la regla, a diferencia de Amount=0 en el DTO tipado. No es una cantidad objetivo en la mochila.

Valor inicial: `color=-1`, `quantity=1`.

### Valor devuelto

`void`. La lectura solo consulta el estado. La escritura configura las próximas acciones correspondientes y no confirma resultados del servidor.

### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

La automatización del script funciona mientras su ejecución está activa; finalizar o Stop retira su controlador. En el ejemplo, 5000 es la espera en milisegundos durante la cual abre manualmente la oferta del PNJ deseado. Configurar una regla no abre el comercio ni confirma una transacción.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
UO.Sell(0x0F51);
UO.Wait(5000);
```

```csharp
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
UO.Sell(0x0F51, -1, 0);
```

### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,Sell 0x0F51 -1 3
```

[Compra y venta: propietarios de reglas y ofertas del vendedor](ES-Shop-Lists)

---

<a name="uo-sendshopreply"></a>
## UO.SendShopReply

[Українська](UO-Topic-shops-vendors#uosendshopreply) · [Русский](RU-UO-Topic-shops-vendors#uosendshopreply) · [English](EN-UO-Topic-shops-vendors#uosendshopreply) · [Deutsch](DE-UO-Topic-shops-vendors#uosendshopreply) · [Français](FR-UO-Topic-shops-vendors#uosendshopreply) · [Italiano](IT-UO-Topic-shops-vendors#uosendshopreply) · [Español](ES-UO-Topic-shops-vendors#uosendshopreply) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosendshopreply) · [日本語](JA-UO-Topic-shops-vendors#uosendshopreply) · [한국어](KO-UO-Topic-shops-vendors#uosendshopreply)

<a name="uo-sendshopreply-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.SendShopReply(object? reply);
```

Envía la selección de productos a la última oferta activa del vendedor NPC. La dirección de la transacción está determinada por la oferta: comprarle a NPC o venderle.

<a name="uo-sendshopreply-parámetros"></a>
### Parámetros

- `reply` — Cadena: "serial:cantidad"; varias posiciones están separadas por |, ; o coma. En lugar de : digamos =. Serie: posiciones ID de GetShopList, decimal o 0x, no graphic ni ID vendedor. La cantidad es un número entero positivo de unos, no el número de pilas; sin él, se toma 1. "aceptar" no distingue entre mayúsculas y minúsculas o "1" confirma la ventana de borrador; una línea vacía cancela la transacción con una respuesta vacía.

<a name="uo-sendshopreply-valor-devuelto"></a>
### Valor devuelto

void - No hay valor de devolución: ni true/false, ni el importe, ni la confirmación de compra. El servidor decide si la transacción es válida. Después de enviar, verifique si hay elementos actualizados, oro o mensajes del servidor.

<a name="uo-sendshopreply-comportamiento"></a>
### Comportamiento

- Primero, como acción normal del juego, abra una compra o venta desde el NPC deseado y espere a que el servidor ofrezca. Estos equipos en sí no buscan un vendedor, no abren comercio, no fijan un precio para un vendedor personal y no transfieren artículos entre cofres. ID del vendedor no se pasa como parámetro: en caso de varias ofertas se utiliza la última.
- En el administrador, la oferta se almacena en la sesión de juego. Al cerrar el cliente gráfico se guarda la propuesta y el borrador, al abrirlo se restaura la ventana. Cerrar la tienda, responder, cerrar el servidor o desconectar la conexión elimina la oferta. Autocompra/autoventa Bad Newbie puede procesarlo antes del script.
- La lectura no envía solicitudes al servidor. Esta es una instantánea del suministro ya recibido, no una garantía del stock actual de NPC. El campo de cantidad refleja las unidades, no el número de filas/pilas. ArrayLength(filas) cuenta las posiciones. Los precios aquí leen GetShopList; SendShopReply no acepta el precio.
- La lista explícita reemplaza el borrador y no se agrega al mismo. Repitiendo uno serial suma la cantidad; el total está limitado por la cantidad total del artículo en la oferta. Desconocido serial, cantidad incorrecta o no positiva rechaza la respuesta completa antes de enviarla, guardando la oferta. Si no hay frase, SendShopReply informa un error. La línea "0" no es un comando de deshacer; usar "".

<a name="uo-sendshopreply-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-sendshopreply-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.SendShopReply");
UO.SendShopReply("");
```

<a name="uo-sendshopreply-1-selecciona-hasta-tres-unidades-de-la-primera-posición---guión-directo"></a>
#### 1. Selecciona hasta tres unidades de la primera posición - guión directo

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

<a name="uo-sendshopreply-2-seleccione-un-artículo-a-la-vez-dentro-del-presupuesto---función-de-script"></a>
#### 2. Seleccione un artículo a la vez dentro del presupuesto - función de script

**Parámetros y flujo de ejecución:**

- Sólo para oferta de COMPRA: presupuesto 30, tipo 0x0E21. Se selecciona una unidad de cada artículo elegible si el precio es positivo y está dentro del presupuesto restante. La cadena se concatena usando |; uno SendShopReply envía la selección completa.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-sendshopreply-3-confirmar-borrador-de-ventana---clase-de-script"></a>
#### 3. Confirmar borrador de ventana - Clase de script

**Parámetros y flujo de ejecución:**

- Preselecciona cantidades en el escaparate de la tienda. "aceptar" envía exactamente este borrador; Después de cerrar la ventana del juego, se guarda. Si no se selecciona nada, se enviará una respuesta vacía. "1" es sinónimo de confirmación, no de serial asunto.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SendShopReply("accept");
        return null;
    }
}
```

<a name="uo-sendshopreply-4-cancelar-oferta---guión-directo"></a>
#### 4. Cancelar oferta - guión directo

**Parámetros y flujo de ejecución:**

- Una línea vacía envía una respuesta vacía y cierra la oferta activa. El cheque GetShopList evita ser llamado cuando no hay bienes, pero no distingue entre una oración vacía y una ausente.

<a name="uo-sendshopreply-listas-shop--listas-de-compra-y-venta"></a>
### Listas Shop / Listas de compra y venta

[Shop listas / Listas de compra y venta](ES-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sendshopreply-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-sendshopreply-uosendshopreplyreply--uosendshopreplyany"></a>
#### `UO.SendShopReply(reply)` — `UO.SendShopReply(Any)`

**Parámetros:** `reply` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.SendShopReply`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuosendshopreply).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`](ES-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgesendshopreply): `bridge.SendShopReply(reply.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `reply.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setautobuydelay"></a>
## UO.SetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uosetautobuydelay) · [English](EN-UO-Topic-shops-vendors#uosetautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uosetautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uosetautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uosetautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uosetautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uosetautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosetautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uosetautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uosetautobuydelay)

### Firmas de C#

```csharp
void UO.SetAutoBuyDelay(object? value);
```

### Finalidad

retraso de las compras automáticas.

### Parámetros

`value` — retraso de las compras automáticas. milisegundos. `0…65535`.

### Valor devuelto

`void`.

Valor inicial: `3`.

### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

### Comportamiento real

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,SetAutoBuyDelay 0
```

---

<a name="uo-setautoselldelay"></a>
## UO.SetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uosetautoselldelay) · [English](EN-UO-Topic-shops-vendors#uosetautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uosetautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uosetautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uosetautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uosetautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uosetautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosetautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uosetautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uosetautoselldelay)

### Firmas de C#

```csharp
void UO.SetAutoSellDelay(object? value);
```

### Finalidad

retraso de las ventas automáticas.

### Parámetros

`value` — retraso de las ventas automáticas. milisegundos. `0…65535`.

### Valor devuelto

`void`.

Valor inicial: `3`.

### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

### Comportamiento real

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,SetAutoSellDelay 0
```

---

<a name="uo-shop"></a>
## UO.Shop

[Українська](UO-Topic-shops-vendors#uoshop) · [Русский](RU-UO-Topic-shops-vendors#uoshop) · [English](EN-UO-Topic-shops-vendors#uoshop) · [Deutsch](DE-UO-Topic-shops-vendors#uoshop) · [Français](FR-UO-Topic-shops-vendors#uoshop) · [Italiano](IT-UO-Topic-shops-vendors#uoshop) · [Español](ES-UO-Topic-shops-vendors#uoshop) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoshop) · [日本語](JA-UO-Topic-shops-vendors#uoshop) · [한국어](KO-UO-Topic-shops-vendors#uoshop)

<a name="uo-shop-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.Shop();
```

Imprime una lista local de líneas comerciales.

<a name="uo-shop-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-shop-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-shop-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias lee bridge.GetShopList y concatena las líneas mediante "|" para SystemMessage. El menú del vendedor no se abre, no se realiza compra/venta.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

<a name="uo-shop-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-shop-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.Shop");
UO.Shop();
```

<a name="uo-shop-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Imprime una lista local de líneas comerciales.

```csharp
UO.Shop();
```

<a name="uo-shop-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias lee bridge.GetShopList y concatena las líneas mediante "|" para SystemMessage. El menú del vendedor no se abre, no se realiza compra/venta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Shop();
    UO.Print(UO.GetArrayLength(UO.GetShopList()));
    return null;
}
```

<a name="uo-shop-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Shop();
        UO.TextOpen();
        UO.TextPrint("Shop list was printed in the journal");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shop-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-shop-uoshop--uoshop"></a>
#### `UO.Shop()` — `UO.Shop()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](ES-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetshoplist): `bridge.GetShopList()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-vendormenu"></a>
## UO.VendorMenu

[Українська](UO-Topic-shops-vendors#uovendormenu) · [Русский](RU-UO-Topic-shops-vendors#uovendormenu) · [English](EN-UO-Topic-shops-vendors#uovendormenu) · [Deutsch](DE-UO-Topic-shops-vendors#uovendormenu) · [Français](FR-UO-Topic-shops-vendors#uovendormenu) · [Italiano](IT-UO-Topic-shops-vendors#uovendormenu) · [Español](ES-UO-Topic-shops-vendors#uovendormenu) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uovendormenu) · [日本語](JA-UO-Topic-shops-vendors#uovendormenu) · [한국어](KO-UO-Topic-shops-vendors#uovendormenu)

<a name="uo-vendormenu-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.VendorMenu(object? vendor);
void UO.VendorMenu(object? menu, object? choice);
```

Utiliza un vendedor o registra un gancho de menú permanente.

<a name="uo-vendormenu-parámetros"></a>
### Parámetros

- `vendor` — Formulario con un argumento: serial/alias del objeto vendedor.
- `menu`: un formulario con dos argumentos: un título y un elemento de menú, ambos como texto. Esta es una operación diferente; el primer argumento no es serial.
- `choice`: un formulario con dos argumentos: un título y un elemento de menú, ambos como texto. Esta es una operación diferente; el primer argumento no es serial.

<a name="uo-vendormenu-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

<a name="uo-vendormenu-comportamiento"></a>
### Comportamiento

- Un argumento llama puente.UseObject. Los dos argumentos llaman bridge.AddMenuHook(menu,choice,true), donde true significa un gancho repetible.
- No compra ni vende automáticamente. La apertura y selección de menús la determina el servidor; el gancho registrado actúa en los siguientes menús coincidentes hasta que se cancele.
- Para formularios de menú/opción, el administrador selecciona el primer menú cuyo título contiene mensajes, sin distinguir entre mayúsculas y minúsculas; SessionMenu selecciona el primer elemento cuyo nombre contiene opciones, y tampoco distingue entre mayúsculas y minúsculas. El texto en blanco es adecuado para cualquier persona; El texto numérico es un fragmento del nombre, no un índice. Una selección exitosa envía una respuesta y cierra el menú local. Un enlace único se elimina sólo después de una selección exitosa; queda un gancho permanente.

<a name="uo-vendormenu-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-vendormenu-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.VendorMenu");
UO.VendorMenu("lasttarget");
```

<a name="uo-vendormenu-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Utiliza un vendedor o registra un gancho de menú permanente.

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-vendormenu-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Un argumento llama puente.UseObject. Los dos argumentos llaman bridge.AddMenuHook(menu,choice,true), donde true significa un gancho repetible.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.VendorMenu("Vendor", "Buy");
    return null;
}
```

<a name="uo-vendormenu-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No compra ni vende automáticamente. La apertura y selección de menús la determina el servidor; el gancho registrado actúa en los siguientes menús coincidentes hasta que se cancele.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        UO.CancelMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-vendormenu-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-vendormenu-uovendormenuvendor--uovendormenuany"></a>
#### `UO.VendorMenu(vendor)` — `UO.VendorMenu(Any)`

**Parámetros:** `vendor` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](ES-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ES-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a name="uo-vendormenu-uovendormenumenu-choice--uovendormenuanyany"></a>
#### `UO.VendorMenu(menu, choice)` — `UO.VendorMenu(Any,Any)`

**Parámetros:** `menu` (Any), `choice` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](ES-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ES-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
