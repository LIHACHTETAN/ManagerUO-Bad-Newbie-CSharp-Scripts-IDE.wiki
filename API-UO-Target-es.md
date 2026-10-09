# UO.Target

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cancela/establece el objetivo esperado o envía un paquete target explícito.

## Sintaxis exacta

```text
UO.Target() -> Unit
UO.Target(object:Any) -> Unit
UO.Target(targetKey:Any, target:Any) -> Unit
UO.Target(targetKey:Any, target:Any, targetType:Any, type:Any, x:Any, y:Any, z:Any) -> Unit
```

## Parámetros

- `object` — Un argumento: serial/alias se establece mediante WaitTargetObject. Sin argumentos - CancelTarget.
- `targetKey` — En los formularios 2/7 los argumentos Integer ID target solicitan, generalmente UO.TargetID(). Se envía directamente al paquete, no es keypress.
- `target` — Formulario 2: serial/alias o "lasttile". Formulario 7: objeto serial; "ground" deja serial=0.
- `targetType` — Solo formulario 7: tipo de protocolo target, generalmente objeto 0, 1 tile. Reducido a byte.
- `type` — Formulario 7 únicamente: graphic y coordenadas mundiales para tile/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para el conocido entity, bridge los reemplaza con los campos reales entity.
- `x` — Formulario 7 únicamente: graphic y coordenadas mundiales para tile/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para el conocido entity, bridge los reemplaza con los campos reales entity.
- `y` — Formulario 7 únicamente: graphic y coordenadas mundiales para tile/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para el conocido entity, bridge los reemplaza con los campos reales entity.
- `z` — Formulario 7 únicamente: graphic y coordenadas mundiales para tile/objeto desconocido; graphic/X/Y se reducen a ushort, Z a sbyte. Para el conocido entity, bridge los reemplaza con los campos reales entity.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Los formularios sin argumentos van a ExecuteLegacyManualAlias y administran la cola. Los formularios 2/7 llaman a Target directamente y envían Send_TargetObject, no la cola del siguiente objetivo.
- En el formato 2 "lasttile" toma graphic/X/Y/Z del objetivo tile guardado; su ausencia muestra un mensaje. Un alias de objeto desconocido también muestra un mensaje. El formulario 7 con targetType=0 intenta resolver serial; otros tipos dejan serial=0.
- Bridge.Target no comprueba la coincidencia activa de cursor/targetKey; pasar el actual ID. No utilice el antiguo key de la solicitud anterior. La llamada no espera a ser aceptada por el servidor.
- Las formas explícitas de 2/7 argumentos envían el paquete directamente: serial negativo pasa a 0, targetKey se convierte a uint; esta rama no borra el cursor/la cola local ni actualiza TicksTarget. TargetToObject/TargetToTile siguen otra ruta para el cursor activo del cliente.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Cancela/establece el objetivo esperado o envía un paquete target explícito.

Los formularios sin argumentos van a ExecuteLegacyManualAlias y administran la cola. Los formularios 2/7 llaman a Target directamente y envían Send_TargetObject, no la cola del siguiente objetivo.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. Target

Los formularios sin argumentos van a ExecuteLegacyManualAlias y administran la cola. Los formularios 2/7 llaman a Target directamente y envían Send_TargetObject, no la cola del siguiente objetivo.

En el formato 2 "lasttile" toma graphic/X/Y/Z del objetivo tile guardado; su ausencia muestra un mensaje. Un alias de objeto desconocido también muestra un mensaje. El formulario 7 con targetType=0 intenta resolver serial; otros tipos dejan serial=0.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Target`.

#### 3. Target

En el formato 2 "lasttile" toma graphic/X/Y/Z del objetivo tile guardado; su ausencia muestra un mensaje. Un alias de objeto desconocido también muestra un mensaje. El formulario 7 con targetType=0 intenta resolver serial; otros tipos dejan serial=0.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Target`.

Bridge.Target no comprueba la coincidencia activa de cursor/targetKey; pasar el actual ID. No utilice el antiguo key de la solicitud anterior. La llamada no espera a ser aceptada por el servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Cancela/establece el objetivo esperado o envía un paquete target explícito.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Cancela/establece el objetivo esperado o envía un paquete target explícito.

    # Cancela/establece el objetivo esperado o envía un paquete target explícito.
    UO.Target("self")
    UO.Print(UO.Waiting())
    UO.Target()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cancela/establece el objetivo esperado o envía un paquete target explícito.

### Opción explícita

```vb
# Opción explícita
#
# Cancela/establece el objetivo esperado o envía un paquete target explícito.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Los formularios sin argumentos van a ExecuteLegacyManualAlias y administran la cola. Formas 2/7
    # Llame a Target directamente y envíe Send_TargetObject, no la cola del siguiente objetivo.

    # Los formularios sin argumentos van a ExecuteLegacyManualAlias y administran la cola. Los formularios 2/7 llaman a Target directamente y envían Send_TargetObject, no la cola del siguiente objetivo.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "self")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Los formularios sin argumentos van a ExecuteLegacyManualAlias y administran la cola. Los formularios 2/7 llaman a Target directamente y envían Send_TargetObject, no la cola del siguiente objetivo.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Cancela/establece el objetivo esperado o envía un paquete target explícito.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge.Target no comprueba la coincidencia activa de cursor/targetKey; pasar el actual ID. no
    # Utilice el antiguo key de la solicitud anterior. La llamada no espera a ser aceptada por el servidor.

    # Bridge.Target no comprueba la coincidencia activa de cursor/targetKey; pasar el actual ID. No utilice el antiguo key de la solicitud anterior. La llamada no espera a ser aceptada por el servidor.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ())
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge.Target no comprueba la coincidencia activa de cursor/targetKey; pasar el actual ID. No utilice el antiguo key de la solicitud anterior. La llamada no espera a ser aceptada por el servidor.

---

[ru](API-UO-Target) · [en](API-UO-Target-en) · [uk](API-UO-Target-uk) · [de](API-UO-Target-de) · [fr](API-UO-Target-fr) · [it](API-UO-Target-it) · [es](API-UO-Target-es) · [zh-tw](API-UO-Target-zh-tw) · [ja](API-UO-Target-ja) · [ko](API-UO-Target-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
