# UO.SetShowZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia la bandera local showZ runtime.

## Sintaxis exacta

```text
UO.SetShowZ(stateValue:Any) -> Unit
```

## Parámetros

- `stateValue` — 0 se apaga; cualquier número entero distinto de cero incluye.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Asigna a showZ el valor de 0 o 1 después de NumberConversions.ToInt. Esta función en sí no cambia las coordenadas y no envía el paquete.
- Este es el almacenamiento compatibility del runtime actual. No hay consumidores en el proyecto private mulPath/showZ; el cambio no restablece el assets ni cambia la visualización de altitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. SetShowZ

Cambia la bandera local showZ runtime.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SetShowZ`.

Este es el almacenamiento compatibility del runtime actual. No hay consumidores en el proyecto private mulPath/showZ; el cambio no restablece el assets ni cambia la visualización de altitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Cambia la bandera local showZ runtime.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Cambia la bandera local showZ runtime.

    # Cambia la bandera local showZ runtime.
    UO.SetShowZ(1)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cambia la bandera local showZ runtime.

### Opción explícita

```vb
# Opción explícita
#
# Cambia la bandera local showZ runtime.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Asigna a showZ el valor de 0 o 1 después de NumberConversions.ToInt. Esta función en sí no es
    # cambia de coordenadas y no envía el paquete.

    # Asigna a showZ el valor de 0 o 1 después de NumberConversions.ToInt. Esta función en sí no cambia las coordenadas y no envía el paquete.
    UO.SetShowZ(0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Asigna a showZ el valor de 0 o 1 después de NumberConversions.ToInt. Esta función en sí no cambia las coordenadas y no envía el paquete.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Cambia la bandera local showZ runtime.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Este es el almacenamiento compatibility del runtime actual. No hay consumidores en el proyecto private.
    # mulPath/showZ; el cambio no restablece el assets ni cambia la visualización de altitud.

    # Este es el almacenamiento compatibility del runtime actual. No hay consumidores en el proyecto private mulPath/showZ; el cambio no restablece el assets ni cambia la visualización de altitud.
    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    # value se transmite sin búsqueda de objetos ocultos
    UO.SetShowZ(value)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Este es el almacenamiento compatibility del runtime actual. No hay consumidores en el proyecto private mulPath/showZ; el cambio no restablece el assets ni cambia la visualización de altitud.

---

[ru](API-UO-SetShowZ) · [en](API-UO-SetShowZ-en) · [uk](API-UO-SetShowZ-uk) · [de](API-UO-SetShowZ-de) · [fr](API-UO-SetShowZ-fr) · [it](API-UO-SetShowZ-it) · [es](API-UO-SetShowZ-es) · [zh-tw](API-UO-SetShowZ-zh-tw) · [ja](API-UO-SetShowZ-ja) · [ko](API-UO-SetShowZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
