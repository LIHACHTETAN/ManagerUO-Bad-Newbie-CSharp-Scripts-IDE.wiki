# UO.GetWeaponAbilities

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Bridge lee Player.Abilities, aplica ((byte)value y 0x7F), almacena ID positivo en el orden original.

## Sintaxis exacta

```text
UO.GetWeaponAbilities() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Array habilidades positivas Integer ID del arma actual. Se elimina el indicador alto 0x80; Se excluyen los valores cero. Sin Player: una matriz vacía.

## Comportamiento

- Bridge lee Player.Abilities, aplica ((byte)value y 0x7F), almacena ID positivo en el orden original. Devuelve el ID disponible, no el hecho del modo activo ni los nombres.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. GetWeaponAbilities

Bridge lee Player.Abilities, aplica ((byte)value y 0x7F), almacena ID positivo en el orden original.

Bridge lee Player.Abilities, aplica ((byte)value y 0x7F), almacena ID positivo en el orden original. Devuelve el ID disponible, no el hecho del modo activo ni los nombres.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetWeaponAbilities`.

#### 2. GetWeaponAbilities

Bridge lee Player.Abilities, aplica ((byte)value y 0x7F), almacena ID positivo en el orden original. Devuelve el ID disponible, no el hecho del modo activo ni los nombres.

Array habilidades positivas Integer ID del arma actual. Se elimina el indicador alto 0x80; Se excluyen los valores cero. Sin Player: una matriz vacía.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetWeaponAbilities`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Bridge lee Player.Abilities, aplica ((byte)value & 0x7F), almacena ID positivo en
# orden original.
#
# Array habilidades positivas Integer ID del arma actual. Se elimina el indicador alto 0x80; cero
# valores excluidos. Sin Player: una matriz vacía.

Sub Main()
    # Bridge lee Player.Abilities, aplica ((byte)value & 0x7F), almacena ID positivo en
    # orden original.

    # Bridge lee Player.Abilities, aplica ((byte)value y 0x7F), almacena ID positivo en el orden original.
    Dim abilities = UO.GetWeaponAbilities()
    UO.Print(UO.GetArrayLength(abilities))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge lee Player.Abilities, aplica ((byte)value y 0x7F), almacena ID positivo en el orden original.

### Opción explícita

```vb
# Opción explícita
#
# Bridge lee Player.Abilities, aplica ((byte)value & 0x7F), almacena ID positivo en
# orden original.
#
# Array habilidades positivas Integer ID del arma actual. Se elimina el indicador alto 0x80; cero
# valores excluidos. Sin Player: una matriz vacía.

Sub Main()
    # Bridge lee Player.Abilities, aplica ((byte)value & 0x7F), almacena ID positivo en
    # orden original. Devuelve el ID disponible, no el hecho del modo activo ni los nombres.

    # Bridge lee Player.Abilities, aplica ((byte)value y 0x7F), almacena ID positivo en el orden original. Devuelve el ID disponible, no el hecho del modo activo ni los nombres.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.GetAbilityName(abilities[0]))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge lee Player.Abilities, aplica ((byte)value y 0x7F), almacena ID positivo en el orden original. Devuelve el ID disponible, no el hecho del modo activo ni los nombres.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Bridge lee Player.Abilities, aplica ((byte)value & 0x7F), almacena ID positivo en
# orden original.
#
# Array habilidades positivas Integer ID del arma actual. Se elimina el indicador alto 0x80; cero
# valores excluidos. Sin Player: una matriz vacía.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.GetWeaponAbilities()
    UO.Wait(500)
    Dim after = UO.GetWeaponAbilities()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-GetWeaponAbilities) · [en](API-UO-GetWeaponAbilities-en) · [uk](API-UO-GetWeaponAbilities-uk) · [de](API-UO-GetWeaponAbilities-de) · [fr](API-UO-GetWeaponAbilities-fr) · [it](API-UO-GetWeaponAbilities-it) · [es](API-UO-GetWeaponAbilities-es) · [zh-tw](API-UO-GetWeaponAbilities-zh-tw) · [ja](API-UO-GetWeaponAbilities-ja) · [ko](API-UO-GetWeaponAbilities-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
