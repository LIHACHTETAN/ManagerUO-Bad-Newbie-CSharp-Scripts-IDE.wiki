# UO.DressSavedSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Restaura el conjunto guardado con UO.SetDress() sin nombre.

## Sintaxis exacta

```text
UO.DressSavedSet() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer Boolean real: 1 = TRUE, solicitudes aceptadas localmente o capas ya coincidentes; 0 = FALSE, conjunto ausente, desconexión o rechazo. Any permite este Integer. No ID, cantidad ni confirmación del servidor.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Ropa: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24; armas: 1 y 2. Excluye pelo, barba, mochila, montura y banco.
- Guarda serials cargados y equipados por self. El mismo nombre sobrescribe. Una capa guardada vacía se vacía hacia la mochila al restaurar; un conjunto vacío quita los objetos de sus capas.
- Conjunto en el estado runtime. No crea archivo ni garantiza transferencia a otro perfil/runtime. Guardar todo el estado del cliente es independiente.
- IDs coincidentes se omiten sin use/pickup. No sustituye objetos desaparecidos por types similares. Los errores no revierten lo anterior ni impiden otros intentos. Requiere conexión, objetos cargados y mochila real para quitar.
- UO.Set("equipfordress", 0): usar objeto, modo inicial; distinto de cero: pickup/equip. Ambos comprueban la capa equipable. No vuelve a usar objetos ya equipados. DressSpeed tras aceptación, DropDelay adicional al quitar.
- Dress/Arm devuelven Unit incluso con rechazo. El mensaje no confirma el servidor; observar capas con espera limitada.
- [UO.SetDress](API-UO-SetDress-es) · [UO.Dress](API-UO-Dress-es) · [UO.DressSavedSet](API-UO-DressSavedSet-es) · [UO.SetArm](API-UO-SetArm-es) · [UO.Arm](API-UO-Arm-es) · [UO.DressSpeed](API-UO-DressSpeed-es)

### Funciones internas: de la llamada al resultado

SetEquip lee GetEquips y guarda una instantánea. Equip compara capas, usa EquipSavedItem o UnequipItem exacto y acumula rechazos. Enviar no confirma el servidor.

#### 1. Equip

Restaura el conjunto guardado con UO.SetDress() sin nombre.

Integer Boolean real: 1 = TRUE, solicitudes aceptadas localmente o capas ya coincidentes; 0 = FALSE, conjunto ausente, desconexión o rechazo. Any permite este Integer. No ID, cantidad ni confirmación del servidor.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Equip`.

#### 2. EquipSavedItem

UO.Set("equipfordress", 0): usar objeto, modo inicial; distinto de cero: pickup/equip. Ambos comprueban la capa equipable. No vuelve a usar objetos ya equipados. DressSpeed tras aceptación, DropDelay adicional al quitar.

Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su respuesta.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `EquipSavedItem`.

#### 3. UnequipItem

IDs coincidentes se omiten sin use/pickup. No sustituye objetos desaparecidos por types similares. Los errores no revierten lo anterior ni impiden otros intentos. Requiere conexión, objetos cargados y mochila real para quitar.

Integer Boolean: 1 = TRUE indica aceptación local; 0 = FALSE rechazo. No es confirmación del servidor, ID ni cantidad. El servidor puede rechazar después; comprueba el equipo real tras su respuesta.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UnequipItem`.




## Ejemplos

### Uso directo

```vb
# Uso directo
#
# Restaura el conjunto guardado con UO.SetDress() sin nombre.
#
# Integer Boolean real: 1 = TRUE, solicitudes aceptadas localmente o capas ya coincidentes; 0 =
# FALSE, conjunto ausente, desconexión o rechazo. Any permite este Integer. No ID, cantidad ni
# confirmación del servidor.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # Guardar antes en el mismo runtime. Guardar justo antes de cada restauración sobrescribiría el
    # objetivo con lo actual.

    RETURN UO.DressSavedSet()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Guardar antes en el mismo runtime. Guardar justo antes de cada restauración sobrescribiría el objetivo con lo actual.

### Nombres y modo

```vb
# Nombres y modo
#
# Restaura el conjunto guardado con UO.SetDress() sin nombre.
#
# Integer Boolean real: 1 = TRUE, solicitudes aceptadas localmente o capas ya coincidentes; 0 =
# FALSE, conjunto ausente, desconexión o rechazo. Any permite este Integer. No ID, cantidad ni
# confirmación del servidor.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # equipfordress distinto de cero: pickup/equip; 350: DressSpeed en ms. La configuración
    # permanece. Decide el servidor.

    UO.Set("equipfordress", 1)
    UO.DressSpeed(350)
    RETURN UO.DressSavedSet()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- equipfordress distinto de cero: pickup/equip; 350: DressSpeed en ms. La configuración permanece. Decide el servidor.

### Función completa

```vb
# Función completa
#
# Restaura el conjunto guardado con UO.SetDress() sin nombre.
#
# Integer Boolean real: 1 = TRUE, solicitudes aceptadas localmente o capas ya coincidentes; 0 =
# FALSE, conjunto ausente, desconexión o rechazo. Any permite este Integer. No ID, cantidad ni
# confirmación del servidor.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # lasttarget debe pertenecer al conjunto guardado. Capa 3: zapatos; 1: mano derecha. AwaitSlot
    # comprueba hasta 20 veces cada 100 ms, sin repetir solicitudes. Confirma solo ese objeto.

    VAR expected = ASC(UO.GetSerial("lasttarget"), 0)
    IF expected = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.DressSavedSet() THEN
        RETURN 0
    END IF
    RETURN AwaitSlot(3, expected)
END SUB

FUNCTION AwaitSlot(layer, expected)
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = expected THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- lasttarget debe pertenecer al conjunto guardado. Capa 3: zapatos; 1: mano derecha. AwaitSlot comprueba hasta 20 veces cada 100 ms, sin repetir solicitudes. Confirma solo ese objeto.

---

[ru](API-UO-DressSavedSet) · [en](API-UO-DressSavedSet-en) · [uk](API-UO-DressSavedSet-uk) · [de](API-UO-DressSavedSet-de) · [fr](API-UO-DressSavedSet-fr) · [it](API-UO-DressSavedSet-it) · [es](API-UO-DressSavedSet-es) · [zh-tw](API-UO-DressSavedSet-zh-tw) · [ja](API-UO-DressSavedSet-ja) · [ko](API-UO-DressSavedSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
