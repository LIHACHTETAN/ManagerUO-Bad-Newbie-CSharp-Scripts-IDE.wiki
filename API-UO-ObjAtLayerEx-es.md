# UO.ObjAtLayerEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee un elemento/contenedor en la capa especificada para el carácter cargado especificado.

## Sintaxis exacta

```text
UO.ObjAtLayerEx(LayerType:Any, PlayerID:Any) -> Integer
```

## Parámetros

- `LayerType` — Número de capa numérica 1..29. Acepta un número entero o una cadena numérica, como 26 o "0x1A". Los nombres de cadena Rhand/ShopBuyRestock y las constantes de capa bare no se convierten a números aquí. Utilice un número.
- `PlayerID` — Carácter Serial/mobile, un número, una cadena hex o un nombre de objeto que se puede resolver, como "self"/"lasttarget". Graphic/type del artículo o ID del contenedor en sí no son adecuados.

## Devuelve

Integer: serial del artículo/contenedor en la capa o 0 cuando la capa está vacía/desconocida, el número no es válido o no hay ningún Mobile cargado. Este no es Boolean ni el número de capa.

## Comportamiento

- La lectura es local, sin target, compra, apertura de contenedor y solicitud de red.
- Se comprueba el rango 1..29. La conversión de un parámetro de cadena inadecuado puede provocar un error; No se debe pasar un nombre de capa arbitrario en lugar de un número.
- Para su propio personaje con un nombre de capa de cadena, hay disponible un UO.ObjAtLayer separado. No confunda layer con world Z, el índice estático o coordenada gump.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteClientApiCompatibility

Mediante local Arg se resuelve PlayerID y numérico LayerType.

Este es un conversor de números general/serial, no ConvertLayer.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ObjAtLayerEx

En la transmisión del juego, verifica la capa 1..29 y busca Mobile por ID. FindItemByLayer lee la ranura de este mobile.

Devuelve serial de la ranura; de lo contrario, 0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ObjAtLayerEx`.

Los ejemplos muestran diferentes capas de almacenamiento y el manejo seguro de un resultado faltante.


## Ejemplos

### Reciba un contenedor de tienda y enumere artículos

```vb
SUB Main()
    # ShopBuyRestock: vendor layer 26 (0x1A). Él mismo no compra nada.
    # lasttarget debe contener ID del vendedor NPC seleccionado.
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF

    # Se transmite un número numérico a ObjAtLayerEx, no la cadena ShopBuyRestock.
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("ShopBuyRestock container is not loaded")
        RETURN
    END IF
    UO.Print("Shop container ID: " + CStr(shop))

    # Sólo contenido cargado directamente. Anidar no tiene ningún costo.
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        UO.Print(UO.GetName(item) + " | ID: " + CStr(item))
        UO.Print("Graphic: " + CStr(UO.GetType(item)))
        i = i + 1
    WEND
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- LayerType=26; PlayerID=vendor; Contenedor shop - serial. Para GetContent, se transmite shop, no el número de capa.
- La matriz está indexada desde 0 hasta la longitud menos 1. Cada elemento es serial. Una matriz vacía significa que no hay elementos inmediatos cargados; la compra no se cumple.

### Seleccione los productos del graphic deseado y cuente las unidades.

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("Shop layer is not loaded")
        RETURN
    END IF
    # Tela de demostración graphic. Sustituya el graphic/type requerido.
    VAR wantedType = 0x1766
    VAR stacks = 0
    VAR units = 0
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        IF UO.GetType(item) = wantedType THEN
            stacks = stacks + 1
            # GetQuantity lee el número de unidades en una pila particular.
            units = units + UO.GetQuantity(item)
        END IF
        i = i + 1
    WEND
    UO.Print("Stacks: " + CStr(stacks) + " | Units: " + CStr(units))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- wantedType es graphic y item es ID de un artículo separado. stacks cuenta registros/pilas; units suma la cantidad en ellos.
- Esta es una lectura de la cantidad ya recibida, no del saldo garantizado por una compra futura. No hay ningún precio especificado aquí.

### Compare tres capas de tiendas mediante el procedimiento completo

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    # Cada capa se lee por separado. Los nombres a continuación son firmas, los números son parámetros API.
    ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk")
    ShowVendorLayer(vendor, 27, "ShopBuy / NRstk")
    ShowVendorLayer(vendor, 28, "ShopSell / Sell")
END SUB

SUB ShowVendorLayer(vendor, layerNumber, caption)
    VAR container = UO.ObjAtLayerEx(layerNumber, vendor)
    IF container = 0 THEN
        UO.Print(caption + ": not loaded")
        RETURN
    END IF
    VAR items = UO.GetContent(container)
    UO.Print(caption + " | Container ID: " + CStr(container))
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ShowVendorLayer se declara en su totalidad. vendor - ID NPC, layerNumber - 26/27/28, caption - solo firma.
- Es posible que el cliente desconozca los contenedores. 0 se marca antes que GetContent: un GetContent(0) explícito significaría solicitar elementos en el terreno, lo cual no es necesario aquí.

---

[ru](API-UO-ObjAtLayerEx) · [en](API-UO-ObjAtLayerEx-en) · [uk](API-UO-ObjAtLayerEx-uk) · [de](API-UO-ObjAtLayerEx-de) · [fr](API-UO-ObjAtLayerEx-fr) · [it](API-UO-ObjAtLayerEx-it) · [es](API-UO-ObjAtLayerEx-es) · [zh-tw](API-UO-ObjAtLayerEx-zh-tw) · [ja](API-UO-ObjAtLayerEx-ja) · [ko](API-UO-ObjAtLayerEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
