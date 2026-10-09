# UO.IsHouse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba el atributo multi de un objeto cargado: una casa, un barco u otra estructura de múltiples mosaicos.

## Sintaxis exacta

```text
UO.IsHouse(ObjID:Any) -> Integer
```

## Parámetros

- `ObjID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo.

## Devuelve

Integer 1 es un objeto con el rasgo IsMulti. Integer 0 es un elemento normal, mobile es un objeto desconocido o remoto. El nombre no limita el resultado a casas: un barco también puede dar 1. El equipo no regresa propietario de casa, región o área.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Comprueba el atributo multi de un objeto cargado: una casa, un barco u otra estructura de múltiples mosaicos.

Formularios registrados:
```text
UO.IsHouse(ObjID:Any) -> Integer
```

Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.

Fragmento probado C#:
```csharp
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. IsHouse

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

Fragmento probado C#:
```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsHouse`.

Integer 1 es un objeto con el rasgo IsMulti. Integer 0 es un elemento normal, mobile es un objeto desconocido o remoto. El nombre no limita el resultado a casas: un barco también puede dar 1. El equipo no regresa propietario de casa, región o área.


## Ejemplos

### Consulta el diseño seleccionado

```vb
# Consulta el diseño seleccionado
#
# Comprueba el atributo multi de un objeto cargado: casa, barco u otro mosaico múltiple
# diseños.
#
# Integer 1 es un objeto con el rasgo IsMulti. Integer 0 - artículo común, mobile, desconocido o
# objeto remoto. El nombre no limita el resultado a casas: un barco también puede dar 1.
# El equipo no regresa propietario de casa, región o área.

SUB Main()
    # target debe contener serial del objeto multi, no graphic de una pared separada.
    # 1 significa clase multi; Esto no es prueba de que la estructura sea un edificio residencial.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsHouse(target) THEN
        UO.Print('Loaded multi structure')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- target debe contener serial del objeto multi, no graphic de una pared separada.
- 1 significa clase multi; Esto no es prueba de que la estructura sea un edificio residencial.

### Separar multi de un artículo normal

```vb
# Separar multi de un artículo normal
#
# Comprueba el atributo multi de un objeto cargado: casa, barco u otro mosaico múltiple
# diseños.
#
# Integer 1 es un objeto con el rasgo IsMulti. Integer 0 - artículo común, mobile, desconocido o
# objeto remoto. El nombre no limita el resultado a casas: un barco también puede dar 1.
# El equipo no regresa propietario de casa, región o área.

SUB Main()
    # Primero se comprueba la presencia y luego se excluye mobile.
    # Un cero sin Exists podría significar que no hay ningún objeto, en lugar de un objeto ordinario.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        IF UO.IsNpc(target) = 0 THEN
            IF UO.IsHouse(target) THEN
                UO.Print('Multi')
            ELSE
                UO.Print('Ordinary item')
            END IF
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Primero se comprueba la presencia y luego se excluye mobile.
- Un cero sin Exists podría significar que no hay ningún objeto, en lugar de un objeto ordinario.

### No confundas la posición del personaje con el objeto de la casa.

```vb
# No confundas la posición del personaje con el objeto de la casa.
#
# Comprueba el atributo multi de un objeto cargado: casa, barco u otro mosaico múltiple
# diseños.
#
# Integer 1 es un objeto con el rasgo IsMulti. Integer 0 - artículo común, mobile, desconocido o
# objeto remoto. El nombre no limita el resultado a casas: un barco también puede dar 1.
# El equipo no regresa propietario de casa, región o área.

SUB Main()
    # self - mobile, por lo que el primer resultado es igual a 0 incluso dentro de la casa.
    # Para probar un diseño, pase su propio serial; el equipo no busca una casa alrededor
    # personaje.

    VAR selfIsMulti = UO.IsHouse('self')
    VAR selectedIsMulti = UO.IsHouse('lasttarget')
    UO.Print('Self: ' + STR(selfIsMulti))
    UO.Print('Selected object: ' + STR(selectedIsMulti))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- self - mobile, por lo que el primer resultado es igual a 0 incluso dentro de la casa.
- Para probar un diseño, pase su propio serial; El equipo no busca una casa alrededor del personaje.

---

[ru](API-UO-IsHouse) · [en](API-UO-IsHouse-en) · [uk](API-UO-IsHouse-uk) · [de](API-UO-IsHouse-de) · [fr](API-UO-IsHouse-fr) · [it](API-UO-IsHouse-it) · [es](API-UO-IsHouse-es) · [zh-tw](API-UO-IsHouse-zh-tw) · [ja](API-UO-IsHouse-ja) · [ko](API-UO-IsHouse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
