# UO.MakeFakeItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Crea o modifica solo un elemento de cliente local.

## Sintaxis exacta

```text
UO.MakeFakeItem(type:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any, y:Any) -> Unit
```

## Parámetros

- `type` — Obligatorio graphic 1..65535; type sin nombre a través de ResolveType: esta rama legacy usa Arg/Integer.
- `serial` — Artículo opcional serial. 0 (predeterminado) asigna un ID gratuito del rango local alrededor de 0x7FFEFFFF; un item explícito serial puede coincidir con un elemento ya cargado y cambiar su modelo local.
- `count` — Cantidad opcional, por defecto 1. El no positivo pasa a ser 1; máximo 65535.
- `color` — Opcional hue, predeterminado 0; limitado a 0..65535.
- `x` — Coordenadas mundiales opcionales, por defecto self; los negativos usan self, luego se limitan a 0..65535. Z es siempre el Player.Z actual.
- `y` — Coordenadas mundiales opcionales, por defecto self; los negativos usan self, luego se limitan a 0..65535. Z es siempre el Player.Z actual.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- CreateFakeItem requiere Player y graphic/item serial válidos. GetOrCreateItem devuelve el modelo local; si está en un contenedor, elimina la conexión. Asigna ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false y IsMulti=false.
- El comando Legacy descarta el serial devuelto. Cuando 0 muestra un mensaje de error. El servidor no crea el artículo: la acción no proporciona un artículo real, botín ni derechos de transferencia. Por ejemplo, deje serial=0.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Crea o modifica solo un elemento de cliente local.

CreateFakeItem requiere Player y graphic/item serial válidos. GetOrCreateItem devuelve el modelo local; si está en un contenedor, elimina la conexión. Asigna ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false y IsMulti=false.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. CreateFakeItem

CreateFakeItem requiere Player y graphic/item serial válidos. GetOrCreateItem devuelve el modelo local; si está en un contenedor, elimina la conexión. Asigna ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false y IsMulti=false.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CreateFakeItem`.

El comando Legacy descarta el serial devuelto. Cuando 0 muestra un mensaje de error. El servidor no crea el artículo: la acción no proporciona un artículo real, botín ni derechos de transferencia. Por ejemplo, deje serial=0.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Crea o modifica solo un elemento de cliente local.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Crea o modifica solo un elemento de cliente local.

    # Crea o modifica solo un elemento de cliente local.
    UO.MakeFakeItem(0x0E21)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Crea o modifica solo un elemento de cliente local.

### Opción explícita

```vb
# Opción explícita
#
# Crea o modifica solo un elemento de cliente local.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # CreateFakeItem requiere Player y graphic/item serial válidos. Vuelve GetOrCreateItem
    # modelo local; si está en un contenedor, elimina la conexión. Asigna ground container 0xFFFFFFFF,
    # graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false y
    # IsMulti=false.

    # CreateFakeItem requiere Player y graphic/item serial válidos. GetOrCreateItem devuelve el modelo local; si está en un contenedor, elimina la conexión. Asigna ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false y IsMulti=false.
    UO.MakeFakeItem(0x0E21, 0, 5, 0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- CreateFakeItem requiere Player y graphic/item serial válidos. GetOrCreateItem devuelve el modelo local; si está en un contenedor, elimina la conexión. Asigna ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false y IsMulti=false.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Crea o modifica solo un elemento de cliente local.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # El comando Legacy descarta el serial devuelto. Cuando 0 muestra un mensaje de error. Servidor
    # El artículo no crea: la acción no proporciona un artículo real, botín o derechos de porte. Para
    # Por ejemplo, deje serial=0.

    # El comando Legacy descarta el serial devuelto. Cuando 0 muestra un mensaje de error. El servidor no crea el artículo: la acción no proporciona un artículo real, botín ni derechos de transferencia. Por ejemplo, deje serial=0.
    UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El comando Legacy descarta el serial devuelto. Cuando 0 muestra un mensaje de error. El servidor no crea el artículo: la acción no proporciona un artículo real, botín ni derechos de transferencia. Por ejemplo, deje serial=0.

---

[ru](API-UO-MakeFakeItem) · [en](API-UO-MakeFakeItem-en) · [uk](API-UO-MakeFakeItem-uk) · [de](API-UO-MakeFakeItem-de) · [fr](API-UO-MakeFakeItem-fr) · [it](API-UO-MakeFakeItem-it) · [es](API-UO-MakeFakeItem-es) · [zh-tw](API-UO-MakeFakeItem-zh-tw) · [ja](API-UO-MakeFakeItem-ja) · [ko](API-UO-MakeFakeItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
