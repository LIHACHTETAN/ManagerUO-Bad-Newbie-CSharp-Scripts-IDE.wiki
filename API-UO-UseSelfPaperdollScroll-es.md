# UO.UseSelfPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Utiliza el carácter actual, que normalmente revela paperdoll.

## Sintaxis exacta

```text
UO.UseSelfPaperdollScroll() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteClientApiCompatibility llama a bridge.UseObject(bridge.Self). No hay lectura o pulsación separada del elemento paperdoll; esta es una solicitud normal UseObject para self.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Utiliza el carácter actual, que normalmente revela paperdoll.

ExecuteClientApiCompatibility llama a bridge.UseObject(bridge.Self). No hay lectura o pulsación separada del elemento paperdoll; esta es una solicitud normal UseObject para self.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. UseObject

ExecuteClientApiCompatibility llama a bridge.UseObject(bridge.Self). No hay lectura o pulsación separada del elemento paperdoll; esta es una solicitud normal UseObject para self.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UseObject`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Utiliza el carácter actual, que normalmente revela paperdoll.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Utiliza el carácter actual, que normalmente revela paperdoll.

    # Utiliza el carácter actual, que normalmente revela paperdoll.
    UO.UseSelfPaperdollScroll()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Utiliza el carácter actual, que normalmente revela paperdoll.

### Opción explícita

```vb
# Opción explícita
#
# Utiliza el carácter actual, que normalmente revela paperdoll.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteClientApiCompatibility llama a bridge.UseObject(bridge.Self). Sin lectura separada
    # o presionando el elemento paperdoll; esta es una solicitud normal UseObject para self.

    # ExecuteClientApiCompatibility llama a bridge.UseObject(bridge.Self). No hay lectura o pulsación separada del elemento paperdoll; esta es una solicitud normal UseObject para self.
    If UO.Self() <> 0 Then
        UO.UseSelfPaperdollScroll()
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteClientApiCompatibility llama a bridge.UseObject(bridge.Self). No hay lectura o pulsación separada del elemento paperdoll; esta es una solicitud normal UseObject para self.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Utiliza el carácter actual, que normalmente revela paperdoll.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    UO.UseSelfPaperdollScroll()
    UO.Wait(500)
    UO.Print(UO.Name())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-UseSelfPaperdollScroll) · [en](API-UO-UseSelfPaperdollScroll-en) · [uk](API-UO-UseSelfPaperdollScroll-uk) · [de](API-UO-UseSelfPaperdollScroll-de) · [fr](API-UO-UseSelfPaperdollScroll-fr) · [it](API-UO-UseSelfPaperdollScroll-it) · [es](API-UO-UseSelfPaperdollScroll-es) · [zh-tw](API-UO-UseSelfPaperdollScroll-zh-tw) · [ja](API-UO-UseSelfPaperdollScroll-ja) · [ko](API-UO-UseSelfPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
