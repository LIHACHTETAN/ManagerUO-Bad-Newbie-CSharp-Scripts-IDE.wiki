# UO.IsWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba la postura de lucha de mobile.

## Sintaxis exacta

```text
UO.IsWarMode(ObjID:Any) -> Integer
```

## Parámetros

- `id` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. El argumento es necesario; para usted, pase self.
- `ObjID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. El argumento es necesario; para usted, pase self.
- `MobID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. El argumento es necesario; para usted, pase self.

## Devuelve

Integer 1: el mobile cargado tiene el atributo InWarMode. Integer 0: falta el atributo, el objeto no es mobile, es desconocido o eliminado. No te dice a quién está atacando el personaje ni activa el modo de combate. La lectura del modo externo se limita a los datos recibidos del servidor.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.
- No te dice a quién está atacando el personaje ni activa el modo de combate. La lectura del modo externo se limita a los datos recibidos del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Comprueba la postura de lucha de mobile.

Formularios registrados:
```text
UO.IsWarMode(ObjID:Any) -> Integer
```

Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.

Fragmento probado C#:
```csharp
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. WarMode

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

Fragmento probado C#:
```csharp
public void WarMode(int mode) => bridge.WarMode(mode);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WarMode`.

#### 3. WarMode

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

No te dice a quién está atacando el personaje ni activa el modo de combate. La lectura del modo externo se limita a los datos recibidos del servidor.

Fragmento probado C#:
```csharp
public int WarMode() => bridge.WarMode();
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WarMode`.

#### 4. IsWarMode

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

No te dice a quién está atacando el personaje ni activa el modo de combate. La lectura del modo externo se limita a los datos recibidos del servidor.

Fragmento probado C#:
```csharp
public int IsWarMode(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsWarMode`.

#### 5. WarMode

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

No te dice a quién está atacando el personaje ni activa el modo de combate. La lectura del modo externo se limita a los datos recibidos del servidor.

Fragmento probado C#:
```csharp
public void WarMode(int mode) => Invoke(() =>
        {
            if (_world.Player != null && _world.Player.InWarMode != (mode != 0))
            {
                GameActions.ToggleWarMode(_world.Player);
            }
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WarMode`.

#### 6. WarMode

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

No te dice a quién está atacando el personaje ni activa el modo de combate. La lectura del modo externo se limita a los datos recibidos del servidor.

Fragmento probado C#:
```csharp
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WarMode`.

Integer 1: el mobile cargado tiene el atributo InWarMode. Integer 0: falta el atributo, el objeto no es mobile, es desconocido o eliminado. No te dice a quién está atacando el personaje ni activa el modo de combate. La lectura del modo externo se limita a los datos recibidos del servidor.


## Ejemplos

### Comprueba tu propia condición

```vb
# Comprueba tu propia condición
#
# Comprueba la postura de lucha de mobile.
#
# Integer 1: el mobile cargado tiene el atributo InWarMode. Integer 0 - sin señales,
# el objeto no es mobile, desconocido o eliminado. No dice a quién está atacando el personaje o
# Activa el modo combate. La lectura del modo externo se limita a los datos recibidos del servidor.

SUB Main()
    # El argumento self elige claramente su carácter. state - sólo 1/0.
    # No te dice a quién está atacando el personaje ni activa el modo de combate. Leer el modo de otra persona
    # limitado por los datos recibidos del servidor.

    VAR state = UO.IsWarMode('self')
    IF state THEN
        UO.Print('Combat stance is active')
    ELSE
        UO.Print('Combat stance is inactive')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El argumento self elige claramente su carácter. state - sólo 1/0.
- No te dice a quién está atacando el personaje ni activa el modo de combate. La lectura del modo externo se limita a los datos recibidos del servidor.

### Marque el mobile seleccionado

```vb
# Marque el mobile seleccionado
#
# Comprueba la postura de lucha de mobile.
#
# Integer 1: el mobile cargado tiene el atributo InWarMode. Integer 0 - sin señales,
# el objeto no es mobile, desconocido o eliminado. No dice a quién está atacando el personaje o
# Activa el modo combate. La lectura del modo externo se limita a los datos recibidos del servidor.

SUB Main()
    # IsNpc excluye elementos y objetos desconocidos. target guarda un serial, no un enlace activo
    # al cambiante lasttarget.
    # El resultado se refiere al campo InWarMode. Los datos se actualizan solo después de recibirlos.
    # estado correspondiente por parte del cliente.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsWarMode(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- IsNpc excluye elementos y objetos desconocidos. target almacena un serial, en lugar de un enlace activo a un lasttarget cambiante.
- El resultado se refiere al campo InWarMode. Los datos se actualizan solo después de que el cliente recibe el estado apropiado.

### Compara el estado antes y después de la pausa.

```vb
# Compara el estado antes y después de la pausa.
#
# Comprueba la postura de lucha de mobile.
#
# Integer 1: el mobile cargado tiene el atributo InWarMode. Integer 0 - sin señales,
# el objeto no es mobile, desconocido o eliminado. No dice a quién está atacando el personaje o
# Activa el modo combate. La lectura del modo externo se limita a los datos recibidos del servidor.

SUB Main()
    # WAIT(500): pausa en milisegundos. Después, se comprueba por separado que mobile todavía existe.
    # Se comparan dos fotografías. Se pueden perder cambios intermedios y no es continuo.
    # suscripción a eventos del servidor.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsWarMode(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsWarMode(target)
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

[ru](API-UO-IsWarMode) · [en](API-UO-IsWarMode-en) · [uk](API-UO-IsWarMode-uk) · [de](API-UO-IsWarMode-de) · [fr](API-UO-IsWarMode-fr) · [it](API-UO-IsWarMode-it) · [es](API-UO-IsWarMode-es) · [zh-tw](API-UO-IsWarMode-zh-tw) · [ja](API-UO-IsWarMode-ja) · [ko](API-UO-IsWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
