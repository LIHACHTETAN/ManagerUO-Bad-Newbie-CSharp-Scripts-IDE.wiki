# UO.PartyMembersList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista.

## Sintaxis exacta

```text
UO.PartyMembersList() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Array Integer serial miembros de Party.Members local. Se excluyen las entradas vacías/Serial=0. La matriz puede estar vacía.

## Comportamiento

- Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista. La llamada no actualiza el grupo desde el servidor y no invita a miembros.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista.

Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista. La llamada no actualiza el grupo desde el servidor y no invita a miembros.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. PartyMembersList

Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista. La llamada no actualiza el grupo desde el servidor y no invita a miembros.

Array Integer serial miembros de Party.Members local. Se excluyen las entradas vacías/Serial=0. La matriz puede estar vacía.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PartyMembersList`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista.
#
# Array Integer serial miembros de Party.Members local. Entradas vacías/Serial=0
# están excluidos. La matriz puede estar vacía.

Sub Main()
    # Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista.

    # Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista.
    Dim members = UO.PartyMembersList()
    UO.Print(UO.GetArrayLength(members))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista.

### Opción explícita

```vb
# Opción explícita
#
# Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista.
#
# Array Integer serial miembros de Party.Members local. Entradas vacías/Serial=0
# están excluidos. La matriz puede estar vacía.

Sub Main()
    # Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista. Desafío
    # no actualiza el grupo desde el servidor y no invita a participantes.

    # Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista. La llamada no actualiza el grupo desde el servidor y no invita a miembros.
    Dim members = UO.PartyMembersList()
    If UO.GetArrayLength(members) > 0 Then
        UO.Print(Hex(members[0]))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista. La llamada no actualiza el grupo desde el servidor y no invita a miembros.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Bridge filtra las entradas no vacías de Party.Members y las almacena serial en orden de lista.
#
# Array Integer serial miembros de Party.Members local. Entradas vacías/Serial=0
# están excluidos. La matriz puede estar vacía.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.PartyMembersList()
    UO.Wait(500)
    Dim after = UO.PartyMembersList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-PartyMembersList) · [en](API-UO-PartyMembersList-en) · [uk](API-UO-PartyMembersList-uk) · [de](API-UO-PartyMembersList-de) · [fr](API-UO-PartyMembersList-fr) · [it](API-UO-PartyMembersList-it) · [es](API-UO-PartyMembersList-es) · [zh-tw](API-UO-PartyMembersList-zh-tw) · [ja](API-UO-PartyMembersList-ja) · [ko](API-UO-PartyMembersList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
