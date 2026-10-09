# UO.UseType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Encuentra un elemento del graphic/type deseado y lo aplica. Por ejemplo, bebe una poción de una mochila, abre una mochila cercana o usa un artículo de un contenedor seleccionado. Este comando no busca ni mueve el personaje. Si un elemento requiere un alcance, el objetivo debe prepararse por separado.

## Sintaxis exacta

```text
UO.UseType(ObjType:Any, Color:Any) -> Any
UO.UseType(type:Any, color:Any, container:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any, maxZ:Any) -> Integer
UO.UseType(type:Integer) -> Integer
UO.UseType(type:Integer, color:Integer) -> Integer
UO.UseType(type:Integer, color:String) -> Integer
UO.UseType(type:String) -> Integer
UO.UseType(type:String, color:Integer) -> Integer
UO.UseType(type:String, color:String) -> Integer
```

## Parámetros

- `type` — Artículo Graphic: número o cadena hex; por ejemplo 0x0F0C es un tipo de poción curativa, 0x0E75 es una mochila. Este no es un personaje serial o body. Un número negativo o 0xFFFF permite cualquier type; para una acción significativa, el preciso graphic es mejor.
- `ObjType` — Artículo Graphic: número o cadena hex; por ejemplo 0x0F0C es un tipo de poción curativa, 0x0E75 es una mochila. Este no es un personaje serial o body. Un número negativo o 0xFFFF permite cualquier type; para una acción significativa, el preciso graphic es mejor.
- `color` — Elemento Hue, predeterminado -1 (cualquiera). Cualquier número negativo o 0xFFFF elimina el filtro; 0 elige un artículo sin pintar. Ni notoriety ni el color del texto.
- `Color` — Elemento Hue, predeterminado -1 (cualquiera). Cualquier número negativo o 0xFFFF elimina el filtro; 0 elige un artículo sin pintar. Ni notoriety ni el color del texto.
- `container` — Por defecto -1: tu mochila y subcontenedores cargados. "my" significa lo mismo. "backpack" o el serial explícito del contenedor define la raíz del recorrido recursivo. ground/"ground"/UO.Ground(), los numéricos 0/1 denotan sólo objetos del mundo. Self no es sinónimo de backpack; Utilice una mochila explícita. Un alias de objeto desconocido/nulo se puede resolver como una mochila: primero verifique el contenedor transferido a través de Exists.
- `distance` — Rango geométrico máximo X/Y, no longitud de ruta. Por defecto o con argumento negativo: FindDistance. 0 significa la misma celda. Para artículos en contenedor, el cliente tiene en cuenta la distancia al propietario.
- `nearest` — Por defecto TRUE: seleccione lo más parecido, si es igual, el más pequeño es serial. FALSE: el primero encontrado al atravesar sin ordenar. No la cantidad de elementos ni el modo de ejecución.
- `maxZ` — La diferencia absoluta máxima entre la altura mundial Z y el personaje. Por defecto o con argumento negativo: FindVertical. 0 requiere el mismo Z. Para el artículo en la bolsa, se utiliza la altura del contenedor exterior sobre el suelo o el carácter del propietario; Las coordenadas internas de gump no se consideran coordenadas mundiales. Este es un filtro de altura, no una verificación de transitabilidad o línea de visión.

## Devuelve

Integer - serial del artículo para el cual se llama a UseObject; 0 si no hay coincidencias. Incluso registrarse con ReturnKind Any en realidad devuelve un número. Esto no es TRUE/FALSE ni confirmación de uso del servidor: verifique used <> 0, no used = TRUE. Se requiere una verificación por separado del estado, el contenido o el registro para que el efecto sea exitoso.

## Comportamiento

- De los argumentos 1 a 6. Para configurar el rango, especifique también color y container. Para especificar maxZ, complete las seis posiciones. Matriz type, máscara vía | y este comando no acepta objetivos adicionales.
- Los formularios regulares con Integer/String y los formularios extendidos usan CompactUseType: solo items, Ignore, distancia y altura; Los contenedores se atraviesan de forma recursiva sobre el contenido ya cargado. El contenedor de carga no se abre automáticamente. Esta sucursal no actualiza FindItem/FindCount/GetFoundItems.
- La altura de los propietarios y contenedores compartidos se calcula una vez por llamada para evitar repetir el recorrido para cada pila. Una cadena de contenedores circular o excesivamente profunda (eslabones 128 sin raíz encontrada) no se utiliza como coincidencia de altura.
- Se conserva el registro compatible compartido de los dos Any: enruta la llamada a bridge.UseType usando FindType sobre la mochila, actualizando Find* y seleccionando el primer resultado. Para obtener una forma compacta y predecible, utilice Integer/String en lugar de conversiones implícitas de tipos de valores inapropiados.
- UseObject envía una acción de transmisión, pero el comando no espera a target, curación, bebida, apertura de ventana o falla del servidor. El rango de búsqueda no amplía el rango de uso permitido por el servidor.
- Si no hay ninguna coincidencia, el formulario compacto imprime un mensaje y devuelve 0. Si no hay carácter/conexión, el resultado no debe considerarse permiso para actuar. Para ID exacto utilice [UO.UseObject](API-UO-UseObject-es).

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. CompactUseType

