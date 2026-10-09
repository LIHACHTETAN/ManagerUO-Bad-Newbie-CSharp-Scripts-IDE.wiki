# UO.UpdateObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita una actualización de un objeto ya cargado.

## Sintaxis exacta

```text
UO.UpdateObject(id:Any) -> Unit
```

## Parámetros

- `id` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `ObjID` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `serialOrName` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Para Mobile, se llama RequestMobileStatus(..., true), para Item - SingleClick. Si serial no está en ambas tablas locales, no se realiza ninguna acción. No se trata de descargar un objeto desconocido ni de confirmar una actualización.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. UpdateObject

Solicita una actualización de un objeto ya cargado.

Para Mobile, se llama RequestMobileStatus(..., true), para Item - SingleClick. Si serial no está en ambas tablas locales, no se realiza ninguna acción. No se trata de descargar un objeto desconocido ni de confirmar una actualización.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UpdateObject`.

#### 2. UpdateObject

Para Mobile, se llama RequestMobileStatus(..., true), para Item - SingleClick. Si serial no está en ambas tablas locales, no se realiza ninguna acción. No se trata de descargar un objeto desconocido ni de confirmar una actualización.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UpdateObject`.

Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita una actualización de un objeto ya cargado.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita una actualización de un objeto ya cargado.

    # Solicita una actualización de un objeto ya cargado.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita una actualización de un objeto ya cargado.

### Opción explícita

```vb
# Opción explícita
#
# Solicita una actualización de un objeto ya cargado.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Para Mobile, se llama RequestMobileStatus(..., true), para Item - SingleClick. Si serial
    # no está presente en ambas tablas locales, no hay acción. Esto no es cargar un objeto desconocido y
    # sin confirmación de actualización.

    # Para Mobile, se llama RequestMobileStatus(..., true), para Item - SingleClick. Si serial no está en ambas tablas locales, no se realiza ninguna acción. No se trata de descargar un objeto desconocido ni de confirmar una actualización.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Para Mobile, se llama RequestMobileStatus(..., true), para Item - SingleClick. Si serial no está en ambas tablas locales, no se realiza ninguna acción. No se trata de descargar un objeto desconocido ni de confirmar una actualización.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita una actualización de un objeto ya cargado.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; espera incorporada
    # sin confirmación.

    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists solo verifica la carga de objetos locales
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-UpdateObject) · [en](API-UO-UpdateObject-en) · [uk](API-UO-UpdateObject-uk) · [de](API-UO-UpdateObject-de) · [fr](API-UO-UpdateObject-fr) · [it](API-UO-UpdateObject-it) · [es](API-UO-UpdateObject-es) · [zh-tw](API-UO-UpdateObject-zh-tw) · [ja](API-UO-UpdateObject-ja) · [ko](API-UO-UpdateObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
