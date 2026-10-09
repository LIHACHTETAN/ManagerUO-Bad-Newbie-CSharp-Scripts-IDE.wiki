# UO.ClearClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina una regla de equipo personalizada o todas las reglas del script actual runtime. Útil antes de reconfigurar conjuntos o deshabilitar la prioridad temporal.

## Sintaxis exacta

```text
UO.ClearClassMask() -> Integer
UO.ClearClassMask(name:Any) -> Integer
```

## Parámetros

- `name` — Nombre opcional pasado a SetClassMask. El caso no es importante. Sin argumentos, se eliminan todas las reglas para este runtime. Esta no es una cadena de prioridad: "mage|tank" no está permitido aquí; eliminar uno a la vez o llamar sin argumentos.

## Devuelve

Integer: número de reglas eliminadas. Con el nombre 1 significa eliminado, 0: no existía tal regla. Devuelve 0..N sin argumentos, no un indicador booleano. Por lo tanto, compare el resultado global con > 0, y no con true.

## Comportamiento

- No cancela un ataque que ya ha sido enviado y no detiene el script. No cambia el equipo del personaje.
- Después de la eliminación, el nombre sigue siendo desconocido para el próximo AttackNearest. Elimínalo también de classMask o regístrate nuevamente; un nombre desconocido bloquea toda selección.
- El runtime de otras personas y sus reglas no se ven afectados. Para una búsqueda normal sin clases, utilice classMask=-1 en lugar del conjunto de ropa obligatorio vacío.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ClearClassMask

Elimina una entrada o borra el diccionario de este runtime bajo bloqueo.

Devuelve el número de registros eliminados.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ClearClassMask`.

Una instantánea de las reglas de una selección que ya está en curso permanece sin cambios; la próxima llamada verá un nuevo conjunto.


## Ejemplos

### Elimina la clase temporal y usa la restante.

```vb
SUB Main()
    UO.SetClassMask("временный", 0x13B2)
    UO.SetClassMask("основной", 0x1415)
    UO.ClearClassMask("временный")
    # La fila ya no contiene el nombre eliminado.
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("main_enemy", enemy)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La eliminación no cambia de arma ni finaliza la pelea. Sólo cambia la clasificación adicional.

### Recrea todas las reglas para otra tarea.

```vb
SUB Main()
    # Eliminamos las reglas antiguas solo de este runtime y luego creamos otras nuevas.
    UO.SetClassMask("старый_набор", 0x13B2)
    VAR removed = UO.ClearClassMask()
    UO.SetClassMask("новый_набор", 0x0F50)
    VAR enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("new_enemy", enemy)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- removed: número de reglas eliminadas. Se crea un nuevo conjunto en el mismo runtime, sin reiniciar el cliente.

### Restablece las reglas y ve al objetivo normal más cercano.

```vb
SUB Main()
    # El reinicio no cancela el ataque anterior; influye en las elecciones futuras.
    UO.SetClassMask("по_одежде", 0x13C4)
    UO.ClearClassMask()
    VAR classes = -1 # Desactive explícitamente el filtro de ropa.
    VAR enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_without_classes", enemy)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No pase el nombre del control remoto: el resultado sería 0. -1 solo desactiva la ropa; Otros filtros siguen funcionando.

---

[ru](API-UO-ClearClassMask) · [en](API-UO-ClearClassMask-en) · [uk](API-UO-ClearClassMask-uk) · [de](API-UO-ClearClassMask-de) · [fr](API-UO-ClearClassMask-fr) · [it](API-UO-ClearClassMask-it) · [es](API-UO-ClearClassMask-es) · [zh-tw](API-UO-ClearClassMask-zh-tw) · [ja](API-UO-ClearClassMask-ja) · [ko](API-UO-ClearClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
