# remain

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba una acción almacenada por el registrador SetRec para UseRec.

## Sintaxis exacta

```text
remain() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer Boolean: 1: la cadena de acción guardada no está vacía, 0: no hay ningún registro. Este no es el contador de colas, el número de jugadas restantes ni el tiempo. Llamar a UseRec no consume registro: después de llamar a remain, queda 1.

## Comportamiento

- SetRec borra la entrada anterior y habilita la captura del siguiente comando legacy compatible. Después de una captura, la grabación se desactiva; Se conservan el nombre y los argumentos escritos de la acción.
- remain solo lee la presencia de un registro. No hay un nombre separado UO.Remain en el directorio: llame a remain().

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. Remain

Comprueba una acción almacenada por el registrador SetRec para UseRec. SetRec borra la entrada anterior y habilita la captura del siguiente comando legacy compatible. Después de una captura, la grabación se desactiva; Se conservan el nombre y los argumentos escritos de la acción. remain solo lee la presencia de un registro. No hay un nombre separado UO.Remain en el directorio: llame a remain().

```csharp
public int Remain() => UO.RecordedActionRemain();
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `Remain`.

Resultado del comando externo: Integer Boolean: 1 - la línea de acción guardada no está vacía, 0 - no hay ningún registro. Este no es el contador de colas, el número de jugadas restantes ni el tiempo. Llamar a UseRec no consume registro: después de llamar a remain, queda 1.


## Ejemplos

### Ver disponibilidad

```vb
# Ver disponibilidad
#
# Comprueba una acción almacenada por el registrador SetRec para UseRec.
#
# Integer Boolean: 1: la cadena de acción guardada no está vacía, 0: no hay ningún registro.
# Este no es el contador de colas, el número de jugadas restantes ni el tiempo. Llamar a UseRec
# no consume registro: después de llamar a remain, queda 1.

SUB Main()
    # No hay argumentos; Se marca la acción guardada de este runtime.
    # 1 significa un registro no vacío, 0 significa su ausencia.

    # No hay argumentos; Se marca la acción guardada de este runtime.
    VAR available = remain()
    UO.Print('Recording available 1/0: ' + STR(available))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos; Se marca la acción guardada de este runtime.
- 1 significa un registro no vacío, 0 significa su ausencia.

### Grabar y repetir la configuración del nombre del objeto local

```vb
# Grabar y repetir la configuración del nombre del objeto local
#
# Comprueba una acción almacenada por el registrador SetRec para UseRec.
#
# Integer Boolean: 1: la cadena de acción guardada no está vacía, 0: no hay ningún registro.
# Este no es el contador de colas, el número de jugadas restantes ni el tiempo. Llamar a UseRec
# no consume registro: después de llamar a remain, queda 1.

SUB Main()
    # SetRec borra primero la acción anterior. El siguiente SetDefault se guarda con el nombre
    # saved_bag y el argumento backpack.
    # UseRec repite el SetDefault guardado. La grabación sigue estando disponible; Esto no es una
    # transferencia de objetos.

    # SetRec borra primero la acción anterior. El siguiente SetDefault se guarda con el nombre saved_bag y el argumento backpack.
    UO.SetRec()
    UO.SetDefault('saved_bag', 'backpack')
    IF remain() = 1 THEN
        UO.UseRec()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- SetRec borra primero la acción anterior. El siguiente SetDefault se guarda con el nombre saved_bag y el argumento backpack.
- UseRec repite el SetDefault guardado. La grabación sigue estando disponible; Esto no es una transferencia de objetos.

### Restablecer el registro y verificar el estado antes de la captura.

```vb
# Restablecer el registro y verificar el estado antes de la captura.
#
# Comprueba una acción almacenada por el registrador SetRec para UseRec.
#
# Integer Boolean: 1: la cadena de acción guardada no está vacía, 0: no hay ningún registro.
# Este no es el contador de colas, el número de jugadas restantes ni el tiempo. Llamar a UseRec
# no consume registro: después de llamar a remain, queda 1.

SUB Main()
    # Inmediatamente después de SetRec, la línea de entrada está vacía.
    # available recibe 0. La grabadora permanece encendida hasta el siguiente comando legacy
    # compatible; Leer remain en sí no escribe nada.

    # Inmediatamente después de SetRec, la línea de entrada está vacía.
    UO.SetRec()
    VAR available = remain()
    UO.Print(STR(available))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Inmediatamente después de SetRec, la línea de entrada está vacía.
- available recibe 0. La grabadora permanece encendida hasta el siguiente comando legacy compatible; Leer remain en sí no escribe nada.

---

[ru](API-remain) · [en](API-remain-en) · [uk](API-remain-uk) · [de](API-remain-de) · [fr](API-remain-fr) · [it](API-remain-it) · [es](API-remain-es) · [zh-tw](API-remain-zh-tw) · [ja](API-remain-ja) · [ko](API-remain-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
