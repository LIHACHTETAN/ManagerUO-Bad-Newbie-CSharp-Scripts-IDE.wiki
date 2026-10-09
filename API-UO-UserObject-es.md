# UO.UserObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Resuelve serialOrName hasta GetObject y llama a UseObject. El nombre de la cadena es un alias de objeto, no el nombre graphic/type.

## Sintaxis exacta

```text
UO.UserObject(serialOrName:Any) -> Unit
```

## Parámetros

- `id` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `ObjID` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `serialOrName` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Misma ruta de uso que UO.UseWorldObject. El comando no crea un objeto personalizado y no agrega el nombre AddObject.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. UserObject

Resuelve serialOrName hasta GetObject y llama a UseObject. El nombre de la cadena es un alias de objeto, no el nombre graphic/type.

Misma ruta de uso que UO.UseWorldObject. El comando no crea un objeto personalizado y no agrega el nombre AddObject.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UserObject`.

#### 2. UseObject

Misma ruta de uso que UO.UseWorldObject. El comando no crea un objeto personalizado y no agrega el nombre AddObject.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UseObject`.

Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Resuelve serialOrName hasta GetObject y llama a UseObject. El nombre de la cadena es un alias de objeto, no
# nombre graphic/type.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Resuelve serialOrName hasta GetObject y llama a UseObject. El nombre de la cadena es un alias de objeto, no
    # nombre graphic/type.

    # Resuelve serialOrName hasta GetObject y llama a UseObject. El nombre de la cadena es un alias de objeto, no el nombre graphic/type.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UserObject(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Resuelve serialOrName hasta GetObject y llama a UseObject. El nombre de la cadena es un alias de objeto, no el nombre graphic/type.

### Opción explícita

```vb
# Opción explícita
#
# Resuelve serialOrName hasta GetObject y llama a UseObject. El nombre de la cadena es un alias de objeto, no
# nombre graphic/type.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Misma ruta de uso que UO.UseWorldObject. El comando no crea un objeto personalizado y
    # no agrega el nombre AddObject.

    # Misma ruta de uso que UO.UseWorldObject. El comando no crea un objeto personalizado y no agrega el nombre AddObject.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UserObject(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Misma ruta de uso que UO.UseWorldObject. El comando no crea un objeto personalizado y no agrega el nombre AddObject.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Resuelve serialOrName hasta GetObject y llama a UseObject. El nombre de la cadena es un alias de objeto, no
# nombre graphic/type.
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
        UO.UserObject(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-UserObject) · [en](API-UO-UserObject-en) · [uk](API-UO-UserObject-uk) · [de](API-UO-UserObject-de) · [fr](API-UO-UserObject-fr) · [it](API-UO-UserObject-it) · [es](API-UO-UserObject-es) · [zh-tw](API-UO-UserObject-zh-tw) · [ja](API-UO-UserObject-ja) · [ko](API-UO-UserObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
