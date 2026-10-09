# UO.FixWalk

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Imprime un aviso de que el parche de cliente nativo heredado FixWalk ya no es necesario ClassicUO.

## Sintaxis exacta

```text
UO.FixWalk() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- La sucursal ExecuteLegacyManualAlias solo llama a SystemMessage. No corrige el movimiento, la voz, los contenedores ni el protocolo de red.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Imprime un aviso de que el parche de cliente nativo heredado FixWalk ya no es necesario ClassicUO. La sucursal ExecuteLegacyManualAlias solo llama a SystemMessage. No corrige el movimiento, la voz, los contenedores ni el protocolo de red.

```csharp
case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Aviso de compatibilidad

```vb
# Aviso de compatibilidad
#
# Imprime un aviso de que el parche de cliente nativo heredado FixWalk ya no es necesario
# ClassicUO.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El mensaje describe la falta de necesidad del parche antiguo.

    # El mensaje describe la falta de necesidad del parche antiguo.
    UO.FixWalk()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El mensaje describe la falta de necesidad del parche antiguo.

### Procedimiento de llamada

```vb
# Procedimiento de llamada
#
# Imprime un aviso de que el parche de cliente nativo heredado FixWalk ya no es necesario
# ClassicUO.
#
# Unit: no hay valor de retorno.

SUB CompatibilityNotice()
    # Una llamada compatible solo imprime un mensaje.
    UO.FixWalk()
END SUB

SUB Main()
    # El procedimiento de compatibilidad no cambia el mundo del juego.

    CompatibilityNotice()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El procedimiento de compatibilidad no cambia el mundo del juego.

### Continuación del guión.

```vb
# Continuación del guión.
#
# Imprime un aviso de que el parche de cliente nativo heredado FixWalk ya no es necesario
# ClassicUO.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Después del mensaje de diagnóstico, la ejecución continúa.

    # Después del mensaje de diagnóstico, la ejecución continúa.
    UO.FixWalk()
    UO.Print('continued')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Después del mensaje de diagnóstico, la ejecución continúa.

---

[ru](API-UO-FixWalk) · [en](API-UO-FixWalk-en) · [uk](API-UO-FixWalk-uk) · [de](API-UO-FixWalk-de) · [fr](API-UO-FixWalk-fr) · [it](API-UO-FixWalk-it) · [es](API-UO-FixWalk-es) · [zh-tw](API-UO-FixWalk-zh-tw) · [ja](API-UO-FixWalk-ja) · [ko](API-UO-FixWalk-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
