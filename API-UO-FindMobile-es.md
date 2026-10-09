# UO.FindMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Encuentra el personaje/criatura cargado más cercano usando filtros de cadena conjunta. El propio jugador queda excluido.

## Sintaxis exacta

```text
UO.FindMobile() -> Integer
UO.FindMobile(stateFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionFilter:Any, kindFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionOrKind:Any) -> Integer
```

## Parámetros

- `stateFilter` — Generalmente all / alive / dead; opcional. Todos los argumentos de la implementación son cadenas de filtro, por lo que es aceptable combinar varias palabras en un argumento.
- `rangeFilter` — Normalmente all / near (0..4) / medium (5..9) / far (desde 10 hasta el radio total). En esta posición no se aceptan radios numéricos; el límite general cambia a través de UO.FindDistance(value).
- `verticalFilter` — all / above / below. above: candidate.Z > self.Z, below: candidate.Z < self.Z. Esto no es un piso ni una tolerancia numérica Z.
- `directionOrKind` — La cuarta posición del formulario con cuatro argumentos: all, north/south/east/west o human/npc/mob. Puede ser una cadena compuesta.
- `directionFilter` — La cuarta posición del formulario con cinco argumentos: all o comparación X/Y north/south/east/west. Esta es la ubicación relativa a self, no la dirección de visión.
- `kindFilter` — Quinta posición: all / human / npc / mob. human incluye cuerpos masculinos y femeninos: 0x0190 - masculino-humano, 0x0191 - femenino-humano, así como los cuerpos estándar de elfo/gárgola y fantasma. Lista completa: [human](API-human). npc - IsNpc y human; mob - IsNpc y NO human. No se aceptan las palabras monster y female.

## Devuelve

Integer: serial de un mobile, o 0 si no hay coincidencias. Esto no es una cantidad, ni una matriz, ni type ni Boolean. Verificar found <> 0 significa la presencia de un resultado; La comparación found = TRUE compararía ID con 1 y aquí es incorrecta.

## Comportamiento

- Se aplica a los argumentos UO.FindMobile: 0 a 5. Los argumentos de cola que faltan son all. Cada argumento puede contener una palabra o varias palabras separadas por espacio, tabulación, coma, punto y coma, | o +. Todas las condiciones se combinan a través de AND; símbolo | aquí no significa OR.
- La búsqueda solo analiza el mobiles cargado, excluye el self y limita la distancia a max(1, UO.FindDistance()). La distancia se mide según la regla max(abs(dx), abs(dy)); un cuadrado diagonal cuenta como uno. Para objetos en movimiento, la distancia puede tener en cuenta la cola de pasos, y las comparaciones X/Y/Z leen las coordenadas actuales.
- Se selecciona el más cercano entre los que son adecuados; a la misma distancia - serial más pequeño. Devuelve Integer serial o 0, no true/false, recuento o matriz.
- UO.FindMobile no cambia FindItem/FindCount/GetFoundItems, no aplica Ignore y UO.FindVertical, y no verifica la visibilidad, transitabilidad o línea de visión. No se mueve, no selecciona target ni carga objetos remotos.
- Los radios numéricos/Z/direcciones, las palabras monster, northeast, northwest, southeast, southwest no son filtros. Una palabra desconocida provoca un error al comprobar un candidato; Si no hay candidatos, este apartado no podrá ejecutarse. Para el área diagonal, combine north east, etc.; para la verificación numérica, utilice las propiedades de los objetos encontrados o UO.GetMobiles().

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. AddFilterValue

Registra leyendo el nombre bare sin paréntesis.

Devuelve String con el nombre escrito en minúsculas. Esta es una cadena de selección, no un procedimiento para ejecutar.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddFilterValue`.

#### 2. FindMobile

Completa los argumentos faltantes con el valor all; obtiene la lista mobiles, coordenadas self y FindDistance.

Elimina self y candidatos más allá del límite horizontal.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

#### 3. ExpandMobileFilters

Divide cadenas utilizando delimitadores admitidos.

La cadena vacía se reemplaza por all. Devuelve una secuencia de palabras para probar a un candidato.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExpandMobileFilters`.

#### 4. MatchesMobileFilters

Comprueba el estado, la distancia, Z, X/Y y tipo de carrocería.

