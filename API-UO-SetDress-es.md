# UO.SetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Guarda ropa y armadura actualmente equipadas.

## Sintaxis exacta

```text
UO.SetDress() -> Unit
UO.SetDress(name:String) -> Unit
```

## Parámetros

- `name` — Nombre String como "travel" o "battle", sin distinguir mayúsculas. Ropa y armas tienen almacenes separados. No es ID ni archivo. Solo SetDress sin nombre guarda el conjunto separado para DressSavedSet/EquipDressSet.

## Devuelve

Unit: sin valor. Llamada independiente, sin asignar ni comparar con TRUE. Guardar/borrar cambia el registro, no el equipo.

## Comportamiento

- Ropa: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24; armas: 1 y 2. Excluye pelo, barba, mochila, montura y banco.
- Guarda serials cargados y equipados por self. El mismo nombre sobrescribe. Una capa guardada vacía se vacía hacia la mochila al restaurar; un conjunto vacío quita los objetos de sus capas.
- Conjunto en el estado runtime. No crea archivo ni garantiza transferencia a otro perfil/runtime. Guardar todo el estado del cliente es independiente.
- [UO.SetDress](API-UO-SetDress-es) · [UO.Dress](API-UO-Dress-es) · [UO.DressSavedSet](API-UO-DressSavedSet-es) · [UO.SetArm](API-UO-SetArm-es) · [UO.Arm](API-UO-Arm-es) · [UO.DressSpeed](API-UO-DressSpeed-es)
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

SetEquip lee GetEquips y guarda una instantánea. Equip compara capas, usa EquipSavedItem o UnequipItem exacto y acumula rechazos. Enviar no confirma el servidor.

#### 1. SetEquip

Guarda ropa y armadura actualmente equipadas.

C# void

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SetEquip`.




## Ejemplos

### Uso directo

```vb
# Uso directo
#
# Guarda ropa y armadura actualmente equipadas.
#
# Unit: sin valor. Llamada independiente, sin asignar ni comparar con TRUE. Guardar/borrar
# cambia el registro, no el equipo.

SUB Main()
    # Los objetos deseados ya deben estar equipados; no los equipa desde la mochila.

    UO.SetDress("travel")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los objetos deseados ya deben estar equipados; no los equipa desde la mochila.

### Nombres y modo

```vb
# Nombres y modo
#
# Guarda ropa y armadura actualmente equipadas.
#
# Unit: sin valor. Llamada independiente, sin asignar ni comparar con TRUE. Guardar/borrar
# cambia el registro, no el equipo.

SUB Main()
    # Mismo nombre en almacenes separados. SetDress() guarda aparte el predeterminado, no selecciona
    # un nombre.

    UO.SetArm("battle")
    UO.SetDress("battle")
    UO.SetDress()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Mismo nombre en almacenes separados. SetDress() guarda aparte el predeterminado, no selecciona un nombre.

### Función completa

```vb
# Función completa
#
# Guarda ropa y armadura actualmente equipadas.
#
# Unit: sin valor. Llamada independiente, sin asignar ni comparar con TRUE. Guardar/borrar
# cambia el registro, no el equipo.

SUB Main()
    # SaveIfReady comprueba capa 3 (zapatos) o 1 (mano derecha); si vacía, no sobrescribe. El helper
    # devuelve 1/0.

    RETURN SaveIfReady("travel")
END SUB

FUNCTION SaveIfReady(name)
    IF UO.ObjAtLayerEx(3, UO.Self()) = 0 THEN
        RETURN 0
    END IF
    UO.SetDress(name)
    RETURN 1
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- SaveIfReady comprueba capa 3 (zapatos) o 1 (mano derecha); si vacía, no sobrescribe. El helper devuelve 1/0.

---

[ru](API-UO-SetDress) · [en](API-UO-SetDress-en) · [uk](API-UO-SetDress-uk) · [de](API-UO-SetDress-de) · [fr](API-UO-SetDress-fr) · [it](API-UO-SetDress-it) · [es](API-UO-SetDress-es) · [zh-tw](API-UO-SetDress-zh-tw) · [ja](API-UO-SetDress-ja) · [ko](API-UO-SetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
