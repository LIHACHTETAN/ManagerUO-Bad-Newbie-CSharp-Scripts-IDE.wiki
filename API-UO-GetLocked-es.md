# UO.GetLocked

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba la parálisis de mobile.

## Sintaxis exacta

```text
UO.GetLocked(id:Any) -> Integer
```

## Parámetros

- `id` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. El argumento es necesario; para usted, pase self.
- `ObjID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. El argumento es necesario; para usted, pase self.
- `MobID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. El argumento es necesario; para usted, pase self.

## Devuelve

Integer 1: el mobile cargado tiene el atributo IsParalyzed. Integer 0: falta el atributo, el objeto no es mobile, es desconocido o eliminado. A pesar del nombre Locked, no se trata de un candado en el pecho, ni de un objeto asegurado ni de ningún motivo que impida el movimiento. Se lee la misma bandera que en Paralyzed.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.
- A pesar del nombre Locked, no se trata de un candado en el pecho, ni de un objeto asegurado ni de ningún motivo que impida el movimiento. Se lee la misma bandera que para Paralyzed.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetLocked

Comprueba la parálisis de mobile. En esta etapa se llama `GetLocked`. Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos. El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar. A pesar del nombre Locked, no se trata de un candado en el pecho, ni de un objeto asegurado ni de ningún motivo que impida el movimiento. Se lee la misma bandera que para Paralyzed.

```csharp
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetLocked`.

#### 2. GetLocked

El método `GetLocked` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLocked`.

Resultado del comando externo: Integer 1 - El mobile cargado tiene el atributo IsParalyzed. Integer 0: falta el atributo, el objeto no es mobile, es desconocido o eliminado. A pesar del nombre Locked, no se trata de un candado en el pecho, ni de un objeto asegurado ni de ningún motivo que impida el movimiento. Se lee la misma bandera que en Paralyzed.


## Ejemplos

### Comprueba tu propia condición

```vb
# Comprueba tu propia condición
#
# Comprueba la parálisis de mobile.
#
# Integer 1: el mobile cargado tiene el atributo IsParalyzed. Integer 0: falta el atributo, el
# objeto no es mobile, es desconocido o eliminado. A pesar del nombre Locked, no se trata de un
# candado en el pecho, ni de un objeto asegurado ni de ningún motivo que impida el movimiento.
# Se lee la misma bandera que en Paralyzed.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # El argumento self elige claramente su carácter. state - sólo 1/0.
    # A pesar del nombre Locked, no se trata de un candado en el pecho, ni de un objeto asegurado ni
    # de ningún motivo que impida el movimiento. Se lee la misma bandera que para Paralyzed.

    # El argumento self elige claramente su carácter. state - sólo 1/0.
    VAR state = UO.GetLocked('self')
    VAR paralyzed = UO.Paralyzed()
    UO.Print('GetLocked: ' + STR(state))
    UO.Print('Paralyzed: ' + STR(paralyzed))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El argumento self elige claramente su carácter. state - sólo 1/0.
- A pesar del nombre Locked, no se trata de un candado en el pecho, ni de un objeto asegurado ni de ningún motivo que impida el movimiento. Se lee la misma bandera que para Paralyzed.

### Marque el mobile seleccionado

```vb
# Marque el mobile seleccionado
#
# Comprueba la parálisis de mobile.
#
# Integer 1: el mobile cargado tiene el atributo IsParalyzed. Integer 0: falta el atributo, el
# objeto no es mobile, es desconocido o eliminado. A pesar del nombre Locked, no se trata de un
# candado en el pecho, ni de un objeto asegurado ni de ningún motivo que impida el movimiento.
# Se lee la misma bandera que en Paralyzed.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # IsNpc excluye elementos y objetos desconocidos. target almacena un serial, en lugar de un
    # enlace activo a un lasttarget cambiante.
    # El resultado se refiere al campo IsParalyzed. Los datos se actualizan solo después de que el
    # cliente recibe el estado apropiado.

    # IsNpc excluye elementos y objetos desconocidos. target almacena un serial, en lugar de un enlace activo a un lasttarget cambiante.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetLocked(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- IsNpc excluye elementos y objetos desconocidos. target almacena un serial, en lugar de un enlace activo a un lasttarget cambiante.
- El resultado se refiere al campo IsParalyzed. Los datos se actualizan solo después de que el cliente recibe el estado apropiado.

### Compara el estado antes y después de la pausa.

```vb
# Compara el estado antes y después de la pausa.
#
# Comprueba la parálisis de mobile.
#
# Integer 1: el mobile cargado tiene el atributo IsParalyzed. Integer 0: falta el atributo, el
# objeto no es mobile, es desconocido o eliminado. A pesar del nombre Locked, no se trata de un
# candado en el pecho, ni de un objeto asegurado ni de ningún motivo que impida el movimiento.
# Se lee la misma bandera que en Paralyzed.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # WAIT(500): pausa en milisegundos. Después, se comprueba por separado que mobile todavía
    # existe.
    # Se comparan dos fotografías. Es posible que se pierdan los cambios intermedios y esta no es
    # una suscripción continua a los eventos del servidor.

    # WAIT(500): pausa en milisegundos. Después, se comprueba por separado que mobile todavía existe.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.GetLocked(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetLocked(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- WAIT(500): pausa en milisegundos. Después, se comprueba por separado que mobile todavía existe.
- Se comparan dos fotografías. Es posible que se pierdan los cambios intermedios y esta no es una suscripción continua a los eventos del servidor.

---

[ru](API-UO-GetLocked) · [en](API-UO-GetLocked-en) · [uk](API-UO-GetLocked-uk) · [de](API-UO-GetLocked-de) · [fr](API-UO-GetLocked-fr) · [it](API-UO-GetLocked-it) · [es](API-UO-GetLocked-es) · [zh-tw](API-UO-GetLocked-zh-tw) · [ja](API-UO-GetLocked-ja) · [ko](API-UO-GetLocked-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