Convierte parámetros, obtiene elementos y aplica filtros type/hue/Ignore/distance/Z.

Selecciona un serial, llama a UseObject; Find* no completa.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactUseType`.

#### 2. EnumerateUseTypeItems

Toma GetWorldItems para ground o omite GetContent de la raíz y los elementos anidados con protección de reproducción.

Sólo datos del cliente; contents no solicita los que faltan.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EnumerateUseTypeItems`.

#### 3. ResolveUseTypeWorldHeight

Sube ContainerOf al contenedor exterior o mobile y lee su mundo Z.

La raíz común se almacena en caché por llamada; No se permiten bucles ni cadenas demasiado profundas.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveUseTypeWorldHeight`.

#### 4. UseType

La forma compatible general Any/Any aplica el primer resultado de FindType de backpack.

Devuelve serial/0 y actualiza Find*.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseType`.

Los ejemplos utilizan argumentos numéricos precisos en forma compacta. Seleccionar un elemento y confirmar el efecto del juego son etapas diferentes.


## Ejemplos

### Usa una poción curativa de la mochila.

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    # El único parámetro es type; De cualquier color, la raíz es una mochila.
    VAR used = UO.UseType(0x0F0C)
    IF used = 0 THEN
        UO.Print("No matching healing potion in the loaded backpack")
    ELSE
        # used — ID del artículo utilizado, no la cantidad de salud restaurada.
        UO.Print("Potion use requested; check health and the game message")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x0F0C es un ejemplo de un tipo estándar de poción curativa. El servidor puede rechazar la acción debido a la condición del carácter, latencia o sus propias reglas. El color y la gama no se especifican por separado: se aplica defaults.

### Abre la mochila más cercana en el suelo dentro de dos celdas.

```vb
SUB Main()
    # type, hue, ground, radius, nearest, maxZ.
    VAR bag = UO.UseType(0x0E75, -1, ground, 2, TRUE, 4)
    IF bag <> 0 THEN
        UO.AddObject("nearby_bag", bag)
    ELSE
        UO.Print("No suitable ground backpack within the selected bounds")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x0E75 - mochila type, -1 - cualquier hue, ground - objetos del mundo. 2 - celdas X/Y, TRUE - más cercanas, 4 - diferencia Z. Volver bag - ID. El acceso al contenido lo determina el servidor; el equipo no recoge la mochila.

### Utilice un artículo de un contenedor preseleccionado

```vb
FUNCTION UseFromNamedSupply(itemType)
    VAR source = ASC(UO.GetSerial("supply"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN 0
    END IF
    # El contenedor debe abrirse con antelación para poder cargar el contenido.
    # 0 - exacto hue, 2 - radio, FALSE - sin clasificación, 16 - tolerancia Z.
    RETURN UO.UseType(itemType, 0, source, 2, FALSE, 16)
END FUNCTION

SUB Main()
    # Antes de comenzar, selecciona el contenedor deseado y ábrelo en el juego.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    UO.AddObject("supply", source)
    VAR used = UseFromNamedSupply(0x0F0C)
    IF used = 0 THEN
        UO.Print("Supply item was not found with these filters")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- itemType - cosas graphic, source - contenedor serial separado. El ayudante devuelve serial/0 igual que UseType. Incluso el servidor puede prohibir el uso de un elemento encontrado desde un contenedor remoto o de otra persona.

---

[ru](API-UO-UseType) · [en](API-UO-UseType-en) · [uk](API-UO-UseType-uk) · [de](API-UO-UseType-de) · [fr](API-UO-UseType-fr) · [it](API-UO-UseType-it) · [es](API-UO-UseType-es) · [zh-tw](API-UO-UseType-zh-tw) · [ja](API-UO-UseType-ja) · [ko](API-UO-UseType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
