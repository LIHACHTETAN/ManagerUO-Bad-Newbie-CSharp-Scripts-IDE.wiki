# UO.UseWorldObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Resuelve serialOrName hasta GetObject y llama a UseObject. El nombre de la cadena es un alias de objeto, no el nombre graphic/type.

## Sintaxis exacta

```text
UO.UseWorldObject(serialOrName:Any) -> Unit
```

## Parámetros

- `id` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `ObjID` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `serialOrName` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- En metadata registrado directamente a UserObject. Este es un uso normal de serial, sin buscar en todo el mundo del servidor.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. UserObject

Resuelve serialOrName hasta GetObject y llama a UseObject. El nombre de la cadena es un alias de objeto, no el nombre graphic/type.

En metadata registrado directamente a UserObject. Este es un uso normal de serial, sin buscar en todo el mundo del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UserObject`.

#### 2. UseObject

En metadata registrado directamente a UserObject. Este es un uso normal de serial, sin buscar en todo el mundo del servidor.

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
        UO.UseWorldObject(id)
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
    # En metadata registrado directamente a UserObject. Este es un uso normal de serial, no una búsqueda.
    # en todo el mundo del servidor.

    # En metadata registrado directamente a UserObject. Este es un uso normal de serial, sin buscar en todo el mundo del servidor.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseWorldObject(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En metadata registrado directamente a UserObject. Este es un uso normal de serial, sin buscar en todo el mundo del servidor.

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
        UO.UseWorldObject(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-UseWorldObject) · [en](API-UO-UseWorldObject-en) · [uk](API-UO-UseWorldObject-uk) · [de](API-UO-UseWorldObject-de) · [fr](API-UO-UseWorldObject-fr) · [it](API-UO-UseWorldObject-it) · [es](API-UO-UseWorldObject-es) · [zh-tw](API-UO-UseWorldObject-zh-tw) · [ja](API-UO-UseWorldObject-ja) · [ko](API-UO-UseWorldObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
