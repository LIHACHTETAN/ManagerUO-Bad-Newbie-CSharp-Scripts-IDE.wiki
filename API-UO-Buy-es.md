# UO.Buy

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Crea, actualiza o elimina una regla de compra automática en la lista principal Default del perfil actual Bad Newbie. El comando configura el procesamiento futuro de la oferta del vendedor NPC; ella misma no pronuncia buy/sell, no abre la tienda y no confirma la transacción. Procedimiento completo: [listados de tiendas](Shop-Lists).

## Sintaxis exacta

```text
UO.Buy(type:Any) -> Unit
UO.Buy(type:Any, color:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any, name:Any) -> Unit
```

## Parámetros

- `type` — Graphic producto 0..65535: por ejemplo 0x0F7A - Black Pearl, 0x0F51 - daga. Este no es un proveedor/artículo serial ni un personaje body. Se rechaza un número negativo o un número mayor que 65535. Aquí 0xFFFF es un graphic específico, no una máscara de todos los productos.
- `color` — Hue del producto: número negativo o 0xFFFF - cualquiera; 0: solo artículos sin pintar. Para hue exacto utilice 0..65534. No utilice colores fuera de este rango: un valor positivo se convierte a ushort. Predeterminado -1.
- `quantity` — La cantidad de UNIDADES de productos por oferta de tienda recibida, no la cantidad de pilas ni el saldo deseado en la mochila. Lo positivo se limita a 65535. 0/negative elimina la regla de coincidencia type+color de Default; no es "toda la cantidad". Predeterminado 1.
- `maxPrice` — Precio máximo de UNA unidad, no de toda la transacción. 0/negativo: sin precio máximo. Se permiten productos que sean más caros que el límite positivo. El precio no se negocia ni cambia en el servidor. El valor predeterminado es 0.
- `name` — Subcadena del nombre del PRODUCTO, sin distinguir entre mayúsculas y minúsculas; Se eliminan los espacios de los bordes, línea vacía: sin filtro. Este no es el nombre del vendedor ni el nombre del anuncio. Por ejemplo, "Black Pearl" verifica el texto de la posición de la tienda si el servidor envió exactamente ese nombre. El valor predeterminado es una cadena vacía.

## Devuelve

Unit: sin valor. Llamar como línea separada, sin VAR result = y sin IF. El final de la llamada significa el final de la configuración, no una transacción exitosa. Si no hay ningún perfil o graphic no válido, la regla no se crea; No hay resultado numérico del error. Verifique la transacción real según el contenido de la mochila, el oro y la respuesta del servidor.

## Comportamiento

- Buy acepta argumentos de 1 a 5; Falta de la derecha color=-1, quantity=1, maxPrice=0, name="".
- La clave de la regla es graphic y la máscara hue en Default. La llamada repetida reemplaza la cantidad y otros campos de esta regla; no añade otro límite además del anterior. Sin precio/nombre, se eliminan las restricciones anteriores en estos campos.
- Regla nueva/actualizada Enabled=true. El cambio general de compra/venta se establece en función de la presencia de reglas y el perfil se guarda. La lista Default deshabilitada en sí no se activa automáticamente: tanto el modo general como la lista deben estar habilitados en la configuración. Otras listas con nombres no se modifican.
- El procesamiento comienza cuando llega una lista de mercancías. El límite se gasta en total en las filas que coinciden con una regla. Para cada posición, se utiliza la primera regla habilitada coincidente. La reapertura de la tienda ofrece una nueva oferta y un nuevo límite mientras la regla esté activa.
- Funciona en Full con Bad Newbie; en Classic esta automatización está deshabilitada. No sustituya el nombre NPC o el nombre de la lista guardada en los parámetros. [AutoBuyEx](API-UO-AutoBuyEx-es) agrega filtros de precio/nombre al comprar; [ClearShopList](API-UO-ClearShopList-es) restablece ambas automatizaciones por completo.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteLegacyManualAlias

Lee argumentos posicionales y los pasa a SetAutoBuyRule o SetAutoSellRule.

El script devuelve Unit; el habla y la anticipación no se evocan.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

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

### Preparar la compra de una unidad de reactivo.

```vb
SUB Main()
    # Estándar type Black Pearl; el equipo mantiene la regla.
    UO.Buy(0x0F7A)
    # Ahora vaya a NPC y abra Buy a través de su menú/voz.
    # Completar el script no elimina la regla del perfil.
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Reactivo 0x0F7A - graphic, no ID NPC. Cantidad - 1; color - cualquiera. No se especifica ningún precio máximo en este formulario. El script en sí no dice nada y no abre la tienda. La regla continúa aplicándose para oraciones posteriores hasta que la cambie o la desactive.

### Configurar un suministro de reactivos para una oferta de tienda

```vb
SUB Main()
    # Exacto hue 0, límite de unidades 20 en total para líneas adecuadas.
    UO.Buy(0x0F7A, 0, 20, 5, "Black Pearl")
    # Para operar, abra Buy; Luego revisa el oro y la mochila.
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 20: máximo en una respuesta de la tienda, y no "traer la cantidad a 20". 5 es el precio por unidad, "Black Pearl" es una subcadena del nombre del producto. Si el servidor llama al reactivo de manera diferente, cambie el filtro o pase "". La falta de bienes, dinero y reglas del servidor determinan el resultado.

### Eliminar reglas seleccionadas sin restablecer las listas restantes

```vb
SUB DisableReagentRule(itemType)
    # 0: elimina la regla de este type con una máscara de cualquier hue.
    UO.Buy(itemType, -1, 0)
END SUB

SUB Main()
    DisableReagentRule(0x0F7A) # Black Pearl.
    DisableReagentRule(0x0F84) # Garlic.
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El asistente acepta graphic. Sólo se eliminan las reglas Default con AnyHue; se mantienen las reglas individuales hue=0. Esto no cancela una oferta ya enviada al servidor. Para eliminar un color exacto, pase el mismo hue con el que creó la regla.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-Buy) · [en](API-UO-Buy-en) · [uk](API-UO-Buy-uk) · [de](API-UO-Buy-de) · [fr](API-UO-Buy-fr) · [it](API-UO-Buy-it) · [es](API-UO-Buy-es) · [zh-tw](API-UO-Buy-zh-tw) · [ja](API-UO-Buy-ja) · [ko](API-UO-Buy-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
