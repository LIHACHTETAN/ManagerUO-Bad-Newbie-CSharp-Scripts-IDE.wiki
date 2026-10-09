# UO.LastAttack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee serial del último objetivo de ataque.

## Sintaxis exacta

```text
UO.LastAttack() -> Any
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
    Dim id = UO.LastAttack()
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
    Dim id = UO.LastAttack()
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
    Dim before = UO.LastAttack()
    UO.Wait(500)
    Dim after = UO.LastAttack()
    UO.Print(before = after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-LastAttack) · [en](API-UO-LastAttack-en) · [uk](API-UO-LastAttack-uk) · [de](API-UO-LastAttack-de) · [fr](API-UO-LastAttack-fr) · [it](API-UO-LastAttack-it) · [es](API-UO-LastAttack-es) · [zh-tw](API-UO-LastAttack-zh-tw) · [ja](API-UO-LastAttack-ja) · [ko](API-UO-LastAttack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
