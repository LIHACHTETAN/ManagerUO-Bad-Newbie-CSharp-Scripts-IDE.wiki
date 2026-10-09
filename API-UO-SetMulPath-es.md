# UO.SetMulPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Guarda la cadena de ruta mulPath en runtime.

## Sintaxis exacta

```text
UO.SetMulPath(pathValue:Any) -> Unit
```

## Parámetros

- `pathValue` — Envíe mensajes de texto a través de ToString; guardado como transmitido.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Asigna mulPath = ToString o una cadena vacía. El archivo no se abre, los datos del mapa no se recargan y esta función no verifica la disponibilidad de la ruta.
- Este es el almacenamiento compatibility del runtime actual. No hay consumidores en el proyecto private mulPath/showZ; el cambio no restablece el assets ni cambia la visualización de altitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. SetMulPath

Guarda la cadena de ruta mulPath en runtime.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SetMulPath`.

Este es el almacenamiento compatibility del runtime actual. No hay consumidores en el proyecto private mulPath/showZ; el cambio no restablece el assets ni cambia la visualización de altitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Guarda la cadena de ruta mulPath en runtime.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Guarda la cadena de ruta mulPath en runtime.

    # Guarda la cadena de ruta mulPath en runtime.
    UO.SetMulPath("C:\Ultima Online")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Guarda la cadena de ruta mulPath en runtime.

### Opción explícita

```vb
# Opción explícita
#
# Guarda la cadena de ruta mulPath en runtime.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Asigna mulPath = ToString o una cadena vacía. El archivo no se abre, los datos de la tarjeta no
    # se reinician y esta función no comprueba la disponibilidad de la ruta.

    # Asigna mulPath = ToString o una cadena vacía. El archivo no se abre, los datos del mapa no se recargan y esta función no verifica la disponibilidad de la ruta.
    UO.SetMulPath("")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Asigna mulPath = ToString o una cadena vacía. El archivo no se abre, los datos del mapa no se recargan y esta función no verifica la disponibilidad de la ruta.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Guarda la cadena de ruta mulPath en runtime.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Este es el almacenamiento compatibility del runtime actual. No hay consumidores en el proyecto private.
    # mulPath/showZ; el cambio no restablece el assets ni cambia la visualización de altitud.

    # Este es el almacenamiento compatibility del runtime actual. No hay consumidores en el proyecto private mulPath/showZ; el cambio no restablece el assets ni cambia la visualización de altitud.
    ApplyValue("C:\Ultima Online")
End Sub

Sub ApplyValue(value)
    # value se transmite sin búsqueda de objetos ocultos
    UO.SetMulPath(value)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Este es el almacenamiento compatibility del runtime actual. No hay consumidores en el proyecto private mulPath/showZ; el cambio no restablece el assets ni cambia la visualización de altitud.

---

[ru](API-UO-SetMulPath) · [en](API-UO-SetMulPath-en) · [uk](API-UO-SetMulPath-uk) · [de](API-UO-SetMulPath-de) · [fr](API-UO-SetMulPath-fr) · [it](API-UO-SetMulPath-it) · [es](API-UO-SetMulPath-es) · [zh-tw](API-UO-SetMulPath-zh-tw) · [ja](API-UO-SetMulPath-ja) · [ko](API-UO-SetMulPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
