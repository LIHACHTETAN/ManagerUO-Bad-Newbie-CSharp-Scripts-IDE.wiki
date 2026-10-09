# UO.WaitingMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee _world.ServerMenus.Snapshot().Length != 0.

## Sintaxis exacta

```text
UO.WaitingMenu() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer Boolean: 1 - ServerMenus tiene al menos un menú, 0 no. Esto es tener un menú, no esperar un guión.

## Comportamiento

- Lee _world.ServerMenus.Snapshot().Length != 0. Legacy server menus están separados del servidor habitual gumps y los menús contextuales.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. WaitingMenu

Lee _world.ServerMenus.Snapshot().Length != 0.

Lee _world.ServerMenus.Snapshot().Length != 0. Legacy server menus están separados del servidor habitual gumps y los menús contextuales.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitingMenu`.

#### 2. WaitingMenu

Lee _world.ServerMenus.Snapshot().Length != 0. Legacy server menus están separados del servidor habitual gumps y los menús contextuales.

Integer Boolean: 1 - ServerMenus tiene al menos un menú, 0 no. Esto es tener un menú, no esperar un guión.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitingMenu`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - ServerMenus tiene al menos un menú, 0 no. Esta es la presencia de un menú, no
# esperando guión.

Sub Main()
    # Lee _world.ServerMenus.Snapshot().Length != 0.

    # Lee _world.ServerMenus.Snapshot().Length != 0.
    UO.Print(UO.WaitingMenu())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee _world.ServerMenus.Snapshot().Length != 0.

### Opción explícita

```vb
# Opción explícita
#
# Lee _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - ServerMenus tiene al menos un menú, 0 no. Esta es la presencia de un menú, no
# esperando guión.

Sub Main()
    # Lee _world.ServerMenus.Snapshot().Length != 0. Legacy server menus están separados de los habituales
    # servidor gumps y menú contextual.

    # Lee _world.ServerMenus.Snapshot().Length != 0. Legacy server menus están separados del servidor habitual gumps y los menús contextuales.
    If UO.WaitingMenu() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee _world.ServerMenus.Snapshot().Length != 0. Legacy server menus están separados del servidor habitual gumps y los menús contextuales.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - ServerMenus tiene al menos un menú, 0 no. Esta es la presencia de un menú, no
# esperando guión.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.WaitingMenu()
    UO.Wait(500)
    Dim after = UO.WaitingMenu()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-WaitingMenu) · [en](API-UO-WaitingMenu-en) · [uk](API-UO-WaitingMenu-uk) · [de](API-UO-WaitingMenu-de) · [fr](API-UO-WaitingMenu-fr) · [it](API-UO-WaitingMenu-it) · [es](API-UO-WaitingMenu-es) · [zh-tw](API-UO-WaitingMenu-zh-tw) · [ja](API-UO-WaitingMenu-ja) · [ko](API-UO-WaitingMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
