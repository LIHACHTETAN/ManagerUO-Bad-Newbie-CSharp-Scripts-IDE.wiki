# UO.GumpAutoTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Asigna una vez el valor al primer control coincidente de un gump del servidor; si falta, conserva una acción pendiente.

## Sintaxis exacta

```text
UO.GumpAutoTextEntry(TextEntryID:Any, Value:Any) -> Unit
```

## Parámetros

- `TextEntryID` — Integer — ID exacto del tipo de control correspondiente. No es índice, GumpID ni serial de ventana. 0 es un ID normal, sin selección automática del primer control.
- `Value` — String — texto del campo; una cadena vacía lo borra. Se mantienen sus restricciones de longitud y caracteres.

## Devuelve

Unit — no devuelve ningún valor: ni éxito, ni valor nuevo, ni confirmación del servidor.

## Comportamiento

- Revisa ventanas existentes en el orden actual de la interfaz y después diseños recibidos o reconstruidos del servidor. El primer tipo e ID coincidente consume la acción. Para una ventana concreta use NumGump* con índice.
- Los campos pendientes se rellenan antes de las respuestas automáticas. Repetir tipo e ID en el mismo script sustituye un valor aún pendiente. El cliente admite 1024 campos pendientes; superar el límite causa un error de script.
- El final normal de una rutina conserva sus acciones. Cancelar su propietario o Terminate con su nombre las elimina; TerminateAll elimina todas, incluidas las de rutinas terminadas. Cambiar de mundo vacía la cola. No se guardan en el perfil.
- El campo puede recortar o rechazar el texto; encontrar el control consume igualmente la acción. El comando no envía respuesta de botón ni espera al servidor. Verifique el texto con GetGumpInfo/NumGumpTextEntry.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Establece el valor del elemento una vez en el primer servidor adecuado; si el elemento aún no existe, guarda la espera.

Formularios registrados:
```text
UO.GumpAutoTextEntry(TextEntryID:Any, Value:Any) -> Unit
```

Primero verifica las ventanas existentes en el orden de la interfaz actual, luego los diseños de servidor nuevos o actualizados. Se dispara una vez en la primera coincidencia de tipo y ID. Para una ventana específica, utilice NumGump* con un índice.

Fragmento probado C#:
```csharp
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. QueueGumpControl

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Todos los campos pendientes se aplican antes de las respuestas automáticas de los botones. La repetición del mismo tipo y ID en un script reemplaza el valor que aún no se ha ejecutado. Límite: campos de cliente pendientes 1024; exceder causa un error de secuencia de comandos.

Fragmento probado C#:
```csharp
private void QueueGumpControl(string kind, int id, string value)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpControl(kind, id, value);
            else bridge.SetGumpValue(-1, kind, id, value);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `QueueGumpControl`.

#### 3. SetGumpValue

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La finalización normal del procedimiento ahorra la espera. Cancelar al propietario o Terminate con su nombre elimina sus expectativas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.

Fragmento probado C#:
```csharp
public void SetGumpValue(int gumpId, string identifier, int key, string state)
        {
            if (TrySetGumpValue(gumpId, identifier, key, state) == 0)
                Error($"UO.SetGump: no matching {identifier} control in gump {gumpId}");
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetGumpValue`.

Unit: no devuelve nada: ni éxito, ni un nuevo valor, ni confirmación del servidor.


## Ejemplos

### Rellenar un control abierto

```vb
# Rellenar un control abierto
#
# Asigna una vez el valor al primer control coincidente de un gump del servidor; si falta,
# conserva una acción pendiente.
#
# Unit — no devuelve ningún valor: ni éxito, ni valor nuevo, ni confirmación del servidor.

SUB Main()
    # 33 es un ID de ejemplo: cámbielo por el ID real de InfoGump. El segundo argumento es el valor.
    # Si falta el control, la acción queda pendiente.

    UO.GumpAutoTextEntry(33, '500')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 33 es un ID de ejemplo: cámbielo por el ID real de InfoGump. El segundo argumento es el valor. Si falta el control, la acción queda pendiente.

### Rellenar antes de abrir

```vb
# Rellenar antes de abrir
#
# Asigna una vez el valor al primer control coincidente de un gump del servidor; si falta,
# conserva una acción pendiente.
#
# Unit — no devuelve ningún valor: ni éxito, ni valor nuevo, ni confirmación del servidor.

SUB Main()
    # 33 es el ID del control, 100 un ButtonID de confirmación de ejemplo y 0x40001234 el serial del
    # objeto que abre el formulario. Sustituya los tres. El campo se rellena antes de responder
    # aunque la ventana llegue después.

    UO.GumpAutoTextEntry(33, '500')
    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 33 es el ID del control, 100 un ButtonID de confirmación de ejemplo y 0x40001234 el serial del objeto que abre el formulario. Sustituya los tres. El campo se rellena antes de responder aunque la ventana llegue después.

### Sustituir un valor pendiente

```vb
# Sustituir un valor pendiente
#
# Asigna una vez el valor al primer control coincidente de un gump del servidor; si falta,
# conserva una acción pendiente.
#
# Unit — no devuelve ningún valor: ni éxito, ni valor nuevo, ni confirmación del servidor.

SUB Main()
    # Ambas llamadas usan ID 33. Si aún no llegó el control, queda el último valor. Si está abierto,
    # ambos cambios se realizan de inmediato en orden de llamada.

    UO.GumpAutoTextEntry(33, '500')
    UO.GumpAutoTextEntry(33, '')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ambas llamadas usan ID 33. Si aún no llegó el control, queda el último valor. Si está abierto, ambos cambios se realizan de inmediato en orden de llamada.

---

[ru](API-UO-GumpAutoTextEntry) · [en](API-UO-GumpAutoTextEntry-en) · [uk](API-UO-GumpAutoTextEntry-uk) · [de](API-UO-GumpAutoTextEntry-de) · [fr](API-UO-GumpAutoTextEntry-fr) · [it](API-UO-GumpAutoTextEntry-it) · [es](API-UO-GumpAutoTextEntry-es) · [zh-tw](API-UO-GumpAutoTextEntry-zh-tw) · [ja](API-UO-GumpAutoTextEntry-ja) · [ko](API-UO-GumpAutoTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
