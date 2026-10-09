# UO.ClearBadObjectList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina todas las reglas type/hue/radius agregadas por SetBadObject en el runtime actual.

## Sintaxis exacta

```text
UO.ClearBadObjectList() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.

## Comportamiento

- No hay parámetros. Llamar nuevamente cuando la lista está vacía es seguro.
- No limpia SetBadLocation ni elimina obstrucciones naturales. Una nueva solicitud de movimiento o ruta utiliza la lista borrada; la ruta iniciada anteriormente guarda su propia instantánea.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Elimina todas las reglas type/hue/radius agregadas por SetBadObject en el runtime actual. El estado de `BadObjects` es leído o cambiado. No hay parámetros. Llamar nuevamente cuando la lista está vacía es seguro. No limpia SetBadLocation ni elimina obstrucciones naturales. Una nueva solicitud de movimiento o ruta utiliza la lista borrada; la ruta iniciada anteriormente guarda su propia instantánea.

```csharp
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Resultado del comando externo: Unit: sin valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.


## Ejemplos

### Restablecer reglas de artículos

```vb
# Restablecer reglas de artículos
#
# Elimina todas las reglas type/hue/radius agregadas por SetBadObject en el runtime actual.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número
# de pasos.

SUB Main()
    # No hay argumentos; la llamada se graba en una línea separada.
    # No hay ningún resultado true/false y no hay ningún número de reglas eliminadas.

    # No hay argumentos; la llamada se graba en una línea separada.
    UO.ClearBadObjectList()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos; la llamada se graba en una línea separada.
- No hay ningún resultado true/false y no hay ningún número de reglas eliminadas.

### Reemplazar conjunto de reglas

```vb
# Reemplazar conjunto de reglas
#
# Elimina todas las reglas type/hue/radius agregadas por SetBadObject en el runtime actual.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número
# de pasos.

SUB Main()
    # Después de borrar, solo se agrega type=0x398C de cualquier color.
    # Radius=2 elimina el cuadrado 5×5 alrededor de los elementos adecuados en la siguiente ruta.

    # Después de borrar, solo se agrega type=0x398C de cualquier color.
    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, -1, 2)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Después de borrar, solo se agrega type=0x398C de cualquier color.
- Radius=2 elimina el cuadrado 5×5 alrededor de los elementos adecuados en la siguiente ruta.

### Vuelva a calcular la ruta después de restablecer completamente las restricciones de la aplicación

```vb
# Vuelva a calcular la ruta después de restablecer completamente las restricciones de la
# aplicación
#
# Elimina todas las reglas type/hue/radius agregadas por SetBadObject en el runtime actual.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número
# de pasos.

SUB Main()
    # Las dos listas son independientes: ambos comandos se llaman para restablecer ambos.
    # Los tres cuadrados al este son un ejemplo de objetivo. Se conservan la transitabilidad, la
    # altitud y el límite de búsqueda del mapa; una matriz vacía sigue siendo un resultado válido.

    # Las dos listas son independientes: ambos comandos se llaman para restablecer ambos.
    UO.ClearBadObjectList()
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Las dos listas son independientes: ambos comandos se llaman para restablecer ambos.
- Los tres cuadrados al este son un ejemplo de objetivo. Se conservan la transitabilidad, la altitud y el límite de búsqueda del mapa; una matriz vacía sigue siendo un resultado válido.

---

[ru](API-UO-ClearBadObjectList) · [en](API-UO-ClearBadObjectList-en) · [uk](API-UO-ClearBadObjectList-uk) · [de](API-UO-ClearBadObjectList-de) · [fr](API-UO-ClearBadObjectList-fr) · [it](API-UO-ClearBadObjectList-it) · [es](API-UO-ClearBadObjectList-es) · [zh-tw](API-UO-ClearBadObjectList-zh-tw) · [ja](API-UO-ClearBadObjectList-ja) · [ko](API-UO-ClearBadObjectList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
