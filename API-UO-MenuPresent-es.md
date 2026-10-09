# UO.MenuPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

MenuPresent llama directamente a WaitingMenu.

## Sintaxis exacta

```text
UO.MenuPresent() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer Boolean: 1 - sí server menu, 0 - no.

## Comportamiento

- MenuPresent llama directamente a WaitingMenu. No comprueba GetGumpsCount, menús contextuales ni hooks registrados.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

MenuPresent llama directamente a WaitingMenu.

MenuPresent llama directamente a WaitingMenu. No comprueba GetGumpsCount, menús contextuales ni hooks registrados.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. MenuPresent

MenuPresent llama directamente a WaitingMenu. No comprueba GetGumpsCount, menús contextuales ni hooks registrados.

Integer Boolean: 1 - sí server menu, 0 - no.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `MenuPresent`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# MenuPresent llama directamente a WaitingMenu.
#
# Integer Boolean: 1 - sí server menu, 0 - no.

Sub Main()
    # MenuPresent llama directamente a WaitingMenu.

    # MenuPresent llama directamente a WaitingMenu.
    UO.Print(UO.MenuPresent())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- MenuPresent llama directamente a WaitingMenu.

### Opción explícita

```vb
# Opción explícita
#
# MenuPresent llama directamente a WaitingMenu.
#
# Integer Boolean: 1 - sí server menu, 0 - no.

Sub Main()
    # MenuPresent llama directamente a WaitingMenu. No marca GetGumpsCount, menús contextuales o
    # registrado hooks.

    # MenuPresent llama directamente a WaitingMenu. No comprueba GetGumpsCount, menús contextuales ni hooks registrados.
    If UO.MenuPresent() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- MenuPresent llama directamente a WaitingMenu. No comprueba GetGumpsCount, menús contextuales ni hooks registrados.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# MenuPresent llama directamente a WaitingMenu.
#
# Integer Boolean: 1 - sí server menu, 0 - no.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.MenuPresent()
    UO.Wait(500)
    Dim after = UO.MenuPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-MenuPresent) · [en](API-UO-MenuPresent-en) · [uk](API-UO-MenuPresent-uk) · [de](API-UO-MenuPresent-de) · [fr](API-UO-MenuPresent-fr) · [it](API-UO-MenuPresent-it) · [es](API-UO-MenuPresent-es) · [zh-tw](API-UO-MenuPresent-zh-tw) · [ja](API-UO-MenuPresent-ja) · [ko](API-UO-MenuPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
