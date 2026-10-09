# UO.UnsetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina el registro de ropa sin quitársela.

## Sintaxis exacta

```text
UO.UnsetDress(name:String) -> Unit
```

## Parámetros

- `name` — Nombre String como "travel" o "battle", sin distinguir mayúsculas. Ropa y armas tienen almacenes separados. No es ID ni archivo. Solo SetDress sin nombre guarda el conjunto separado para DressSavedSet/EquipDressSet.

## Devuelve

Unit: sin valor. Llamada independiente, sin asignar ni comparar con TRUE. Guardar/borrar cambia el registro, no el equipo.

## Comportamiento

- Ropa: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24; armas: 1 y 2. Excluye pelo, barba, mochila, montura y banco.
- Guarda serials cargados y equipados por self. El mismo nombre sobrescribe. Una capa guardada vacía se vacía hacia la mochila al restaurar; un conjunto vacío quita los objetos de sus capas.
- Conjunto en el estado runtime. No crea archivo ni garantiza transferencia a otro perfil/runtime. Guardar todo el estado del cliente es independiente.
- Borra solo el registro nombrado. Equipo, otros nombres y otro tipo de conjunto permanecen. Repetible; ambos Unset requieren nombre.
- [UO.SetDress](API-UO-SetDress-es) · [UO.Dress](API-UO-Dress-es) · [UO.DressSavedSet](API-UO-DressSavedSet-es) · [UO.SetArm](API-UO-SetArm-es) · [UO.Arm](API-UO-Arm-es) · [UO.DressSpeed](API-UO-DressSpeed-es)
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

SetEquip lee GetEquips y guarda una instantánea. Equip compara capas, usa EquipSavedItem o UnequipItem exacto y acumula rechazos. Enviar no confirma el servidor.

#### 1. UnsetDress

Elimina el registro de ropa sin quitársela.

C# void

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UnsetDress`.




## Ejemplos

### Uso directo

```vb
# Uso directo
#
# Elimina el registro de ropa sin quitársela.
#
# Unit: sin valor. Llamada independiente, sin asignar ni comparar con TRUE. Guardar/borrar
# cambia el registro, no el equipo.

SUB Main()
    # Borra el registro, deja el equipo.

    UO.UnsetDress("travel")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Borra el registro, deja el equipo.

### Nombres y modo

```vb
# Nombres y modo
#
# Elimina el registro de ropa sin quitársela.
#
# Unit: sin valor. Llamada independiente, sin asignar ni comparar con TRUE. Guardar/borrar
# cambia el registro, no el equipo.

SUB Main()
    # travel y battle se borran por separado; otro tipo de conjunto permanece.

    UO.UnsetDress("travel")
    UO.UnsetDress("battle")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- travel y battle se borran por separado; otro tipo de conjunto permanece.

### Función completa

```vb
# Función completa
#
# Elimina el registro de ropa sin quitársela.
#
# Unit: sin valor. Llamada independiente, sin asignar ni comparar con TRUE. Guardar/borrar
# cambia el registro, no el equipo.

SUB Main()
    # CleanupSets borra dos nombres propios; prefix forma nombres, no rutas.

    CleanupSets("mine_")
END SUB

SUB CleanupSets(prefix)
    UO.UnsetDress(prefix + "travel")
    UO.UnsetDress(prefix + "battle")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- CleanupSets borra dos nombres propios; prefix forma nombres, no rutas.

---

[ru](API-UO-UnsetDress) · [en](API-UO-UnsetDress-en) · [uk](API-UO-UnsetDress-uk) · [de](API-UO-UnsetDress-de) · [fr](API-UO-UnsetDress-fr) · [it](API-UO-UnsetDress-it) · [es](API-UO-UnsetDress-es) · [zh-tw](API-UO-UnsetDress-zh-tw) · [ja](API-UO-UnsetDress-ja) · [ko](API-UO-UnsetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
