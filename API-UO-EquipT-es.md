# UO.EquipT

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Encuentra el elemento del graphic/type especificado en la mochila e intenta colocarlo en la capa de personaje especificada. Por ejemplo, te permite equipar una daga sin un serial guardado. El equipo no selecciona el cuerpo del personaje: 0x0190/0x0191 no son ejemplos adecuados de armas aquí.

## Nombres y números de capas

| Número | Nombres de cadenas válidos |
| ---: | --- |
| 0 | `Invalid` |
| 1 | `Rhand`, `RightHand`, `OneHanded` |
| 2 | `Lhand`, `LeftHand`, `TwoHanded` |
| 3 | `Shoes` |
| 4 | `Pants` |
| 5 | `Shirt` |
| 6 | `Hat`, `Helmet` |
| 7 | `Gloves` |
| 8 | `Ring` |
| 9 | `Talisman` |
| 10 | `Neck`, `Necklace` |
| 11 | `Hair` |
| 12 | `Waist` |
| 13 | `Torso` |
| 14 | `Brace`, `Bracelet` |
| 15 | `Face` |
| 16 | `Beard` |
| 17 | `Tunic` |
| 18 | `Ear`, `Earrings` |
| 19 | `Arms` |
| 20 | `Cloak` |
| 21 | `Bpack`, `Backpack`, `BackpackLayer` |
| 22 | `Robe` |
| 23 | `Skirt` |
| 24 | `Legs` |
| 25 | `Mount` |
| 26 | `Rstk`, `ShopBuyRestock` |
| 27 | `NRstk`, `ShopBuy` |
| 28 | `Sell`, `ShopSell` |
| 29 | `Bank` |

Un nombre reconocible no hace que la capa sea adecuada para usar cualquier artículo. Se rechaza Invalid (0); Las capas de cargador, banco, cabello y montura no son ranuras para armas normales. Para equipar el artículo, este debe tener los datos apropiados wearable/layer.

## Sintaxis exacta

```text
UO.EquipT(layer:Any, type:Any) -> Unit
UO.EquipT(layer:Integer, type:Integer) -> Integer
```

## Parámetros

- `layer` — Capa de equipo. Línea "Rhand" - mano derecha (1), "Lhand" - mano izquierda (2); un número numérico también es aceptable. Todos los nombres reconocidos se enumeran en la tabla de capas. La cadena "1" no reemplaza el número 1: un nombre de cadena desconocido provoca un error. Seleccione la capa real de la cosa en sí: el comando no cambia su ranura válida.
- `type` — Un objeto graphic, por ejemplo 0x0F51: una daga. Este no es el serial de una cosa específica ni el graphic del cuerpo mobile. Número o cadena numérica hex. No se especifica color: se busca cualquier hue; la búsqueda incluye recursivamente los subcontenedores cargados de la mochila. Las búsquedas aquí de -1/0xFFFF como wildcard son prácticamente inútiles para elegir armas: se tomará lo primero que no coincida con la capa.

## Devuelve

El resultado depende de los tipos de argumentos. Dos Integer exactos (por ejemplo, 1, 0x0F51) seleccionan el formulario Equipt y devuelven Integer 1/TRUE si el cliente aceptó la acción de equipar; de lo contrario, 0/FALSE. La cadena layer o type usa la forma general EquipT con el resultado Unit: sin valor, no asigne la llamada a una variable. La letra mayúscula del comando no cambia la forma. Ningún formulario espera la confirmación del servidor; Puedes consultar el artículo que ya estás usando a través de ObjAtLayer y GetType.

## Comportamiento

- Ambos argumentos son necesarios. Primero, FindType busca un artículo en la mochila y luego Equip comprueba su idoneidad. La búsqueda actualiza los resultados generales FindItem/FindCount/GetFoundItems. Si hay varias coincidencias, se selecciona el primer elemento adecuado para la búsqueda; no existe una elección separada por calidad, hue o nombre.
- El cliente verifica la bandera wearable, la capa real del objeto (1..29) y la capacidad de levantarlo. El artículo debe estar cargado. El servidor decide además si se permite su uso; una solicitud local aceptada no demuestra el éxito.
- Si no hay ningún artículo, el formulario Unit muestra el mensaje No item found; la forma numérica devuelve 0. Si necesita seleccionar un artículo específico por color/serial, use FindType y Equip por separado. [UO.Equip](API-UO-Equip-es) acepta ID del elemento encontrado.
- Mientras espera una respuesta, no inicie otra transferencia de artículo al mismo tiempo. Verifique los cambios de capa en lugar de repetir la acción sin cesar.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. EquipT

