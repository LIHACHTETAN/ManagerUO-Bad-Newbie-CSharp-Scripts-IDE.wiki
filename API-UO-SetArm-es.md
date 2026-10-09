# UO.SetArm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Guarda arma y escudo con nombre.

## Sintaxis exacta

```text
UO.SetArm(name:String) -> Unit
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

Guarda arma y escudo con nombre.

C# void

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SetEquip`.




## Ejemplos

### Uso directo

```vb
# Uso directo
#
# Guarda arma y escudo con nombre.
#
# Unit: sin valor. Llamada independiente, sin asignar ni comparar con TRUE. Guardar/borrar
# cambia el registro, no el equipo.

SUB Main()
    # Los objetos deseados ya deben estar equipados; no los equipa desde la mochila.

    UO.SetArm("battle")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los objetos deseados ya deben estar equipados; no los equipa desde la mochila.

### Nombres y modo

```vb
# Nombres y modo
#
# Guarda arma y escudo con nombre.
#
# Unit: sin valor. Llamada independiente, sin asignar ni comparar con TRUE. Guardar/borrar
# cambia el registro, no el equipo.

SUB Main()
    # Mismo nombre en almacenes separados. SetDress() guarda aparte el predeterminado, no selecciona
    # un nombre.

    UO.SetArm("battle")
    UO.SetDress("battle")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Mismo nombre en almacenes separados. SetDress() guarda aparte el predeterminado, no selecciona un nombre.

### Función completa

```vb
# Función completa
#
# Guarda arma y escudo con nombre.
#
# Unit: sin valor. Llamada independiente, sin asignar ni comparar con TRUE. Guardar/borrar
# cambia el registro, no el equipo.

SUB Main()
    # SaveIfReady comprueba capa 3 (zapatos) o 1 (mano derecha); si vacía, no sobrescribe. El helper
    # devuelve 1/0.

    RETURN SaveIfReady("battle")
END SUB

FUNCTION SaveIfReady(name)
    IF UO.ObjAtLayerEx(1, UO.Self()) = 0 THEN
        RETURN 0
    END IF
    UO.SetArm(name)
    RETURN 1
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- SaveIfReady comprueba capa 3 (zapatos) o 1 (mano derecha); si vacía, no sobrescribe. El helper devuelve 1/0.

---

[ru](API-UO-SetArm) · [en](API-UO-SetArm-en) · [uk](API-UO-SetArm-uk) · [de](API-UO-SetArm-de) · [fr](API-UO-SetArm-fr) · [it](API-UO-SetArm-it) · [es](API-UO-SetArm-es) · [zh-tw](API-UO-SetArm-zh-tw) · [ja](API-UO-SetArm-ja) · [ko](API-UO-SetArm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
