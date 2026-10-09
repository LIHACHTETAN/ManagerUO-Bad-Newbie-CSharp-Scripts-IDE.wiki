# UO.FixTalk

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Imprime un aviso de que el parche de cliente nativo heredado FixTalk ya no es necesario ClassicUO.

## Sintaxis exacta

```text
UO.FixTalk() -> Unit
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

Imprime un aviso de que el parche de cliente nativo heredado FixTalk ya no es necesario ClassicUO. La sucursal ExecuteLegacyManualAlias solo llama a SystemMessage. No corrige el movimiento, la voz, los contenedores ni el protocolo de red.

```csharp
case "fixtalk":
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
# Imprime un aviso de que el parche de cliente nativo heredado FixTalk ya no es necesario
# ClassicUO.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El mensaje describe la falta de necesidad del parche antiguo.

    # El mensaje describe la falta de necesidad del parche antiguo.
    UO.FixTalk()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El mensaje describe la falta de necesidad del parche antiguo.

### Procedimiento de llamada

```vb
# Procedimiento de llamada
#
# Imprime un aviso de que el parche de cliente nativo heredado FixTalk ya no es necesario
# ClassicUO.
#
# Unit: no hay valor de retorno.

SUB CompatibilityNotice()
    # Una llamada compatible solo imprime un mensaje.
    UO.FixTalk()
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
# Imprime un aviso de que el parche de cliente nativo heredado FixTalk ya no es necesario
# ClassicUO.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Después del mensaje de diagnóstico, la ejecución continúa.

    # Después del mensaje de diagnóstico, la ejecución continúa.
    UO.FixTalk()
    UO.Print('continued')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Después del mensaje de diagnóstico, la ejecución continúa.

---

[ru](API-UO-FixTalk) · [en](API-UO-FixTalk-en) · [uk](API-UO-FixTalk-uk) · [de](API-UO-FixTalk-de) · [fr](API-UO-FixTalk-fr) · [it](API-UO-FixTalk-it) · [es](API-UO-FixTalk-es) · [zh-tw](API-UO-FixTalk-zh-tw) · [ja](API-UO-FixTalk-ja) · [ko](API-UO-FixTalk-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
