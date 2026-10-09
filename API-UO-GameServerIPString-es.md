# UO.GameServerIPString

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la dirección del servidor configurado desde la configuración global del cliente.

## Sintaxis exacta

```text
UO.GameServerIPString() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

String - Settings.GlobalSettings.IP o una cadena vacía si no hay ningún valor.

## Comportamiento

- GameServerAddress en el bridge actual lee la configuración global IP. Esta no es una solicitud de DNS/red, ni verifica la dirección del peer real; una sesión de administrador puede tener sus propios parámetros de conexión.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee la dirección del servidor configurado desde la configuración global del cliente. GameServerAddress en el bridge actual lee la configuración global IP. Esta no es una solicitud de DNS/red, ni verifica la dirección del peer real; una sesión de administrador puede tener sus propios parámetros de conexión.

```csharp
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Resultado del comando externo: String - Settings.GlobalSettings.IP o una cadena vacía si no hay ningún valor.


## Ejemplos

### Leer dirección

```vb
# Leer dirección
#
# Lee la dirección del servidor configurado desde la configuración global del cliente.
#
# String - Settings.GlobalSettings.IP o una cadena vacía si no hay ningún valor.

SUB Main()
    # Devuelve la configuración global actual IP.

    # Devuelve la configuración global actual IP.
    VAR address = UO.GameServerIPString()
    UO.Print(address)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Devuelve la configuración global actual IP.

### Verificar dirección vacía

```vb
# Verificar dirección vacía
#
# Lee la dirección del servidor configurado desde la configuración global del cliente.
#
# String - Settings.GlobalSettings.IP o una cadena vacía si no hay ningún valor.

SUB Main()
    # Un valor en blanco indica que no hay configuración y no se ha medido un fallo de red.

    # Un valor en blanco indica que no hay configuración y no se ha medido un fallo de red.
    VAR address = UO.GameServerIPString()
    IF Len(address) = 0 THEN
        UO.Print('no configured address')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un valor en blanco indica que no hay configuración y no se ha medido un fallo de red.

### guardar foto

```vb
# guardar foto
#
# Lee la dirección del servidor configurado desde la configuración global del cliente.
#
# String - Settings.GlobalSettings.IP o una cadena vacía si no hay ningún valor.

SUB Main()
    # La variable almacena la cadena obtenida en la primera llamada.

    # La variable almacena la cadena obtenida en la primera llamada.
    VAR address = UO.GameServerIPString()
    WAIT(100)
    UO.Print(address)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La variable almacena la cadena obtenida en la primera llamada.

---

[ru](API-UO-GameServerIPString) · [en](API-UO-GameServerIPString-en) · [uk](API-UO-GameServerIPString-uk) · [de](API-UO-GameServerIPString-de) · [fr](API-UO-GameServerIPString-fr) · [it](API-UO-GameServerIPString-it) · [es](API-UO-GameServerIPString-es) · [zh-tw](API-UO-GameServerIPString-zh-tw) · [ja](API-UO-GameServerIPString-ja) · [ko](API-UO-GameServerIPString-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
