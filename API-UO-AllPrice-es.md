# UO.AllPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Permite el ingreso automático de precios después de colocar un artículo en el inventario de su proveedor. El equipo no transporta artículos por sí mismo. Primero active el modo, luego arrastre el elemento. El precio se envía sólo después de la correspondiente solicitud del servidor. El segundo parámetro filtra el TYPE del artículo.

## Sintaxis exacta

```text
UO.AllPrice() -> Unit
UO.AllPrice(price:Any) -> Unit
UO.AllPrice(price:Any, type:Any) -> Unit
```

## Parámetros

- `price` — El primer parámetro es el precio total de todo el item/stack expuesto, desde 0 hasta 2147483647. 125 significa que el precio es 125. 0: precio claramente cero (gratis si el servidor lo permite), sin cierre. Un valor negativo desactiva el modo; Se recomienda UO.AllPrice() sin argumentos.
- `type` — El segundo parámetro opcional es TYPE/Graphic de 0 a 65535, un número o una cadena hex, por ejemplo 0x0EED. 0 o ausencia - cualquier tipo. Serial del artículo y el nombre del objeto no coinciden. El color no se filtra.

## Devuelve

Unit: sin valor. Activate AllPrice informa encendido. La línea sent price informa la respuesta enviada, no la aceptación del precio confirmada por el servidor.

## Comportamiento

- Formas: UO.AllPrice(), UO.AllPrice(price), UO.AllPrice(price,type). En el chat con el prefijo estándar: ,allprice 125 0x0EED. Para la clave, utilice Basic Command.
- El modo se aplica a transferencias posteriores hasta que se desactiva. Una solicitud de precio que ya estaba pendiente antes de la inclusión/transferencia no se completa automáticamente. No responde a las solicitudes de cambio de nombre de proveedor/tienda.
- Requiere que el contenedor pertenezca a otro personaje conocido por el cliente/NPC. El servidor controla el derecho de gestión del vendedor y la aceptabilidad del precio. La mochila normal del personaje, el cofre en el suelo y la tierra no reciben un precio automático.
- Para un proveedor estándar, la solicitud de precio cliloc 1043303 se reconoce independientemente del idioma del cliente. También se admiten mensajes de texto del sistema que comienzan con Type in a price, Enter a price, Enter the price, Ingresar precio o Ingresar precio. Se deja una invitación desconocida para respuesta manual.
- Se admiten solicitudes de servidor ASCII y Unicode. Si la invitación no llega dentro de los segundos 10, se cancela la respuesta diferida. Durante un traslado masivo, la cola también se detiene. Las respuestas ya enviadas no serán recuperadas.
- El artículo de otro TYPE no recibe precio. Si MassMove está habilitado, el siguiente envío espera a que se procese la solicitud de precio; una solicitud desconocida o inapropiada detiene la cola para evitar mezclar elementos.
- AllPrice() borra los precios pendientes y desactiva el modo. TerminateAll(), abandonar, morir o cambiar de tarjeta también restablece el precio automático. Este comando no cambia los precios de los productos ya listados.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Permite el ingreso automático de precios después de colocar un artículo en el inventario de su proveedor. El equipo no transporta artículos por sí mismo. Primero active el modo, luego arrastre el elemento. El precio se envía sólo después de la correspondiente solicitud del servidor. El segundo parámetro filtra el TYPE del artículo. En esta etapa se llama `AllPrice`. Formas: UO.AllPrice(), UO.AllPrice(price), UO.AllPrice(price,type). En el chat con el prefijo estándar: ,allprice 125 0x0EED. Para la clave, utilice Basic Command. El modo se aplica a transferencias posteriores hasta que se desactiva. Una solicitud de precio que ya estaba pendiente antes de la inclusión/transferencia no se completa automáticamente. No responde a las solicitudes de cambio de nombre de proveedor/tienda. Requiere que el contenedor pertenezca a otro personaje conocido por el cliente/NPC. El servidor controla el derecho de gestión del vendedor y la aceptabilidad del precio. La mochila normal del personaje, el cofre en el suelo y la tierra no reciben un precio automático. Para un proveedor estándar, la solicitud de precio cliloc 1043303 se reconoce independientemente del idioma del cliente. También se admiten mensajes de texto del sistema que comienzan con Type in a price, Enter a price, Enter the price, Ingresar precio o Ingresar precio. Se deja una invitación desconocida para respuesta manual. Se admiten solicitudes de servidor ASCII y Unicode. Si la invitación no ha llegado en segundos 10, se cancela la respuesta retrasada. Durante un traslado masivo, la cola también se detiene. Las respuestas ya enviadas no serán recuperadas. Otro artículo TYPE no recibe precio. Si MassMove está habilitado, el siguiente envío espera a que se procese la solicitud de precio; una solicitud desconocida o inapropiada detiene la cola para evitar mezclar elementos. AllPrice() borra los precios pendientes y desactiva el modo. TerminateAll(), abandonar, morir o cambiar de tarjeta también restablece el precio automático. Este comando no cambia los precios de los productos ya listados.

