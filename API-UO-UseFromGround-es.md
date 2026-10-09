# UO.UseFromGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Busca un objeto del graphic dado en el suelo/en el mundo e inmediatamente provoca su aplicación. Normalmente se utiliza para objetos cercanos, como abrir una mochila. Característica importante de este runtime: la búsqueda se basa en FindType y también puede encontrar mobile con body; Esta no es estrictamente una muestra de item-only. Para elementos con un radio explícito y una selección más cercana, utilice UseType(..., ground,...).

## Sintaxis exacta

```text
UO.UseFromGround(type:Any) -> Integer
UO.UseFromGround(type:Any, color:Any) -> Integer
```

## Parámetros

- `type` — Obligatorio graphic. Por ejemplo 0x0E75 es una mochila. Número o cadena numérica hex; número negativo/0xFFFF - cualquier graphic. Los valores corporales como 0x0190 (masculino) y 0x0191 (hembra) pueden seleccionar mobile; no los sustituya por el artículo type. Por este formulario no se transmiten dos tipos al mismo tiempo.
- `color` — Opcional hue, predeterminado -1 (cualquiera). Número negativo/0xFFFF - cualquiera, 0 - solo hue 0. No hay otros parámetros: container, distance, nearest y maxZ no se agregan a este comando.

## Devuelve

Integer: serial del primer objeto encontrado, pasado a UseObject o 0. Este no es el número de objetos, ni graphic ni TRUE/FALSE. Es posible que se encuentre el objeto, pero es posible que el servidor no permita su uso. Verifique id <> 0 y por separado el efecto esperado del juego.

## Comportamiento

- Utiliza los actuales FindDistance y FindVertical, tiene en cuenta Ignore. El contenedor de búsqueda está fijo como ground, el contenido anidado no se recorre. Mobiles excluye self; no hay ninguna restricción separada en cuanto a vida/visibilidad/notoriety.
- Actualiza FindItem/FindCount/GetFoundItems con todas las coincidencias de búsqueda, pero solo aplica el primer resultado. El más cercano no está garantizado; Los elementos del mundo se verifican antes de mobiles.
- No recoge ningún objeto de la mochila, no mueve al personaje, no espera una respuesta del servidor o el final de target. Si no hay coincidencia, imprime un mensaje. Para buscar sin acción, utilice [UO.FindType](API-UO-FindType-es).

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. UseFromGround

Transfiere type, color, ground=1, default range y recursive=false a bridge.FindType.

Para valores distintos de cero, serial llama a UseObject y devuelve este serial.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseFromGround`.

#### 2. FindType

Restablece Find*, recorre los objetos del mundo y luego mobiles con el mismo filtro.

Registra todas las coincidencias y devuelve el primer ID.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

Los siguientes ayudantes cambian temporalmente la configuración de búsqueda y la restauran en Finally.


## Ejemplos

### Abrir una mochila tipo estándar

```vb
# Abrir una mochila tipo estándar
#
# Busca un objeto del graphic dado en el suelo/en el mundo e inmediatamente provoca su aplicación. Generalmente
# Se utiliza para objetos cercanos, por ejemplo para abrir una mochila. Característica importante
# este runtime: la búsqueda se basa en FindType y también se puede encontrar mobile con este body; no lo es
# estrictamente muestra item-only. Para elementos con un radio explícito y una selección más cercana, utilice
# UseType(..., ground, ...).
#
# Integer: serial del primer objeto encontrado, pasado a UseObject o 0. este no es un numero
# objetos, no graphic y no TRUE/FALSE. El objeto puede ser encontrado, pero el servidor puede negarlo.
# aplicación. Verifique id <> 0 y por separado el efecto esperado del juego.

SUB Main()
    # Sólo type; cualquier hue. Se utilizan los actuales FindDistance/FindVertical. bag - ID primero
    # resultado, y no necesariamente el más cercano. El contenido sólo se abrirá si el servidor lo permite.

    VAR bag = UO.UseFromGround(0x0E75)
    IF bag <> 0 THEN
        UO.AddObject("ground_bag", bag)
    ELSE
        UO.Print("No loaded ground backpack matches the search settings")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sólo type; cualquier hue. Se utilizan los actuales FindDistance/FindVertical. bag - ID del primer resultado, y no necesariamente el más cercano. El contenido sólo se abrirá si el servidor lo permite.

### Coloca una mochila del color deseado al lado a la misma altura.

```vb
SUB Main()
    VAR oldDistance = UO.FindDistance()
    VAR oldZ = UO.FindVertical()
    TRY
        UO.FindDistance(2)
        UO.FindVertical(0)
        # 0x0044 es un hue específico, no una cantidad o una distancia.
        VAR bag = UO.UseFromGround(0x0E75, 0x0044)
        IF bag <> 0 THEN
            UO.AddObject("colored_ground_bag", bag)
        END IF
    FINALLY
        UO.FindDistance(oldDistance)
        UO.FindVertical(oldZ)
    END TRY
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La búsqueda se limita a dos celdas y el mismo Z. El color 0x0044 se da como ejemplo: sustitúyalo por el hue de su artículo. La configuración se restaura incluso si hay un error.

### Función completa con radio de búsqueda explícito

```vb
FUNCTION OpenGroundBagWithin(radius)
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(radius)
        RETURN UO.UseFromGround(0x0E75, -1)
    FINALLY
        UO.FindDistance(previous)
    END TRY
END FUNCTION

SUB Main()
    VAR selected = OpenGroundBagWithin(2)
    IF selected <> 0 THEN
        # Retire la ventana de esta mochila después de verla, no otro contenedor.
        WAIT(3000)
        UO.CloseClientUIWindow(3, selected)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- radius especifica FindDistance, no el tercer argumento UseFromGround. 3000 ms: tiempo para ver el ejemplo, no confirmación de apertura; tipo de ventana 3 - contenedor. Los resultados de esta búsqueda quedan en Find*.

---

[ru](API-UO-UseFromGround) · [en](API-UO-UseFromGround-en) · [uk](API-UO-UseFromGround-uk) · [de](API-UO-UseFromGround-de) · [fr](API-UO-UseFromGround-fr) · [it](API-UO-UseFromGround-it) · [es](API-UO-UseFromGround-es) · [zh-tw](API-UO-UseFromGround-zh-tw) · [ja](API-UO-UseFromGround-ja) · [ko](API-UO-UseFromGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
