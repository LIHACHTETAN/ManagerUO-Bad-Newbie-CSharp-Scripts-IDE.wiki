# UO.UseOtherPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Utiliza del serial al bridge.UseObject especificado, generalmente desbloqueando un carácter paperdoll.

## Sintaxis exacta

```text
UO.UseOtherPaperdollScroll(ObjID:Any) -> Unit
```

## Parámetros

- `id` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `ObjID` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `serialOrName` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ObjID se refiere al carácter, no al botón de desplazamiento ID. La llamada no lee la estructura paperdoll y no espera a que se abra.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Utiliza del serial al bridge.UseObject especificado, generalmente desbloqueando un carácter paperdoll.

ObjID se refiere al carácter, no al botón de desplazamiento ID. La llamada no lee la estructura paperdoll y no espera a que se abra.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. UseObject

ObjID se refiere al carácter, no al botón de desplazamiento ID. La llamada no lee la estructura paperdoll y no espera a que se abra.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UseObject`.

Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Utiliza del serial al bridge.UseObject especificado, generalmente desbloqueando un carácter paperdoll.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Utiliza del serial al bridge.UseObject especificado, generalmente desbloqueando un carácter paperdoll.

    # Utiliza del serial al bridge.UseObject especificado, generalmente desbloqueando un carácter paperdoll.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Utiliza del serial al bridge.UseObject especificado, generalmente desbloqueando un carácter paperdoll.

### Opción explícita

```vb
# Opción explícita
#
# Utiliza del serial al bridge.UseObject especificado, generalmente desbloqueando un carácter paperdoll.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ObjID se refiere al carácter, no al botón de desplazamiento ID. La llamada no lee la estructura paperdoll y
    # no espera a que se abra.

    # ObjID se refiere al carácter, no al botón de desplazamiento ID. La llamada no lee la estructura paperdoll y no espera a que se abra.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ObjID se refiere al carácter, no al botón de desplazamiento ID. La llamada no lee la estructura paperdoll y no espera a que se abra.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Utiliza del serial al bridge.UseObject especificado, generalmente desbloqueando un carácter paperdoll.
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
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-UseOtherPaperdollScroll) · [en](API-UO-UseOtherPaperdollScroll-en) · [uk](API-UO-UseOtherPaperdollScroll-uk) · [de](API-UO-UseOtherPaperdollScroll-de) · [fr](API-UO-UseOtherPaperdollScroll-fr) · [it](API-UO-UseOtherPaperdollScroll-it) · [es](API-UO-UseOtherPaperdollScroll-es) · [zh-tw](API-UO-UseOtherPaperdollScroll-zh-tw) · [ja](API-UO-UseOtherPaperdollScroll-ja) · [ko](API-UO-UseOtherPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
