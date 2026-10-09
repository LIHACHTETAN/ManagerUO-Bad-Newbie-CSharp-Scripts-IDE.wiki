# UO.MenuHookPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la presencia de menu hooks registrado.

## Sintaxis exacta

```text
UO.MenuHookPresent() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks núm. Es posible que aún falte el menú en sí.

## Comportamiento

- Lee la presencia de menu hooks registrado. No espera un menú, no comprueba la presencia del servidor gump y no consume hook.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee la presencia de menu hooks registrado.

Lee la presencia de menu hooks registrado. No espera un menú, no comprueba la presencia del servidor gump y no consume hook.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. MenuHookPresent

Lee la presencia de menu hooks registrado. No espera un menú, no comprueba la presencia del servidor gump y no consume hook.

Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks núm. Es posible que aún falte el menú en sí.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `MenuHookPresent`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee la presencia de menu hooks registrado.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks núm. Es posible que aún falte el menú en sí.

Sub Main()
    # Lee la presencia de menu hooks registrado.

    # Lee la presencia de menu hooks registrado.
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee la presencia de menu hooks registrado.

### Opción explícita

```vb
# Opción explícita
#
# Lee la presencia de menu hooks registrado.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks núm. Es posible que aún falte el menú en sí.

Sub Main()
    # Lee la presencia de menu hooks registrado. No espera menús, no verifica la disponibilidad del servidor
    # gump y no consume hook.

    # Lee la presencia de menu hooks registrado. No espera un menú, no comprueba la presencia del servidor gump y no consume hook.
    UO.WaitMenu("Craft", "Tools")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee la presencia de menu hooks registrado. No espera un menú, no comprueba la presencia del servidor gump y no consume hook.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee la presencia de menu hooks registrado.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks núm. Es posible que aún falte el menú en sí.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.MenuHookPresent()
    UO.Wait(500)
    Dim after = UO.MenuHookPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-MenuHookPresent) · [en](API-UO-MenuHookPresent-en) · [uk](API-UO-MenuHookPresent-uk) · [de](API-UO-MenuHookPresent-de) · [fr](API-UO-MenuHookPresent-fr) · [it](API-UO-MenuHookPresent-it) · [es](API-UO-MenuHookPresent-es) · [zh-tw](API-UO-MenuHookPresent-zh-tw) · [ja](API-UO-MenuHookPresent-ja) · [ko](API-UO-MenuHookPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
