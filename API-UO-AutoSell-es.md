# UO.AutoSell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Crea, actualiza o elimina una regla de venta automática en la lista principal Default del perfil actual Bad Newbie. El comando configura el procesamiento futuro de la oferta del vendedor NPC; ella misma no pronuncia buy/sell, no abre la tienda y no confirma la transacción. Procedimiento completo: [listados de tiendas](Shop-Lists).

## Sintaxis exacta

```text
UO.AutoSell(ItemType:Any, ItemColor:Any, Quantity:Any) -> Unit
```

## Parámetros

- `ItemType` — Graphic producto 0..65535: por ejemplo 0x0F7A - Black Pearl, 0x0F51 - daga. Este no es un proveedor/artículo serial ni un personaje body. Se rechaza un número negativo o un número mayor que 65535. Aquí 0xFFFF es un graphic específico, no una máscara de todos los productos.
- `ItemColor` — Hue del producto: número negativo o 0xFFFF - cualquiera; 0: solo artículos sin pintar. Para hue exacto utilice 0..65534. No utilice colores fuera de este rango: un valor positivo se convierte a ushort. Requerido.
- `Quantity` — La cantidad de UNIDADES de productos por oferta de tienda recibida, no la cantidad de pilas ni el saldo deseado en la mochila. Lo positivo se limita a 65535. 0/negative elimina la regla de coincidencia type+color de Default; no es "toda la cantidad". Requerido.

## Devuelve

Unit: sin valor. Llamar como línea separada, sin VAR result = y sin IF. El final de la llamada significa el final de la configuración, no una transacción exitosa. Si no hay ningún perfil o graphic no válido, la regla no se crea; No hay resultado numérico del error. Verifique la transacción real según el contenido de la mochila, el oro y la respuesta del servidor.

## Comportamiento

- Todos los argumentos 3 son obligatorios. Esta es una configuración de reglas, no una función de espera.
- La clave de la regla es graphic y la máscara hue en Default. La llamada repetida reemplaza la cantidad y otros campos de esta regla; no añade otro límite además del anterior. Sin precio/nombre, se eliminan las restricciones anteriores en estos campos.
- Regla nueva/actualizada Enabled=true. El cambio general de compra/venta se establece en función de la presencia de reglas y el perfil se guarda. La lista Default deshabilitada en sí no se activa automáticamente: tanto el modo general como la lista deben estar habilitados en la configuración. Otras listas con nombres no se modifican.
- El procesamiento comienza cuando llega una lista de mercancías. El límite se gasta en total en las filas que coinciden con una regla. Para cada posición, se utiliza la primera regla habilitada coincidente. La reapertura de la tienda ofrece una nueva oferta y un nuevo límite mientras la regla esté activa.
- Funciona en Full con Bad Newbie; en Classic esta automatización está deshabilitada. No sustituya el nombre NPC o el nombre de la lista guardada en los parámetros. [AutoBuyEx](API-UO-AutoBuyEx-es) agrega filtros de precio/nombre al comprar; [ClearShopList](API-UO-ClearShopList-es) restablece ambas automatizaciones por completo.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteClientApiCompatibility

Lee argumentos posicionales y los pasa a SetAutoBuyRule o SetAutoSellRule.

El script devuelve Unit; el habla y la anticipación no se evocan.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetAutoShopRule

Encuentra la regla coincidente Default, la actualiza/elimina y guarda el perfil.

La cantidad <=0 elimina, >0 incluye la regla.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetAutoShopRule`.

#### 3. SelectVendorItems

Posteriormente compara las cadenas recibidas de NPC con las reglas habilitadas con el límite total por regla.

Selecciona serial y cantidad a solicitar; el resultado de la transacción lo determina el servidor.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BackNewbieAutomationManager.cs`; функция `SelectVendorItems`.

La configuración y la transacción posterior son etapas diferentes. El siguiente script no espera el resultado ficticio Buy/Sell.


## Ejemplos

### Permitir la venta de una daga.

```vb
SUB Main()
    # Verifique el producto antes de encenderlo: la regla se guarda en el perfil.
    UO.AutoSell(0x0F51, -1, 1)
    # Ahora abra Sell de NPC, quien está comprando este artículo.
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x0F51 - Daga graphic, cualquier hue, 1 - una por oferta. El equipo no selecciona un serial específico y no prueba la utilidad/valor del artículo. Seleccione el type/color exacto de su artículo.

### Vende solo batas de cierto color.

```vb
SUB Main()
    # Batas Graphic, exactas hue 0x0044, hasta unidades 5 por oferta.
    UO.AutoSell(0x1F03, 0x0044, 5)
    # Abra Sell; la bata de otro hue no se ajusta a esta regla.
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x1F03 es un ejemplo de bata estándar graphic, 0x0044 es un ejemplo de hue. Reemplace ambos con su producto. 5 - unidades, no precio; No se aceptan los parámetros de precio mínimo y nombre Sell/AutoSell. El servidor debe incluir el artículo en la oferta de venta.

### Desactiva dos tipos de ventas antes de ir a NPC

```vb
SUB RemoveSaleRule(itemType, hue)
    # Un recuento de cero elimina exactamente la regla de coincidencia.
    UO.AutoSell(itemType, hue, 0)
END SUB

SUB Main()
    RemoveSaleRule(0x0F51, -1)     # Dagas de cualquier hue.
    RemoveSaleRule(0x1F03, 0x0044) # Sólo el color especificado de la bata.
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El nombre del procedimiento es arbitrario; itemType y hue son sus parámetros. Se conservan otras reglas, compras y listas de nombres personalizados. Si otra lista habilitada también vende estos artículos, desactive la regla correspondiente a través de la configuración.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-AutoSell) · [en](API-UO-AutoSell-en) · [uk](API-UO-AutoSell-uk) · [de](API-UO-AutoSell-de) · [fr](API-UO-AutoSell-fr) · [it](API-UO-AutoSell-it) · [es](API-UO-AutoSell-es) · [zh-tw](API-UO-AutoSell-zh-tw) · [ja](API-UO-AutoSell-ja) · [ko](API-UO-AutoSell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
