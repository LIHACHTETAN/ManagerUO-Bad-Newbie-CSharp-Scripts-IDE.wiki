# UO.WarTargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee serial del último objetivo de ataque.

## Sintaxis exacta

```text
UO.WarTargetID() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean ni graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

## Comportamiento

- Fuente de campo: bridge.LastAttack. El comando no selecciona, usa ni ataca el objeto.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee serial del último objetivo de ataque.

Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean ni graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee serial del último objetivo de ataque.
#
# Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean y no
# graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

Sub Main()
    # Lee serial del último objetivo de ataque.

    # Lee serial del último objetivo de ataque.
    Dim id = UO.WarTargetID()
    UO.Print(Hex(id))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee serial del último objetivo de ataque.

### Opción explícita

```vb
# Opción explícita
#
# Lee serial del último objetivo de ataque.
#
# Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean y no
# graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

Sub Main()
    # Fuente de campo: bridge.LastAttack. El comando no selecciona, usa ni ataca el objeto.

    # Fuente de campo: bridge.LastAttack. El comando no selecciona, usa ni ataca el objeto.
    Dim id = UO.WarTargetID()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Fuente de campo: bridge.LastAttack. El comando no selecciona, usa ni ataca el objeto.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee serial del último objetivo de ataque.
#
# Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean y no
# graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.WarTargetID()
    UO.Wait(500)
    Dim after = UO.WarTargetID()
    UO.Print(before = after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-WarTargetID) · [en](API-UO-WarTargetID-en) · [uk](API-UO-WarTargetID-uk) · [de](API-UO-WarTargetID-de) · [fr](API-UO-WarTargetID-fr) · [it](API-UO-WarTargetID-it) · [es](API-UO-WarTargetID-es) · [zh-tw](API-UO-WarTargetID-zh-tw) · [ja](API-UO-WarTargetID-ja) · [ko](API-UO-WarTargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
