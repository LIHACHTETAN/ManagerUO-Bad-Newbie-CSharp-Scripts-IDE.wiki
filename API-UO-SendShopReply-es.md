# UO.SendShopReply

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Trading](UO-Topic-shops-vendors)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Envía una selección a la última oferta activa del NPC. La oferta determina si se compra al NPC o se le vende.

## Sintaxis exacta

```text
UO.SendShopReply(reply:Any) -> Unit
```

## Parámetros

- `reply` — String "serial:quantity"; separar entradas con |, ; o coma; = puede sustituir :. Serial es el ID de entrada de GetShopList, decimal o 0x, no tipo ni vendedor. Quantity: entero positivo de unidades, no pilas; omitido significa 1. "accept" sin distinguir mayúsculas o "1" confirma el borrador; cadena vacía cancela con respuesta vacía.

## Devuelve

Unit: no devuelve valor, Boolean, total ni confirmación de compra. El servidor decide; compruebe después objetos, oro o mensajes.

## Comportamiento

- Abra primero la compra o venta con el NPC deseado y espere su oferta. No busca vendedores, abre comercio, fija precios de un vendedor propio ni mueve objetos entre cofres. No hay argumento ID de vendedor: se usa la última oferta.
- El gestor conserva oferta y borrador en la sesión sin gráficos; reabrir restaura la ventana. Cerrar la tienda, responder, cierre del servidor o desconexión elimina la oferta. La compra/venta automática Bad Newbie puede atenderla antes del script.
- Leer no envía paquetes. Es una instantánea recibida, no garantía de stock. Amount cuenta unidades; GetArrayLength(rows), entradas. SendShopReply no recibe precios.
- La lista explícita sustituye el borrador. ID repetidos suman cantidades hasta la cantidad total ofrecida. ID desconocido o cantidad inválida/no positiva rechaza toda la respuesta sin enviar y conserva la oferta. Sin oferta, SendShopReply informa un error. "0" no cancela: use "".

### Funciones internas: de la llamada al resultado

SessionShops valida listas/precios completos y guarda la oferta. El bridge trabaja en el hilo de sesión. GetItems forma filas, ParseSelection valida, Reply envía compra 0x3B o venta 0x9F y cierra. ShopGump conserva selección y desplazamiento al separarse. El cierre del servidor no provoca otra respuesta.

#### 1. SendShopReply

Abra primero la compra o venta con el NPC deseado y espere su oferta. No busca vendedores, abre comercio, fija precios de un vendedor propio ni mueve objetos entre cofres. No hay argumento ID de vendedor: se usa la última oferta.

String "serial:quantity"; separar entradas con |, ; o coma; = puede sustituir :. Serial es el ID de entrada de GetShopList, decimal o 0x, no tipo ni vendedor. Quantity: entero positivo de unidades, no pilas; omitido significa 1. "accept" sin distinguir mayúsculas o "1" confirma el borrador; cadena vacía cancela con respuesta vacía.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SendShopReply`.

#### 2. SessionShop.ParseSelection/Reply

La lista explícita sustituye el borrador. ID repetidos suman cantidades hasta la cantidad total ofrecida. ID desconocido o cantidad inválida/no positiva rechaza toda la respuesta sin enviar y conserva la oferta. Sin oferta, SendShopReply informa un error. "0" no cancela: use "".

El gestor conserva oferta y borrador en la sesión sin gráficos; reabrir restaura la ventana. Cerrar la tienda, responder, cierre del servidor o desconexión elimina la oferta. La compra/venta automática Bad Newbie puede atenderla antes del script.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/SessionShops.cs`; función `SessionShop.ParseSelection/Reply`.

Unit: no devuelve valor, Boolean, total ni confirmación de compra. El servidor decide; compruebe después objetos, oro o mensajes.


## Ejemplos

### Elegir hasta tres unidades