El formulario general convierte type, lo busca en backpack y convierte el nombre/número en layer.

La llamada finaliza con Unit; el resultado bridge.Equip no se pasa al script.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EquipT`.

#### 2. ExecuteLegacyManualAlias

El formulario Integer/Integer realiza la misma búsqueda y devuelve el resultado bridge.Equip.

Ningún artículo - 0; El serial encontrado no es en sí mismo el resultado de este comando.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 3. Equip

Comprueba wearable, capa de elementos, luego recoge y envía el equipo.

1 significa una acción local aceptada, no una respuesta confirmada del servidor.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Equip`.

A continuación se muestra la función personalizada completa con espera limitada. Este es un script de ejemplo, no un comando integrado independiente.


## Ejemplos

### Equipar daga por nombre de cadena de capa

```vb
SUB Main()
    IF UO.Connected() THEN
        # Rhand - capa 1. 0x0F51 - Daga graphic en la mochila.
        # El formato de cadena devuelve Unit: llamar como una línea separada.
        UO.EquipT("Rhand", 0x0F51)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La línea Rhand selecciona la capa de la derecha. La daga debe ser accesible en una mochila cargada. Cualquier color; el número de argumentos es siempre dos.

### Manejar el error del formulario de número

```vb
SUB Main()
    # Ambos argumentos Integer: el resultado 1/0 está disponible.
    VAR accepted = UO.Equipt(1, 0x0F51)
    IF accepted = FALSE THEN
        UO.Print("Dagger equip request was not accepted")
        RETURN
    END IF
    # El servidor puede enviar confirmación más tarde.
    WAIT(300)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        UO.AddObject("equipped_dagger", worn)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1 - capa, 0x0F51 - type. FALSE es equivalente a 0 únicamente en la forma numérica del resultado. 300 ms: espera breve para ver un ejemplo; la ausencia de una cosa después de que no prueba una falla definitiva del servidor.

### Función completa: póngase y espere el type deseado

```vb
FUNCTION EnsureDagger(timeoutMs)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        RETURN TRUE
    END IF
    IF NOT UO.Equipt(1, 0x0F51) THEN
        RETURN FALSE
    END IF
    VAR started = Now()
    WHILE Now() - started < timeoutMs
        WAIT(50)
        worn = UO.ObjAtLayer(1)
        IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
            RETURN TRUE
        END IF
    WEND
    RETURN FALSE
END FUNCTION

SUB Main()
    # timeoutMs=2000 establece la espera máxima en milisegundos. Verificar cada 50 ms no envía reequipamiento. TRUE de esta función personalizada significa que el cliente ya ve el type deseado en la capa; Este es un control más fuerte que la devolución de aceptación de la solicitud por parte de Equipt.
    IF UO.Connected() AndAlso NOT EnsureDagger(2000) THEN
        UO.Print("Dagger was not confirmed within the timeout")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- timeoutMs=2000 establece la espera máxima en milisegundos. Verificar cada 50 ms no envía reequipamiento. TRUE de esta función personalizada significa que el cliente ya ve el type deseado en la capa; Este es un control más fuerte que la devolución de aceptación de la solicitud por parte de Equipt.

---

[ru](API-UO-EquipT) · [en](API-UO-EquipT-en) · [uk](API-UO-EquipT-uk) · [de](API-UO-EquipT-de) · [fr](API-UO-EquipT-fr) · [it](API-UO-EquipT-it) · [es](API-UO-EquipT-es) · [zh-tw](API-UO-EquipT-zh-tw) · [ja](API-UO-EquipT-ja) · [ko](API-UO-EquipT-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