```csharp
case "allprice":
                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,
                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);
                    break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. AllPrice

El método `AllPrice` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void AllPrice(int price, int type)
            => Invoke(() => _manager.VendorPricer.Configure(price, type));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `AllPrice`.

Resultado del comando externo: Unit: sin valor. Activate AllPrice informa encendido. La línea sent price informa la respuesta enviada, no la aceptación del precio confirmada por el servidor.


## Ejemplos

### Un precio para artículos posteriores de cualquier tipo.

```vb
# Un precio para artículos posteriores de cualquier tipo.
#
# Permite el ingreso automático de precios después de colocar un artículo en el inventario de su
# proveedor. El equipo no transporta artículos por sí mismo. Primero active el modo, luego
# arrastre el elemento. El precio se envía sólo después de la correspondiente solicitud del
# servidor. El segundo parámetro filtra el TYPE del artículo.
#
# Unit: sin valor. Activate AllPrice informa encendido. La línea sent price informa la respuesta
# enviada, no la aceptación del precio confirmada por el servidor.

# price=125 - el precio de cada item en su totalidad. Falta type: cualquier tipo es adecuado.
# Después del lanzamiento, agregue manualmente el artículo al inventario de su proveedor. El
# cliente responderá a una solicitud de precio con 125. Cada artículo posterior recibe el mismo
# precio hasta que se apaga.
# Print sólo se parece a la acción; Este procedimiento en sí no transfiere nada.

SUB PriceNewGoods()
    UO.AllPrice(125)
    UO.Print('Drop goods into your vendor inventory')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- price=125 - el precio de cada item en su totalidad. Falta type: cualquier tipo es adecuado.
- Después del lanzamiento, agregue manualmente el artículo al inventario de su proveedor. El cliente responderá a una solicitud de precio con 125. Cada artículo posterior recibe el mismo precio hasta que se apaga.
- Print sólo se parece a la acción; Este procedimiento en sí no transfiere nada.

### Precio automático solo para un tipo determinado

```vb
# Precio automático solo para un tipo determinado
#
# Permite el ingreso automático de precios después de colocar un artículo en el inventario de su
# proveedor. El equipo no transporta artículos por sí mismo. Primero active el modo, luego
# arrastre el elemento. El precio se envía sólo después de la correspondiente solicitud del
# servidor. El segundo parámetro filtra el TYPE del artículo.
#
# Unit: sin valor. Activate AllPrice informa encendido. La línea sent price informa la respuesta
# enviada, no la aceptación del precio confirmada por el servidor.

# salePrice se transmite como price=250. itemType se transmite como type=0x0F7A, no como serial
# de un producto independiente.
# El precio 250 se refiere a toda la pila expuesta. El comando no multiplica el precio por el
# número de unidades que contiene.
# Otros tipos se quedan sin respuesta automática. Para ellos, ingrese el precio manualmente o
# incluya AllPrice con un filtro diferente.

SUB PriceOnlyOneType()
    VAR itemType = '0x0F7A'
    VAR salePrice = 250
    UO.AllPrice(salePrice, itemType)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- salePrice se transmite como price=250. itemType se transmite como type=0x0F7A, no como serial de un producto independiente.
- El precio 250 se refiere a toda la pila expuesta. El comando no multiplica el precio por el número de unidades que contiene.
- Otros tipos se quedan sin respuesta automática. Para ellos, ingrese el precio manualmente o incluya AllPrice con un filtro diferente.

### Mostrar artículos explícitamente de forma gratuita

```vb
# Mostrar artículos explícitamente de forma gratuita
#
# Permite el ingreso automático de precios después de colocar un artículo en el inventario de su
# proveedor. El equipo no transporta artículos por sí mismo. Primero active el modo, luego
# arrastre el elemento. El precio se envía sólo después de la correspondiente solicitud del
# servidor. El segundo parámetro filtra el TYPE del artículo.
#
# Unit: sin valor. Activate AllPrice informa encendido. La línea sent price informa la respuesta
# enviada, no la aceptación del precio confirmada por el servidor.

# price=0: envía la cadena 0 al servidor como precio. Esto no es cancelar el diálogo ni
# cerrarlo.
# type=0x0F7A limita el precio gratuito a este tipo. El comportamiento de la venta gratuita
# depende de las reglas del servidor.

SUB FreeGoods()
    UO.AllPrice(0, '0x0F7A')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- price=0: envía la cadena 0 al servidor como precio. Esto no es cancelar el diálogo ni cerrarlo.
- type=0x0F7A limita el precio gratuito a este tipo. El comportamiento de la venta gratuita depende de las reglas del servidor.

### Desactivar precios automáticos

```vb
# Desactivar precios automáticos
#
# Permite el ingreso automático de precios después de colocar un artículo en el inventario de su
# proveedor. El equipo no transporta artículos por sí mismo. Primero active el modo, luego
# arrastre el elemento. El precio se envía sólo después de la correspondiente solicitud del
# servidor. El segundo parámetro filtra el TYPE del artículo.
#
# Unit: sin valor. Activate AllPrice informa encendido. La línea sent price informa la respuesta
# enviada, no la aceptación del precio confirmada por el servidor.

# Sin argumentos: se desactiva el modo y se eliminan las respuestas pendientes.
# El precio ya fijado por el servidor no cambia. El usuario rellena él mismo la siguiente
# solicitud de precio.

SUB StopPricing()
    UO.AllPrice()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sin argumentos: se desactiva el modo y se eliminan las respuestas pendientes.
- El precio ya fijado por el servidor no cambia. El usuario rellena él mismo la siguiente solicitud de precio.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-AllPrice) · [en](API-UO-AllPrice-en) · [uk](API-UO-AllPrice-uk) · [de](API-UO-AllPrice-de) · [fr](API-UO-AllPrice-fr) · [it](API-UO-AllPrice-it) · [es](API-UO-AllPrice-es) · [zh-tw](API-UO-AllPrice-zh-tw) · [ja](API-UO-AllPrice-ja) · [ko](API-UO-AllPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
