# UO.StealthCnt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el contador de compensación de sigilo local del personaje.

## Sintaxis exacta

```text
UO.StealthCnt() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer: cantidad acumulada de max(abs(deltaX),abs(deltaY)) entre llamadas en IsHidden. Este no es un número garantizado de pasos del servidor stealth ni un límite restante.

## Comportamiento

- Sin Player o cuando Player no está oculto, restablece count=0 y guarda el X/Y actual (o -1). Cuando es sigiloso, se compara con X/Y guardados anteriormente, agrega desplazamiento y actualiza las coordenadas.
- El contador cambia a medida que se lee. Se puede omitir el avance y retroceso entre llamadas; cambiar Z sin X/Y no aumenta el contador.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. StealthCnt

Lee el contador de compensación de sigilo local del personaje.

Integer: cantidad acumulada de max(abs(deltaX),abs(deltaY)) entre llamadas en IsHidden. Este no es un número garantizado de pasos del servidor stealth ni un límite restante.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `StealthCnt`.

El contador cambia a medida que se lee. Se puede omitir el avance y retroceso entre llamadas; cambiar Z sin X/Y no aumenta el contador.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee el contador de compensación de sigilo local del personaje.
#
# Integer: cantidad acumulada de max(abs(deltaX),abs(deltaY)) entre llamadas en IsHidden. esto no es
# Número garantizado de pasos del servidor stealth y sin límite restante.

Sub Main()
    # Lee el contador de compensación de sigilo local del personaje.

    # Lee el contador de compensación de sigilo local del personaje.
    UO.Print(UO.StealthCnt())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el contador de compensación de sigilo local del personaje.

### Opción explícita

```vb
# Opción explícita
#
# Lee el contador de compensación de sigilo local del personaje.
#
# Integer: cantidad acumulada de max(abs(deltaX),abs(deltaY)) entre llamadas en IsHidden. esto no es
# Número garantizado de pasos del servidor stealth y sin límite restante.

Sub Main()
    # Sin Player o cuando Player no está oculto, restablece count=0 y guarda el X/Y actual (o -1).
    # Cuando es sigiloso, se compara con X/Y guardados anteriormente, agrega compensación y actualizaciones
    # coordenadas.

    # Sin Player o cuando Player no está oculto, restablece count=0 y guarda el X/Y actual (o -1). Cuando es sigiloso, se compara con X/Y guardados anteriormente, agrega desplazamiento y actualiza las coordenadas.
    Dim before = UO.StealthCnt()
    UO.Wait(500)
    UO.Print(UO.StealthCnt() - before)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Sin Player o cuando Player no está oculto, restablece count=0 y guarda el X/Y actual (o -1). Cuando es sigiloso, se compara con X/Y guardados anteriormente, agrega desplazamiento y actualiza las coordenadas.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee el contador de compensación de sigilo local del personaje.
#
# Integer: cantidad acumulada de max(abs(deltaX),abs(deltaY)) entre llamadas en IsHidden. esto no es
# Número garantizado de pasos del servidor stealth y sin límite restante.

Sub Main()
    # El contador cambia a medida que se lee. Se puede omitir el avance y retroceso entre llamadas;
    # cambiar Z sin X/Y no aumenta el contador.

    # El contador cambia a medida que se lee. Se puede omitir el avance y retroceso entre llamadas; cambiar Z sin X/Y no aumenta el contador.
    If UO.Hidden() Then
        UO.Print(UO.StealthCnt())
    Else
        UO.Print(UO.StealthCnt())
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El contador cambia a medida que se lee. Se puede omitir el avance y retroceso entre llamadas; cambiar Z sin X/Y no aumenta el contador.

---

[ru](API-UO-StealthCnt) · [en](API-UO-StealthCnt-en) · [uk](API-UO-StealthCnt-uk) · [de](API-UO-StealthCnt-de) · [fr](API-UO-StealthCnt-fr) · [it](API-UO-StealthCnt-it) · [es](API-UO-StealthCnt-es) · [zh-tw](API-UO-StealthCnt-zh-tw) · [ja](API-UO-StealthCnt-ja) · [ko](API-UO-StealthCnt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
