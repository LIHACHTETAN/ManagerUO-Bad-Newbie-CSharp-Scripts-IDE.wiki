# UO.IsContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba el indicador Container en el tipo gráfico tiledata del elemento cargado.

## Sintaxis exacta

```text
UO.IsContainer(ObjID:Any) -> Integer
```

## Parámetros

- `ObjID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo.

## Devuelve

Integer 1: un artículo conocido tiene el atributo de contenedor en sus datos graphic. Integer 0: no existe tal signo, el objeto es mobile, desconocido o eliminado. Esta no es la cantidad de cosas en el contenedor, ni una señal de que el contenedor está abierto, ni una confirmación del acceso al contenido.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Comprueba el indicador Container en el tipo gráfico tiledata del elemento cargado.

Formularios registrados:
```text
UO.IsContainer(ObjID:Any) -> Integer
```

Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.

Fragmento probado C#:
```csharp
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. IsContainer

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

Fragmento probado C#:
```csharp
public int IsContainer(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsContainer`.

Integer 1: un artículo conocido tiene el atributo de contenedor en sus datos graphic. Integer 0: no existe tal signo, el objeto es mobile, desconocido o eliminado. Esta no es la cantidad de cosas en el contenedor, ni una señal de que el contenedor está abierto, ni una confirmación del acceso al contenido.


## Ejemplos

### Verifique el último artículo usado

```vb
# Verifique el último artículo usado
#
# Comprueba el indicador Container en el tipo gráfico tiledata del elemento cargado.
#
# Integer 1: un artículo conocido tiene el atributo de contenedor en sus datos graphic. Integer 0 —
# no existe tal signo, el objeto es mobile, desconocido o eliminado. No es el número de cosas en
# contenedor, ni señal de una boca abierta ni confirmación de acceso al contenido.

SUB Main()
    # item es el serial del objeto lastobject, no su type.
    # El comando solo lee el atributo del contenedor y no lo abre.

    VAR item = UO.GetSerial('lastobject')
    IF UO.IsContainer(item) THEN
        UO.Print('Known container: ' + item)
    ELSE
        UO.Print('Not a known container')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- item es el serial del objeto lastobject, no su type.
- El comando solo lee el atributo del contenedor y no lo abre.

### Seleccione el contenedor antes de buscar

```vb
# Seleccione el contenedor antes de buscar
#
# Comprueba el indicador Container en el tipo gráfico tiledata del elemento cargado.
#
# Integer 1: un artículo conocido tiene el atributo de contenedor en sus datos graphic. Integer 0 —
# no existe tal signo, el objeto es mobile, desconocido o eliminado. No es el número de cosas en
# contenedor, ni señal de una boca abierta ni confirmación de acceso al contenido.

SUB Main()
    # bag debe ser seleccionado previamente y el contenido debe ser conocido por el cliente.
    # FindType recibe oro type, cualquier contenedor hue y serial. Un resultado vacío no prueba
    # que el contenedor del servidor está vacío.

    VAR bag = UO.GetSerial('lasttarget')
    IF UO.IsContainer(bag) THEN
        VAR found = UO.FindType(0x0EED, -1, bag)
        UO.Print('Known gold item: ' + found)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- bag debe ser seleccionado previamente y el contenido debe ser conocido por el cliente.
- FindType recibe oro type, cualquier contenedor hue y serial. Un resultado vacío no prueba que el contenedor del servidor esté vacío.

### Consultar por separado disponibilidad y clasificación.

```vb
# Consultar por separado disponibilidad y clasificación.
#
# Comprueba el indicador Container en el tipo gráfico tiledata del elemento cargado.
#
# Integer 1: un artículo conocido tiene el atributo de contenedor en sus datos graphic. Integer 0 —
# no existe tal signo, el objeto es mobile, desconocido o eliminado. No es el número de cosas en
# contenedor, ni señal de una boca abierta ni confirmación de acceso al contenido.

SUB Main()
    # Exists y IsContainer responden preguntas diferentes sobre el mismo serial.
    # Si tiledata no es adecuado o aún no está disponible, la clasificación puede diferir de lo esperado; no
    # Úselo como control de derechos sobre el cofre.

    VAR bag = UO.GetSerial('backpack')
    VAR exists = UO.Exists(bag)
    VAR container = UO.IsContainer(bag)
    UO.Print('Loaded: ' + STR(exists))
    UO.Print('Container flag: ' + STR(container))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Exists y IsContainer responden preguntas diferentes sobre el mismo serial.
- Si tiledata no es adecuado o aún no está disponible, la clasificación puede diferir de lo esperado; no lo utilices como control de los derechos del cofre.

---

[ru](API-UO-IsContainer) · [en](API-UO-IsContainer-en) · [uk](API-UO-IsContainer-uk) · [de](API-UO-IsContainer-de) · [fr](API-UO-IsContainer-fr) · [it](API-UO-IsContainer-it) · [es](API-UO-IsContainer-es) · [zh-tw](API-UO-IsContainer-zh-tw) · [ja](API-UO-IsContainer-ja) · [ko](API-UO-IsContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
