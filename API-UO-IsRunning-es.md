# UO.IsRunning

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba la bandera de ejecución en la última dirección conocida mobile.

## Sintaxis exacta

```text
UO.IsRunning(ObjID:Any) -> Integer
```

## Parámetros

- `id` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. El argumento es necesario; para usted, pase self.
- `ObjID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. El argumento es necesario; para usted, pase self.
- `MobID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. El argumento es necesario; para usted, pase self.

## Devuelve

Integer 1: el mobile cargado tiene el atributo Direction.Running. Integer 0: falta el atributo, el objeto no es mobile, es desconocido o eliminado. La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self utilice también Moving().

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.
- La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self también use Moving().

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Comprueba la bandera de ejecución en la última dirección conocida mobile.

Formularios registrados:
```text
UO.IsRunning(ObjID:Any) -> Integer
```

Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.

Fragmento probado C#:
```csharp
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetRun

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

Fragmento probado C#:
```csharp
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetRun`.

Integer 1: el mobile cargado tiene el atributo Direction.Running. Integer 0: falta el atributo, el objeto no es mobile, es desconocido o eliminado. La última bandera en marcha puede conservarse después de detenerse. Esta no es la actividad de la ruta, ni la velocidad ni el número de pasos restantes. Para mover self utilice también Moving().


## Ejemplos

### Comprueba tu propia condición

```vb
# Comprueba tu propia condición
#
# Comprueba la bandera de ejecución en la última dirección conocida mobile.
#
# Integer 1: el mobile cargado tiene el atributo Direction.Running. Integer 0 - signo
# falta, el objeto no es mobile, desconocido o eliminado. La última bandera de la carrera puede
# guardar después de detenerse. Esto no es actividad de ruta, ni velocidad ni cantidad.
# pasos restantes. Para mover self también use Moving().

SUB Main()
    # El argumento self elige claramente su carácter. state - sólo 1/0.
    # La última bandera en marcha puede conservarse después de detenerse. Esto no es actividad de ruta, no es velocidad.
    # y no el número de pasos restantes. Para mover self también use Moving().

    VAR state = UO.IsRunning('self')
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
# Integer 1: el mobile cargado tiene el atributo Direction.Running. Integer 0 - signo
# falta, el objeto no es mobile, desconocido o eliminado. La última bandera de la carrera puede
# guardar después de detenerse. Esto no es actividad de ruta, ni velocidad ni cantidad.
# pasos restantes. Para mover self también use Moving().

SUB Main()
    # IsNpc excluye elementos y objetos desconocidos. target guarda un serial, no un enlace activo
    # al cambiante lasttarget.
    # El resultado se refiere al campo Direction.Running. Los datos se actualizan solo después de recibirlos.
    # estado correspondiente por parte del cliente.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsRunning(target)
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
# Integer 1: el mobile cargado tiene el atributo Direction.Running. Integer 0 - signo
# falta, el objeto no es mobile, desconocido o eliminado. La última bandera de la carrera puede
# guardar después de detenerse. Esto no es actividad de ruta, ni velocidad ni cantidad.
# pasos restantes. Para mover self también use Moving().

SUB Main()
    # WAIT(500): pausa en milisegundos. Después, se comprueba por separado que mobile todavía existe.
    # Se comparan dos fotografías. Se pueden perder cambios intermedios y no es continuo.
    # suscripción a eventos del servidor.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsRunning(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsRunning(target)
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

[ru](API-UO-IsRunning) · [en](API-UO-IsRunning-en) · [uk](API-UO-IsRunning-uk) · [de](API-UO-IsRunning-de) · [fr](API-UO-IsRunning-fr) · [it](API-UO-IsRunning-it) · [es](API-UO-IsRunning-es) · [zh-tw](API-UO-IsRunning-zh-tw) · [ja](API-UO-IsRunning-ja) · [ko](API-UO-IsRunning-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
