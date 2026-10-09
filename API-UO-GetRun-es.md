# UO.GetRun

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba la bandera de ejecución en la última dirección conocida mobile.

## Sintaxis exacta

```text
UO.GetRun() -> Integer
UO.GetRun(id:Any) -> Integer
```

## Parámetros

- `id` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. GetRun también tiene un formulario GetRun() para self.
- `ObjID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. GetRun también tiene un formulario GetRun() para self.
- `MobID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. GetRun también tiene un formulario GetRun() para self.

## Devuelve

Integer 1: el mobile cargado tiene el atributo Direction.Running. Integer 0: falta el atributo, el objeto no es mobile, es desconocido o eliminado. La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self utilice también Moving().

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.
- La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self también use Moving().

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetRun

Comprueba la bandera de ejecución en la última dirección conocida mobile. En esta etapa se llama `GetRun`. Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos. El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar. La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self también utilice Moving().

```csharp
public int GetRun() => bridge.GetRun(bridge.Self);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetRun`.

#### 2. GetRun

El método `GetRun` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetRun`.

```csharp
public int GetRun(InjectionValue id) => bridge.GetRun(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetRun`.

#### 3. GetRun

El método `GetRun` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetRun`.

Resultado del comando externo: Integer 1 - El mobile cargado tiene el atributo Direction.Running. Integer 0: falta el atributo, el objeto no es mobile, es desconocido o eliminado. La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self utilice también Moving().


## Ejemplos

### Comprueba tu propia condición

```vb
# Comprueba tu propia condición
#
# Comprueba la bandera de ejecución en la última dirección conocida mobile.
#
# Integer 1: el mobile cargado tiene el atributo Direction.Running. Integer 0: falta el
# atributo, el objeto no es mobile, es desconocido o eliminado. La última bandera en marcha
# puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni
# el número de pasos restantes. Para mover self utilice también Moving().
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # El argumento self elige claramente su carácter. state - sólo 1/0.
    # La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de
    # la ruta, ni la velocidad ni el número de pasos restantes. Para mover self también use
    # Moving().

    # El argumento self elige claramente su carácter. state - sólo 1/0.
    VAR state = UO.GetRun('self')
    VAR moving = UO.Moving()
    UO.Print('Running flag: ' + STR(state))
    UO.Print('Self movement active: ' + STR(moving))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El argumento self elige claramente su carácter. state - sólo 1/0.
- La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self también use Moving().

### Marque el mobile seleccionado

```vb
# Marque el mobile seleccionado
#
# Comprueba la bandera de ejecución en la última dirección conocida mobile.
#
# Integer 1: el mobile cargado tiene el atributo Direction.Running. Integer 0: falta el
# atributo, el objeto no es mobile, es desconocido o eliminado. La última bandera en marcha
# puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni
# el número de pasos restantes. Para mover self utilice también Moving().
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # IsNpc excluye elementos y objetos desconocidos. target almacena un serial, en lugar de un
    # enlace activo a un lasttarget cambiante.
    # El resultado se refiere al campo Direction.Running. Los datos se actualizan solo después de
    # que el cliente recibe el estado apropiado.

    # IsNpc excluye elementos y objetos desconocidos. target almacena un serial, en lugar de un enlace activo a un lasttarget cambiante.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetRun(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- IsNpc excluye elementos y objetos desconocidos. target almacena un serial, en lugar de un enlace activo a un lasttarget cambiante.
- El resultado se refiere al campo Direction.Running. Los datos se actualizan solo después de que el cliente recibe el estado apropiado.

### Compara el estado antes y después de la pausa.

```vb
# Compara el estado antes y después de la pausa.
#
# Comprueba la bandera de ejecución en la última dirección conocida mobile.
#
# Integer 1: el mobile cargado tiene el atributo Direction.Running. Integer 0: falta el
# atributo, el objeto no es mobile, es desconocido o eliminado. La última bandera en marcha
# puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni
# el número de pasos restantes. Para mover self utilice también Moving().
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
        VAR before = UO.GetRun(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetRun(target)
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

[ru](API-UO-GetRun) · [en](API-UO-GetRun-en) · [uk](API-UO-GetRun-uk) · [de](API-UO-GetRun-de) · [fr](API-UO-GetRun-fr) · [it](API-UO-GetRun-it) · [es](API-UO-GetRun-es) · [zh-tw](API-UO-GetRun-zh-tw) · [ja](API-UO-GetRun-ja) · [ko](API-UO-GetRun-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