Cada candidato debe cumplir con todas las palabras. above/below compara estrictamente las alturas, near/medium/far tienen límites fijos.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MatchesMobileFilters`.

#### 5. FindMobile

FindMobile utiliza la clasificación estándar LINQ por distancia y ThenBy por serial.

FirstOrDefault toma el primer serial. La muestra vacía da Integer 0. Estas son operaciones estándar de C#, no comandos de BASIC.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

La secuencia de búsqueda se puede ver en el asistente completo FindAndDescribe a continuación. Este es un contenedor personalizado para el comando real, no una promesa de acceso a todos los métodos internos.


## Ejemplos

### Busca y comprueba el resultado.

```vb
SUB Main()
    # La altura del objeto es estrictamente mayor que la Z del personaje. Igual a Z no es adecuado.
    VAR found = UO.FindMobile(all, all, above)
    IF found = 0 THEN
        UO.Print("No matching mobile")
        RETURN
    END IF
    # found es ID, no graphic/type y no es un valor booleano.
    UO.Print("ID: " + CStr(found) + " | Name: " + UO.GetName(found))
    UO.Print("Z: " + CStr(UO.GetZ(found)) + " | Self Z: " + CStr(UO.GetZ(self)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Transmitido por all, all, above: La altura del objeto es estrictamente mayor que la Z del personaje. Igual a Z no es adecuado.
- 0 se procesa antes de leer las propiedades. Print muestra ID, nombre y alturas; no se activa ninguna acción del juego.

### Combinando condiciones con un radio de tiempo.

```vb
SUB Main()
    # Radio común para FindMobile; guarde la configuración del script.
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(18)
        VAR found = UO.FindMobile(alive, near, all, all, mob)
        IF found <> 0 THEN
            UO.Print("Match: " + CStr(found))
            UO.Print("Distance: " + CStr(UO.GetDistance(found)))
        ELSE
            UO.Print("No match in the loaded area")
        END IF
    FINALLY
        UO.FindDistance(previous)
    END TRY
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 18 - límite externo; alive, near, all, all, mob establece condiciones simultáneas. near sigue siendo la gama hasta 4, medium - 5..9, far - desde 10.
- Finally devuelve el radio anterior tras una finalización normal o un error controlado. El guión no expande la carga mundial.

### Función completa para filtro compuesto.

```vb
SUB Main()
    # Un espacio une condiciones a través de AND.
    VAR id = FindAndDescribe("north east")
    UO.Print("Returned ID: " + CStr(id))
END SUB

FUNCTION FindAndDescribe(filters)
    # filters es una cadena, por ejemplo "north east".
    VAR id = UO.FindMobile(filters)
    IF id = 0 THEN
        UO.Print("Nothing matched: " + filters)
        RETURN 0
    END IF
    UO.Print(UO.GetName(id) + " | " + CStr(id))
    RETURN id
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- La cadena "north east" se transmite a helper. Estas son varias condiciones de una solicitud y no una búsqueda secuencial de diferentes objetivos.
- FindAndDescribe se declara en su totalidad. Devuelve ID/0 sin cambiar target ni el carácter.

### Encuentra la criatura y comprueba por separado la distancia exacta.

```vb
SUB Main()
    # Este desafío busca el NPC no humano vivo más cercano.
    VAR found = UO.FindMobile(alive, all, all, all, mob)
    IF found = 0 THEN
        UO.Print("No loaded creature")
        RETURN
    END IF
    # El número 2 es la condición BASIC, no el filtro de cadena FindMobile.
    IF UO.GetDistance(found) <= 2 THEN
        UO.Print("Creature within two tiles: " + CStr(found))
    ELSE
        UO.Print("Nearest creature is farther away")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- alive/all/all/all/mob: cinco posiciones admitidas. La distancia 2 se verifica después de obtener el resultado más cercano.
- Un script de este tipo no comprueba el camino hacia la criatura y no comienza a moverse.

---

[ru](API-UO-FindMobile) · [en](API-UO-FindMobile-en) · [uk](API-UO-FindMobile-uk) · [de](API-UO-FindMobile-de) · [fr](API-UO-FindMobile-fr) · [it](API-UO-FindMobile-it) · [es](API-UO-FindMobile-es) · [zh-tw](API-UO-FindMobile-zh-tw) · [ja](API-UO-FindMobile-ja) · [ko](API-UO-FindMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
