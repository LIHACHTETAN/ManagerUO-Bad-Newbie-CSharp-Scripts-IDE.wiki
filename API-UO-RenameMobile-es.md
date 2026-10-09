# UO.RenameMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita un cambio de nombre de personaje/mascota.

## Sintaxis exacta

```text
UO.RenameMobile(MobID:Any, NewName:Any) -> Unit
```

## Parámetros

- `mobile` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `MobID` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `newName` — Envíe mensajes de texto a través de ToString; guardado como transmitido.
- `NewName` — Envíe mensajes de texto a través de ToString; guardado como transmitido.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- El orden es serial, luego el nuevo nombre. Bridge.RenameMobile llama a GameActions.Rename(serial, name). API no verifica CanChangeName y no cambia el propio Name local.
- El servidor verifica el permiso para cambiar el nombre. Para mascotas, marque primero MobileCanBeRenamed; la solicitud no garantiza la aceptación del nombre.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita un cambio de nombre de personaje/mascota.

El orden es serial, luego el nuevo nombre. Bridge.RenameMobile llama a GameActions.Rename(serial, name). API no verifica CanChangeName y no cambia el propio Name local.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. RenameMobile

El orden es serial, luego el nuevo nombre. Bridge.RenameMobile llama a GameActions.Rename(serial, name). API no verifica CanChangeName y no cambia el propio Name local.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RenameMobile`.

El servidor verifica el permiso para cambiar el nombre. Para mascotas, marque primero MobileCanBeRenamed; la solicitud no garantiza la aceptación del nombre.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita un cambio de nombre de personaje/mascota.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita un cambio de nombre de personaje/mascota.

    # Solicita un cambio de nombre de personaje/mascota.
    Dim id = UO.GetSerial("lasttarget")
    If UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Companion")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita un cambio de nombre de personaje/mascota.

### Opción explícita

```vb
# Opción explícita
#
# Solicita un cambio de nombre de personaje/mascota.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # El orden es serial, luego el nuevo nombre. Bridge.RenameMobile llama a GameActions.Rename(serial,
    # name). API no verifica CanChangeName y no cambia el propio Name local.

    # El orden es serial, luego el nuevo nombre. Bridge.RenameMobile llama a GameActions.Rename(serial, name). API no verifica CanChangeName y no cambia el propio Name local.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) And UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Guardian")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El orden es serial, luego el nuevo nombre. Bridge.RenameMobile llama a GameActions.Rename(serial, name). API no verifica CanChangeName y no cambia el propio Name local.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita un cambio de nombre de personaje/mascota.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # El servidor verifica el permiso para cambiar el nombre. Para mascotas, marque primero MobileCanBeRenamed;
    # la solicitud no garantiza la aceptación del nombre.

    # El servidor verifica el permiso para cambiar el nombre. Para mascotas, marque primero MobileCanBeRenamed; la solicitud no garantiza la aceptación del nombre.
    RenamePet(UO.GetSerial("lasttarget"), "Companion")
End Sub

Sub RenamePet(id, name)
    # La verificación de atributos locales permite enviar la solicitud
    If UO.MobileCanBeRenamed(id) And Len(name) > 0 Then
        UO.RenameMobile(id, name)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El servidor verifica el permiso para cambiar el nombre. Para mascotas, marque primero MobileCanBeRenamed; la solicitud no garantiza la aceptación del nombre.

---

[ru](API-UO-RenameMobile) · [en](API-UO-RenameMobile-en) · [uk](API-UO-RenameMobile-uk) · [de](API-UO-RenameMobile-de) · [fr](API-UO-RenameMobile-fr) · [it](API-UO-RenameMobile-it) · [es](API-UO-RenameMobile-es) · [zh-tw](API-UO-RenameMobile-zh-tw) · [ja](API-UO-RenameMobile-ja) · [ko](API-UO-RenameMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
