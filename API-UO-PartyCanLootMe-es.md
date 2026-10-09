# UO.PartyCanLootMe

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia si los miembros del grupo pueden quitar objetos de un cadáver.

## Sintaxis exacta

```text
UO.PartyCanLootMe(Value:Any) -> Unit
```

## Parámetros

- `Value` — 0 se apaga; cualquier número entero distinto de cero incluye.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- PartyCanLoot configura localmente Party.CanLoot y llama a RequestPartyLootState(enabled). Value distinto de cero se enciende, 0 se apaga. El servidor todavía verifica las reglas.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Cambia si los miembros del grupo pueden quitar objetos de un cadáver.

PartyCanLoot configura localmente Party.CanLoot y llama a RequestPartyLootState(enabled). Value distinto de cero se enciende, 0 se apaga. El servidor todavía verifica las reglas.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. PartyCanLoot

PartyCanLoot configura localmente Party.CanLoot y llama a RequestPartyLootState(enabled). Value distinto de cero se enciende, 0 se apaga. El servidor todavía verifica las reglas.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PartyCanLoot`.

Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Cambia si los miembros del grupo pueden quitar objetos de un cadáver.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Cambia si los miembros del grupo pueden quitar objetos de un cadáver.

    # Cambia si los miembros del grupo pueden quitar objetos de un cadáver.
    UO.PartyCanLootMe(1)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cambia si los miembros del grupo pueden quitar objetos de un cadáver.

### Opción explícita

```vb
# Opción explícita
#
# Cambia si los miembros del grupo pueden quitar objetos de un cadáver.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # PartyCanLoot configura localmente Party.CanLoot y llama a RequestPartyLootState(enabled).
    # El valor distinto de cero Value se enciende, 0 se apaga. El servidor todavía verifica las reglas.

    # PartyCanLoot configura localmente Party.CanLoot y llama a RequestPartyLootState(enabled). Value distinto de cero se enciende, 0 se apaga. El servidor todavía verifica las reglas.
    UO.PartyCanLootMe(0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- PartyCanLoot configura localmente Party.CanLoot y llama a RequestPartyLootState(enabled). Value distinto de cero se enciende, 0 se apaga. El servidor todavía verifica las reglas.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Cambia si los miembros del grupo pueden quitar objetos de un cadáver.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; espera incorporada
    # sin confirmación.

    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode se pasa como un argumento separado
    UO.PartyCanLootMe(mode)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-PartyCanLootMe) · [en](API-UO-PartyCanLootMe-en) · [uk](API-UO-PartyCanLootMe-uk) · [de](API-UO-PartyCanLootMe-de) · [fr](API-UO-PartyCanLootMe-fr) · [it](API-UO-PartyCanLootMe-it) · [es](API-UO-PartyCanLootMe-es) · [zh-tw](API-UO-PartyCanLootMe-zh-tw) · [ja](API-UO-PartyCanLootMe-ja) · [ko](API-UO-PartyCanLootMe-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
