# UO.GetSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Resuelve el nombre del objeto en su serial y formatea serial como una cadena hex.

## Sintaxis exacta

```text
UO.GetSerial() -> String
UO.GetSerial(id:String) -> String
```

## Parámetros

- `id` — Cadena opcional: alias estándar, nombre AddObject o texto numérico (decimal/hex). Sin argumento, se utiliza serial del carácter actual.

## Devuelve

String de la forma "0x40001234" es un objeto único serial/ID, ocho dígitos hex después de 0x. El nombre no resuelto lo da "0x00000000". Este no es type. El texto numérico se formatea incluso si no se carga dicho objeto; GetSerial no verifica por sí mismo Exists.

## Comportamiento

- Los nombres de alias se leen desde el estado actual del script/cliente. La cadena guardada serial no cambia automáticamente si el alias posteriormente apunta a un objeto diferente.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetSerial

Resuelve el nombre del objeto en su serial y formatea serial como una cadena hex. Los nombres de alias se leen desde el estado actual del script/cliente. La cadena guardada serial no cambia automáticamente si el alias posteriormente apunta a otro objeto.

```csharp
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetSerial`.

#### 2. GetSerial

El método `GetSerial` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetSerial`.

Resultado del comando externo: String del formato "0x40001234": un objeto único serial/ID, ocho dígitos hex después de 0x. El nombre no resuelto lo da "0x00000000". Este no es type. El texto numérico se formatea incluso si no se carga dicho objeto; GetSerial no verifica por sí mismo Exists.


## Ejemplos

### Consigue ID tu personaje

```vb
# Consigue ID tu personaje
#
# Resuelve el nombre del objeto en su serial y formatea serial como una cadena hex.
#
# String de la forma "0x40001234" es un objeto único serial/ID, ocho dígitos hex después de 0x.
# El nombre no resuelto lo da "0x00000000". Este no es type. El texto numérico se formatea
# incluso si no se carga dicho objeto; GetSerial no verifica por sí mismo Exists.

SUB Main()
    # No hay parámetros, se selecciona self.
    # serial - Cadena hex. El valor 0x00000000 significa la ausencia de un carácter serial.

    # No hay parámetros, se selecciona self.
    VAR serial = UO.GetSerial()
    UO.Print(serial)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay parámetros, se selecciona self.
- serial - Cadena hex. El valor 0x00000000 significa la ausencia de un carácter serial.

### Es seguro usar el apellido que elegiste

```vb
# Es seguro usar el apellido que elegiste
#
# Resuelve el nombre del objeto en su serial y formatea serial como una cadena hex.
#
# String de la forma "0x40001234" es un objeto único serial/ID, ocho dígitos hex después de 0x.
# El nombre no resuelto lo da "0x00000000". Este no es type. El texto numérico se formatea
# incluso si no se carga dicho objeto; GetSerial no verifica por sí mismo Exists.

SUB Main()
    # id="lasttarget" se resuelve en serial del último objetivo.
    # Exists comprueba la presencia del objeto, GetName lee su nombre conocido por el cliente.

    # id="lasttarget" se resuelve en serial del último objetivo.
    VAR serial = UO.GetSerial('lasttarget')
    IF UO.Exists(serial) THEN
        UO.Print(UO.GetName(serial))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- id="lasttarget" se resuelve en serial del último objetivo.
- Exists comprueba la presencia del objeto, GetName lee su nombre conocido por el cliente.

### Comparar representaciones numéricas

```vb
# Comparar representaciones numéricas
#
# Resuelve el nombre del objeto en su serial y formatea serial como una cadena hex.
#
# String de la forma "0x40001234" es un objeto único serial/ID, ocho dígitos hex después de 0x.
# El nombre no resuelto lo da "0x00000000". Este no es type. El texto numérico se formatea
# incluso si no se carga dicho objeto; GetSerial no verifica por sí mismo Exists.

SUB Main()
    # id es una cadena con decimal serial 1073746484.
    # El resultado 0x40001234 muestra el formato. Este es un ejemplo de número, no crea un objeto y
    # no garantiza su existencia.

    # id es una cadena con decimal serial 1073746484.
    VAR serial = UO.GetSerial('1073746484')
    UO.Print(serial)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- id es una cadena con decimal serial 1073746484.
- El resultado 0x40001234 muestra el formato. Este es un ejemplo de número, no crea un objeto y no garantiza su existencia.

---

[ru](API-UO-GetSerial) · [en](API-UO-GetSerial-en) · [uk](API-UO-GetSerial-uk) · [de](API-UO-GetSerial-de) · [fr](API-UO-GetSerial-fr) · [it](API-UO-GetSerial-it) · [es](API-UO-GetSerial-es) · [zh-tw](API-UO-GetSerial-zh-tw) · [ja](API-UO-GetSerial-ja) · [ko](API-UO-GetSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
