# UO.EquipLastWeapon

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita reequipamiento de los últimos elementos guardados a mano derecha e izquierda.

## Sintaxis exacta

```text
UO.EquipLastWeapon() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Bridge almacena _lastRightHand y _lastLeftHand. Un serial derecho distinto de cero se transmite a Equip(OneHanded), uno izquierdo distinto de cero se transmite a Equip(TwoHanded). Se omiten las entradas vacías. Estas son dos solicitudes posibles, no una recuperación atómica confirmada por el servidor.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Solicita reequipamiento de los últimos elementos guardados a mano derecha e izquierda. En esta etapa se llama `EquipLastWeapon`. Bridge almacena _lastRightHand y _lastLeftHand. Un serial derecho distinto de cero se transmite a Equip(OneHanded), uno izquierdo distinto de cero se transmite a Equip(TwoHanded). Se omiten las entradas vacías. Estas son dos solicitudes posibles, no una recuperación atómica confirmada por el servidor.

```csharp
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. EquipLastWeapon

El método `EquipLastWeapon` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void EquipLastWeapon()
        {
            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);
            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `EquipLastWeapon`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Restaurar arma

```vb
# Restaurar arma
#
# Solicita reequipamiento de los últimos elementos guardados a mano derecha e izquierda.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Sólo se utilizan las manos guardadas bridge serial.

    # Sólo se utilizan las manos guardadas bridge serial.
    UO.EquipLastWeapon()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sólo se utilizan las manos guardadas bridge serial.

### Si hay una conexión

```vb
# Si hay una conexión
#
# Solicita reequipamiento de los últimos elementos guardados a mano derecha e izquierda.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Las pruebas de conexión se realizan antes de enviar las solicitudes.

    # Las pruebas de conexión se realizan antes de enviar las solicitudes.
    IF UO.Connected THEN
        UO.EquipLastWeapon()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Las pruebas de conexión se realizan antes de enviar las solicitudes.

### Procedimiento de recuperación

```vb
# Procedimiento de recuperación
#
# Solicita reequipamiento de los últimos elementos guardados a mano derecha e izquierda.
#
# Unit: no hay valor de retorno.

SUB RestoreWeapons()
    # No devuelve la confirmación del equipo.
    UO.EquipLastWeapon()
END SUB

SUB Main()
    # Un helper completamente declarado provoca que se restablezca un par de manos.

    RestoreWeapons()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un helper completamente declarado provoca que se restablezca un par de manos.

---

[ru](API-UO-EquipLastWeapon) · [en](API-UO-EquipLastWeapon-en) · [uk](API-UO-EquipLastWeapon-uk) · [de](API-UO-EquipLastWeapon-de) · [fr](API-UO-EquipLastWeapon-fr) · [it](API-UO-EquipLastWeapon-it) · [es](API-UO-EquipLastWeapon-es) · [zh-tw](API-UO-EquipLastWeapon-zh-tw) · [ja](API-UO-EquipLastWeapon-ja) · [ko](API-UO-EquipLastWeapon-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
