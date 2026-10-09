# UO.Morph

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia localmente graphic del personaje actual.

## Sintaxis exacta

```text
UO.Morph(type:Integer) -> Unit
UO.Morph(type:String) -> Unit
```

## Parámetros

- `type` — Integer body graphic o la cadena type resuelta por ResolveType. 0 restaura el graphic guardado durante el primer Morph; un número distinto de cero se reduce a ushort.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge.Morph sin Player no cambia nada. La primera llamada almacena _originalGraphic y luego asigna Player.Graphic. Runtime actualiza ticksAnim=Timer incluso si falta Player.
- Esta es una apariencia local, no una transformación del servidor o un cambio en la raza/habilidades disponibles. Los valores fuera de ushort no son verificados por esta función bridge y se convierten en bits 16.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Morph

Cambia localmente graphic del personaje actual.

Bridge.Morph sin Player no cambia nada. La primera llamada almacena _originalGraphic y luego asigna Player.Graphic. Runtime actualiza ticksAnim=Timer incluso si falta Player.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Morph`.

#### 2. Morph

Bridge.Morph sin Player no cambia nada. La primera llamada almacena _originalGraphic y luego asigna Player.Graphic. Runtime actualiza ticksAnim=Timer incluso si falta Player.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Morph`.

Esta es una apariencia local, no una transformación del servidor o un cambio en la raza/habilidades disponibles. Los valores fuera de ushort no son verificados por esta función bridge y se convierten en bits 16.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Cambia localmente graphic del personaje actual.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Cambia localmente graphic del personaje actual.

    # Cambia localmente graphic del personaje actual.
    UO.Morph("0x0190")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cambia localmente graphic del personaje actual.

### Opción explícita

```vb
# Opción explícita
#
# Cambia localmente graphic del personaje actual.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge.Morph sin Player no cambia nada. Cuando se llama por primera vez, guarda _originalGraphic, luego
    # asigna Player.Graphic. Runtime actualiza ticksAnim=Timer incluso si falta Player.

    # Bridge.Morph sin Player no cambia nada. La primera llamada almacena _originalGraphic y luego asigna Player.Graphic. Runtime actualiza ticksAnim=Timer incluso si falta Player.
    UO.Morph(0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge.Morph sin Player no cambia nada. La primera llamada almacena _originalGraphic y luego asigna Player.Graphic. Runtime actualiza ticksAnim=Timer incluso si falta Player.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Cambia localmente graphic del personaje actual.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Esta es una apariencia local, no una transformación del servidor o un cambio en la raza/habilidades disponibles.
    # Esta función bridge no verifica los valores fuera de ushort y se convierten en bits 16.

    # Esta es una apariencia local, no una transformación del servidor o un cambio en la raza/habilidades disponibles. Los valores fuera de ushort no son verificados por esta función bridge y se convierten en bits 16.
    UO.Morph("0x0190")
    UO.Wait(500)
    UO.Morph(0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Esta es una apariencia local, no una transformación del servidor o un cambio en la raza/habilidades disponibles. Los valores fuera de ushort no son verificados por esta función bridge y se convierten en bits 16.

---

[ru](API-UO-Morph) · [en](API-UO-Morph-en) · [uk](API-UO-Morph-uk) · [de](API-UO-Morph-de) · [fr](API-UO-Morph-fr) · [it](API-UO-Morph-it) · [es](API-UO-Morph-es) · [zh-tw](API-UO-Morph-zh-tw) · [ja](API-UO-Morph-ja) · [ko](API-UO-Morph-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