```vb
# Elegir hasta tres unidades
#
# Envía una selección a la última oferta activa del NPC. La oferta determina si se compra al NPC
# o se le vende.
#
# Unit: no devuelve valor, Boolean, total ni confirmación de compra. El servidor decide;
# compruebe después objetos, oro o mensajes.

SUB Main()
    # Hasta 3 unidades de la primera entrada real. Compra en oferta de compra y vende en oferta de
    # venta: compruebe el sentido.

    VAR rows = UO.GetShopList()
    IF GetArrayLength(rows) = 0 THEN
        RETURN
    END IF
    VAR amount = CInt(GetWord(rows[0], 3, "|"))
    IF amount > 3 THEN
        amount = 3
    END IF
    IF amount > 0 THEN
        UO.SendShopReply(GetWord(rows[0], 0, "|") + ":" + CStr(amount))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Hasta 3 unidades de la primera entrada real. Compra en oferta de compra y vende en oferta de venta: compruebe el sentido.

### Seleccionar dentro del presupuesto

```vb
# Seleccionar dentro del presupuesto
#
# Envía una selección a la última oferta activa del NPC. La oferta determina si se compra al NPC
# o se le vende.
#
# Unit: no devuelve valor, Boolean, total ni confirmación de compra. El servidor decide;
# compruebe después objetos, oro o mensajes.

SUB Main()
    # Solo COMPRA: presupuesto 30, tipo 0x0E21. Una unidad por entrada coincidente si el precio es
    # positivo y cabe en el saldo; | une una respuesta.

    VAR budget = 30
    VAR reply = ""
    VAR rows = UO.GetShopList()
    FOR VAR i = 0 TO GetArrayLength(rows) - 1
        VAR row = rows[i]
        IF GetWord(row, 1, "|") = "0x0E21" THEN
            VAR price = CDbl(GetWord(row, 4, "|"))
            VAR amount = CInt(GetWord(row, 3, "|"))
            IF price > 0 AND price <= budget AND amount > 0 THEN
                IF reply <> "" THEN
                    reply = reply + "|"
                END IF
                reply = reply + GetWord(row, 0, "|") + ":1"
                budget = budget - price
            END IF
        END IF
    NEXT
    IF reply <> "" THEN
        UO.SendShopReply(reply)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Solo COMPRA: presupuesto 30, tipo 0x0E21. Una unidad por entrada coincidente si el precio es positivo y cabe en el saldo; | une una respuesta.

### Confirmar el borrador

```vb
# Confirmar el borrador
#
# Envía una selección a la última oferta activa del NPC. La oferta determina si se compra al NPC
# o se le vende.
#
# Unit: no devuelve valor, Boolean, total ni confirmación de compra. El servidor decide;
# compruebe después objetos, oro o mensajes.

SUB Main()
    # Seleccione cantidades en la tienda primero. "accept" confirma el borrador conservado sin
    # gráficos. Sin selección envía vacío; "1" es un alias de confirmación.

    UO.SendShopReply("accept")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Seleccione cantidades en la tienda primero. "accept" confirma el borrador conservado sin gráficos. Sin selección envía vacío; "1" es un alias de confirmación.

### Cancelar la oferta

```vb
# Cancelar la oferta
#
# Envía una selección a la última oferta activa del NPC. La oferta determina si se compra al NPC
# o se le vende.
#
# Unit: no devuelve valor, Boolean, total ni confirmación de compra. El servidor decide;
# compruebe después objetos, oro o mensajes.

SUB Main()
    # La cadena vacía envía respuesta vacía y cierra. GetShopList no distingue oferta vacía de
    # ausente.

    IF GetArrayLength(UO.GetShopList()) > 0 THEN
        UO.SendShopReply("")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La cadena vacía envía respuesta vacía y cierra. GetShopList no distingue oferta vacía de ausente.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](API-Catalog-Shops)

[Русский](API-UO-SendShopReply) · [English](API-UO-SendShopReply-en) · [Українська](API-UO-SendShopReply-uk) · [Deutsch](API-UO-SendShopReply-de) · [Français](API-UO-SendShopReply-fr) · [Italiano](API-UO-SendShopReply-it) · [Español](API-UO-SendShopReply-es) · [繁體中文](API-UO-SendShopReply-zh-tw) · [日本語](API-UO-SendShopReply-ja) · [한국어](API-UO-SendShopReply-ko)
