# UO.LastContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee serial del último contenedor.

## Sintaxis exacta

```text
UO.LastContainer() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean ni graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

## Comportamiento

- Fuente de campo: _world.LastContainer. El comando no selecciona, usa ni ataca el objeto.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee serial del último contenedor.

Fuente de campo: _world.LastContainer. El comando no selecciona, usa ni ataca el objeto.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetLastContainer

Fuente de campo: _world.LastContainer. El comando no selecciona, usa ni ataca el objeto.

Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean ni graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLastContainer`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee serial del último contenedor.
#
# Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean y no
# graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

Sub Main()
    # Lee serial del último contenedor.

    # Lee serial del último contenedor.
    Dim id = UO.LastContainer()
    UO.Print(Hex(id))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee serial del último contenedor.

### Opción explícita

```vb
# Opción explícita
#
# Lee serial del último contenedor.
#
# Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean y no
# graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

Sub Main()
    # Fuente de campo: _world.LastContainer. El comando no selecciona, usa ni ataca el objeto.

    # Fuente de campo: _world.LastContainer. El comando no selecciona, usa ni ataca el objeto.
    Dim id = UO.LastContainer()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Fuente de campo: _world.LastContainer. El comando no selecciona, usa ni ataca el objeto.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee serial del último contenedor.
#
# Integer — guardado serial; 0 significa que serial no está instalado. Esto no es Boolean y no
# graphic/type; Es posible que un ID distinto de cero ya no exista en el mundo.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.LastContainer()
    UO.Wait(500)
    Dim after = UO.LastContainer()
    UO.Print(before = after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-LastContainer) · [en](API-UO-LastContainer-en) · [uk](API-UO-LastContainer-uk) · [de](API-UO-LastContainer-de) · [fr](API-UO-LastContainer-fr) · [it](API-UO-LastContainer-it) · [es](API-UO-LastContainer-es) · [zh-tw](API-UO-LastContainer-zh-tw) · [ja](API-UO-LastContainer-ja) · [ko](API-UO-LastContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
