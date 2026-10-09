# UO.LastObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee serial del último objeto utilizado.

## Sintaxis exacta

```text
UO.LastObject() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean ni graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

## Comportamiento

- Fuente de campo: _world.LastObject. El comando no selecciona, usa ni ataca el objeto.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee serial del último objeto utilizado.

Fuente de campo: _world.LastObject. El comando no selecciona, usa ni ataca el objeto.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetLastObject

Fuente de campo: _world.LastObject. El comando no selecciona, usa ni ataca el objeto.

Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean ni graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLastObject`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee serial del último objeto utilizado.
#
# Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean y no
# graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

Sub Main()
    # Lee serial del último objeto utilizado.

    # Lee serial del último objeto utilizado.
    Dim id = UO.LastObject()
    UO.Print(Hex(id))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee serial del último objeto utilizado.

### Opción explícita

```vb
# Opción explícita
#
# Lee serial del último objeto utilizado.
#
# Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean y no
# graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

Sub Main()
    # Fuente de campo: _world.LastObject. El comando no selecciona, usa ni ataca el objeto.

    # Fuente de campo: _world.LastObject. El comando no selecciona, usa ni ataca el objeto.
    Dim id = UO.LastObject()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Fuente de campo: _world.LastObject. El comando no selecciona, usa ni ataca el objeto.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee serial del último objeto utilizado.
#
# Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean y no
# graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.LastObject()
    UO.Wait(500)
    Dim after = UO.LastObject()
    UO.Print(before = after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-LastObject) · [en](API-UO-LastObject-en) · [uk](API-UO-LastObject-uk) · [de](API-UO-LastObject-de) · [fr](API-UO-LastObject-fr) · [it](API-UO-LastObject-it) · [es](API-UO-LastObject-es) · [zh-tw](API-UO-LastObject-zh-tw) · [ja](API-UO-LastObject-ja) · [ko](API-UO-LastObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
