# UO.GetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el numérico graphic de un elemento o body de un carácter.

## Sintaxis exacta

```text
UO.GetType(ObjID:Any) -> Any
```

## Parámetros

- `ObjID` — Objeto de juego obligatorio serial/ID o alias de cadena "self", "backpack", "lasttarget" o nombre AddObject. Este no es graphic/type ni un nombre como Basic. Para leerlo usted mismo, pase explícitamente "self"; No hay forma sin argumentos.

## Devuelve

Integer - graphic/type de un artículo o body de un personaje, por ejemplo 0x0EED (3821) para oro. El valor 0 se devuelve si no se encuentra el objeto. GetType no devuelve serial ni el texto "0x…"; la forma de cadena viene dada por GetGraphic.

## Comportamiento

- El comando lee los datos locales del cliente. No envía target y no cambia el objeto en el servidor.
- El número 0 puede ser un valor de datos válido. Verifique la ausencia de un objeto por Exists(serial), y no solo por el valor de su propiedad.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee el numérico graphic de un elemento o body de un carácter.

Formularios registrados:
```text
UO.GetType(ObjID:Any) -> Any
```

El comando lee los datos locales del cliente. No envía target y no cambia el objeto en el servidor.

Fragmento probado C#:
```csharp
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetGraphics

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El número 0 puede ser un valor de datos válido. Verifique la ausencia de un objeto por Exists(serial), y no solo por el valor de su propiedad.

Fragmento probado C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGraphics`.

Integer - graphic/type de un artículo o body de un personaje, por ejemplo 0x0EED (3821) para oro. El valor 0 se devuelve si no se encuentra el objeto. GetType no devuelve serial ni el texto "0x…"; la forma de cadena viene dada por GetGraphic.


## Ejemplos

### Comparar el type numérico con una constante

```vb
# Comparar el type numérico con una constante
#
# Lee el numérico graphic de un elemento o body de un carácter.
#
# Integer - graphic/type de un artículo o body de un personaje, por ejemplo 0x0EED (3821) para oro.
# El valor 0 se devuelve si no se encuentra el objeto. GetType no devuelve serial ni el texto "0x…";
# la forma de cadena viene dada por GetGraphic.

SUB Main()
    # ObjID="lastobject" - alias de un objeto específico.
    # 0x0EED es el número de graphic; La comparación no busca un objeto con tal serial.

    VAR graphic = UO.GetType('lastobject')
    IF graphic = 0x0EED THEN
        UO.Print('Gold graphic')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ObjID="lastobject" - alias de un objeto específico.
- 0x0EED es el número de graphic; La comparación no busca un objeto con tal serial.

### Consigue type tu propia mochila

```vb
# Consigue type tu propia mochila
#
# Lee el numérico graphic de un elemento o body de un carácter.
#
# Integer - graphic/type de un artículo o body de un personaje, por ejemplo 0x0EED (3821) para oro.
# El valor 0 se devuelve si no se encuentra el objeto. GetType no devuelve serial ni el texto "0x…";
# la forma de cadena viene dada por GetGraphic.

SUB Main()
    # ObjID="backpack" - mochila actual.
    # CStr formatea el número devuelto para su salida.

    VAR graphic = UO.GetType('backpack')
    UO.Print('Backpack type: ' + CStr(graphic))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ObjID="backpack" - mochila actual.
- CStr formatea el número devuelto para su salida.

### Verifique la existencia del objeto antes de leer type

```vb
# Verifique la existencia del objeto antes de leer type
#
# Lee el numérico graphic de un elemento o body de un carácter.
#
# Integer - graphic/type de un artículo o body de un personaje, por ejemplo 0x0EED (3821) para oro.
# El valor 0 se devuelve si no se encuentra el objeto. GetType no devuelve serial ni el texto "0x…";
# la forma de cadena viene dada por GetGraphic.

SUB Main()
    # La cadena vacía FindType se verifica antes de Exists.
    # Exists devuelve el valor booleano 1/0; GetType devuelve el número graphic.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.Exists(item) THEN
            UO.Print('Type: ' + CStr(UO.GetType(item)))
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La cadena vacía FindType se verifica antes de Exists.
- Exists devuelve el valor booleano 1/0; GetType devuelve el número graphic.

---

[ru](API-UO-GetType) · [en](API-UO-GetType-en) · [uk](API-UO-GetType-uk) · [de](API-UO-GetType-de) · [fr](API-UO-GetType-fr) · [it](API-UO-GetType-it) · [es](API-UO-GetType-es) · [zh-tw](API-UO-GetType-zh-tw) · [ja](API-UO-GetType-ja) · [ko](API-UO-GetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
