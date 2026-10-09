# UO.Exists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba la presencia de un objeto no eliminado en el mundo local del cliente.

## Sintaxis exacta

```text
UO.Exists(id:Integer) -> Integer
UO.Exists(id:String) -> Integer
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

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. Exists

Comprueba la presencia de un objeto no eliminado en el mundo local del cliente. Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos. El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

```csharp
public int Exists(string id) => Exists(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Exists`.

#### 2. Exists

El método `Exists` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Exists`.

```csharp
public int Exists(int id) => bridge.Exists(id);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Exists`.

#### 3. Exists

El método `Exists` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Exists`.

Resumen del comando externo: Integer 1 - serial ahora se resuelve en el elemento cargado o mobile. Integer 0: el cliente desconoce el objeto, lo ha eliminado o no se ha establecido el alias. Esta no es una respuesta del servidor sobre la existencia de un objeto: un elemento fuera del área visible puede existir en el servidor y dar 0 aquí.


## Ejemplos

### Consultar si hay mochila disponible

```vb
# Consultar si hay mochila disponible
#
# Comprueba la presencia de un objeto no eliminado en el mundo local del cliente.
#
# Integer 1 - serial ahora se resuelve en un elemento cargado o mobile. Integer 0: el cliente
# desconoce el objeto, lo ha eliminado o no se ha establecido el alias. Esta no es una respuesta
# del servidor sobre la existencia de un objeto: un elemento fuera del área visible puede
# existir en el servidor y dar 0 aquí.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # El argumento backpack es un alias de la mochila serial de tu propio personaje.
    # 1 no significa que el contenido de la mochila ya haya sido recibido en su totalidad o que haya
    # sido abierta.

    # El argumento backpack es un alias de la mochila serial de tu propio personaje.
    VAR present = UO.Exists('backpack')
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
# Integer 1 - serial ahora se resuelve en un elemento cargado o mobile. Integer 0: el cliente
# desconoce el objeto, lo ha eliminado o no se ha establecido el alias. Esta no es una respuesta
# del servidor sobre la existencia de un objeto: un elemento fuera del área visible puede
# existir en el servidor y dar 0 aquí.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # target almacena el serial específico. El nuevo valor lasttarget no lo sustituirá.
    # Después de una pausa de 500 ms, el objeto podría perder la visibilidad, por lo que se vuelve a
    # realizar la verificación.

    # target almacena el serial específico. El nuevo valor lasttarget no lo sustituirá.
    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.Exists(target) THEN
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
# Integer 1 - serial ahora se resuelve en un elemento cargado o mobile. Integer 0: el cliente
# desconoce el objeto, lo ha eliminado o no se ha establecido el alias. Esta no es una respuesta
# del servidor sobre la existencia de un objeto: un elemento fuera del área visible puede
# existir en el servidor y dar 0 aquí.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # GetSerial formatea el número 1073746484 como 0x40001234 incluso si no hay ningún objeto.
    # Sólo la siguiente verificación informa la presencia de este serial en el mundo local actual.

    # GetSerial formatea el número 1073746484 como 0x40001234 incluso si no hay ningún objeto.
    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.Exists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetSerial formatea el número 1073746484 como 0x40001234 incluso si no hay ningún objeto.
- Sólo la siguiente verificación informa la presencia de este serial en el mundo local actual.

---

[ru](API-UO-Exists) · [en](API-UO-Exists-en) · [uk](API-UO-Exists-uk) · [de](API-UO-Exists-de) · [fr](API-UO-Exists-fr) · [it](API-UO-Exists-it) · [es](API-UO-Exists-es) · [zh-tw](API-UO-Exists-zh-tw) · [ja](API-UO-Exists-ja) · [ko](API-UO-Exists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
