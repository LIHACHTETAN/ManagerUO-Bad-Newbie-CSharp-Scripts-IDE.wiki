# UO.IsObjectExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba la presencia de un objeto no eliminado en el mundo local del cliente.

## Sintaxis exacta

```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

## Parámetros

- `id` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo.
- `ObjID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo.

## Devuelve

Integer 1 - serial ahora se resuelve en un elemento cargado o mobile. Integer 0: el cliente desconoce el objeto, lo ha eliminado o no se ha establecido el alias. Esta no es una respuesta del servidor sobre la existencia de un objeto: un elemento fuera del área visible puede existir en el servidor y dar 0 aquí.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Comprueba la presencia de un objeto no eliminado en el mundo local del cliente.

Formularios registrados:
```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.

Fragmento probado C#:
```csharp
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. Exists

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

Fragmento probado C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Exists`.

Integer 1 - serial ahora se resuelve en un elemento cargado o mobile. Integer 0: el cliente desconoce el objeto, lo ha eliminado o no se ha establecido el alias. Esta no es una respuesta del servidor sobre la existencia de un objeto: un elemento fuera del área visible puede existir en el servidor y dar 0 aquí.


## Ejemplos

### Consultar si hay mochila disponible

```vb
# Consultar si hay mochila disponible
#
# Comprueba la presencia de un objeto no eliminado en el mundo local del cliente.
#
# Integer 1 - serial ahora se resuelve en un elemento cargado o mobile. Integer 0 - objeto
# desconocido para el cliente, eliminado o alias no instalado. Esta no es una respuesta del servidor sobre la existencia.
# objeto: un objeto fuera del área visible puede existir en el servidor y proporcione 0 aquí.

SUB Main()
    # El argumento backpack es un alias de la mochila serial de tu propio personaje.
    # 1 no significa que el contenido de la mochila ya haya sido recibido en su totalidad o que haya sido abierta.

    VAR present = UO.IsObjectExists('backpack')
    IF present THEN
        UO.Print('Backpack is loaded')
    ELSE
        UO.Print('Backpack is unavailable')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El argumento backpack es un alias de la mochila serial de tu propio personaje.
- 1 no significa que el contenido de la mochila ya haya sido recibido en su totalidad o que haya sido abierta.

### Vuelva a verificar el serial guardado

```vb
# Vuelva a verificar el serial guardado
#
# Comprueba la presencia de un objeto no eliminado en el mundo local del cliente.
#
# Integer 1 - serial ahora se resuelve en un elemento cargado o mobile. Integer 0 - objeto
# desconocido para el cliente, eliminado o alias no instalado. Esta no es una respuesta del servidor sobre la existencia.
# objeto: un objeto fuera del área visible puede existir en el servidor y proporcione 0 aquí.

SUB Main()
    # target almacena el serial específico. El nuevo valor lasttarget no lo sustituirá.
    # Después de una pausa de 500 ms, el objeto podría perder la visibilidad, por lo que se vuelve a realizar la verificación.

    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.IsObjectExists(target) THEN
        UO.Print(UO.GetName(target))
    ELSE
        UO.Print('Saved target is no longer loaded')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- target almacena el serial específico. El nuevo valor lasttarget no lo sustituirá.
- Después de una pausa de 500 ms, el objeto podría perder la visibilidad, por lo que se vuelve a realizar la verificación.

### Distinguir el formato ID de la presencia de un objeto

```vb
# Distinguir el formato ID de la presencia de un objeto
#
# Comprueba la presencia de un objeto no eliminado en el mundo local del cliente.
#
# Integer 1 - serial ahora se resuelve en un elemento cargado o mobile. Integer 0 - objeto
# desconocido para el cliente, eliminado o alias no instalado. Esta no es una respuesta del servidor sobre la existencia.
# objeto: un objeto fuera del área visible puede existir en el servidor y proporcione 0 aquí.

SUB Main()
    # GetSerial formatea el número 1073746484 como 0x40001234 incluso si no hay ningún objeto.
    # Sólo la siguiente verificación informa la presencia de este serial en el mundo local actual.

    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.IsObjectExists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetSerial formatea el número 1073746484 como 0x40001234 incluso si no hay ningún objeto.
- Sólo la siguiente verificación informa la presencia de este serial en el mundo local actual.

---

[ru](API-UO-IsObjectExists) · [en](API-UO-IsObjectExists-en) · [uk](API-UO-IsObjectExists-uk) · [de](API-UO-IsObjectExists-de) · [fr](API-UO-IsObjectExists-fr) · [it](API-UO-IsObjectExists-it) · [es](API-UO-IsObjectExists-es) · [zh-tw](API-UO-IsObjectExists-zh-tw) · [ja](API-UO-IsObjectExists-ja) · [ko](API-UO-IsObjectExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
