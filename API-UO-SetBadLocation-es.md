# UO.SetBadLocation

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Agrega X/Y a la lista de celdas prohibidas para las siguientes rutas MoveXY, NewMoveXY, MoveXYZ, PMove y solicita GetPathArray/GetPathArray3D.

## Sintaxis exacta

```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

## Parámetros

- `X` — Celda excluida del mundo X.
- `Y` — Celda excluida del mundo Y.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.

## Comportamiento

- La clave se compone de X/Y, sin tarjeta y Z. Las coordenadas deben ser números enteros dentro de 0..65535; salirse del rango provoca un error de secuencia de comandos.
- Se aplican prohibiciones a runtime del script de llamada. La nueva ruta o solicitud recibe una instantánea de la misma. Una ruta que ya se está ejecutando guarda su instantánea, incluido el recálculo interno. Después de cambiar la lista, comience una nueva ruta.
- Esto no es un cambio de mapa: el movimiento manual normal y otras rutas de runtime no reciben esta prohibición. Puedes abandonar el cuadrado original, incluso si está marcado como prohibido.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Agrega X/Y a la lista de celdas prohibidas para las siguientes rutas MoveXY, NewMoveXY, MoveXYZ, PMove y solicita GetPathArray/GetPathArray3D.

Formularios registrados:
```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

La clave se compone de X/Y, sin tarjeta y Z. Las coordenadas deben ser números enteros dentro de 0..65535; salirse del rango provoca un error de secuencia de comandos.

Fragmento probado C#:
```csharp
case "setbadlocation":
                {
                    int x = Arg(0), y = Arg(1);
                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");
                    state.BadLocations.Add(x + "," + y);
                    return InjectionValue.Unit;
                }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.


## Ejemplos

### Excluir celda adyacente del cálculo

```vb
# Excluir celda adyacente del cálculo
#
# Agrega X/Y a la lista de celdas prohibidas para las siguientes rutas MoveXY, NewMoveXY, MoveXYZ,
# PMove y solicitudes GetPathArray/GetPathArray3D.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # X/Y: celda al este del personaje.
    # Si es posible atravesarlo, se devuelve otra ruta completa; el personaje no se mueve.

    UO.SetBadLocation(UO.GetX() + 1, UO.GetY())
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- X/Y: celda al este del personaje.
- Si es posible atravesarlo, se devuelve otra ruta completa; el personaje no se mueve.

### Agregar dos celdas

```vb
# Agregar dos celdas
#
# Agrega X/Y a la lista de celdas prohibidas para las siguientes rutas MoveXY, NewMoveXY, MoveXYZ,
# PMove y solicitudes GetPathArray/GetPathArray3D.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # Cada llamada suma un par X/Y.
    # La repetición de un par no crea una segunda prohibición separada; Z no es un parámetro.

    UO.SetBadLocation(1445, 1690)
    UO.SetBadLocation(1445, 1691)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cada llamada suma un par X/Y.
- La repetición de un par no crea una segunda prohibición separada; Z no es un parámetro.

### Borrar prohibiciones de aplicaciones antes de nueva ruta

```vb
# Borrar prohibiciones de aplicaciones antes de nueva ruta
#
# Agrega X/Y a la lista de celdas prohibidas para las siguientes rutas MoveXY, NewMoveXY, MoveXYZ,
# PMove y solicitudes GetPathArray/GetPathArray3D.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # ClearBadLocationList elimina todos los pares guardados.
    # Todavía se tienen en cuenta los obstáculos naturales del mapa.

    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ClearBadLocationList elimina todos los pares guardados.
- Todavía se tienen en cuenta los obstáculos naturales del mapa.

---

[ru](API-UO-SetBadLocation) · [en](API-UO-SetBadLocation-en) · [uk](API-UO-SetBadLocation-uk) · [de](API-UO-SetBadLocation-de) · [fr](API-UO-SetBadLocation-fr) · [it](API-UO-SetBadLocation-it) · [es](API-UO-SetBadLocation-es) · [zh-tw](API-UO-SetBadLocation-zh-tw) · [ja](API-UO-SetBadLocation-ja) · [ko](API-UO-SetBadLocation-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
