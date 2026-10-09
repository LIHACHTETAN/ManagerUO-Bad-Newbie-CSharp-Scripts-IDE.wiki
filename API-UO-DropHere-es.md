# UO.DropHere

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Transfiere todo el elemento/pila especificado al suelo en el punto actual del personaje.

## Sintaxis exacta

```text
UO.DropHere(object:Any) -> Integer
```

## Parámetros

- `object` — Serial de un elemento/carácter específico: número, hex/cadena decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, o nombre guardado AddObject. Este no es type. El objeto debe estar cargado; Verifique Exists antes de continuar.

## Devuelve

Integer 1 — la solicitud de transferencia fue aceptada por el cliente; 0 - no completado. Esto no es serial ni una confirmación del servidor.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se ha registrado un formulario con exactamente un argumento. Para parte de la pila, utilice Drop(item,count) o MoveItem.
- X/Y/Z se toman del personaje durante la llamada. No se requiere DragItem previo.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Transfiere todo el elemento/pila especificado al suelo en el punto actual del personaje. Se ha registrado un formulario con exactamente un argumento. Para parte de la pila, utilice Drop(item,count) o MoveItem. X/Y/Z se toman del personaje durante la llamada. No se requiere DragItem previo.

```csharp
case "drophere":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));
                    return InjectionValue.False;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

Resultado del comando externo: Integer 1 - la solicitud de transferencia fue aceptada por el cliente; 0 - no completado. Esto no es serial ni una confirmación del servidor.


## Ejemplos

### Lanzar un artículo conocido

```vb
# Lanzar un artículo conocido
#
# Transfiere todo el elemento/pila especificado al suelo en el punto actual del personaje.
#
# Integer 1 — la solicitud de transferencia fue aceptada por el cliente; 0 - no completado. Esto
# no es serial ni una confirmación del servidor.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # object - serial, reemplazar por real.
    # Toda la pila se transfiere al personaje.

    # object - serial, reemplazar por real.
    VAR ok = UO.DropHere(0x40001234)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- object - serial, reemplazar por real.
- Toda la pila se transfiere al personaje.

### Usar nombre guardado

```vb
# Usar nombre guardado
#
# Transfiere todo el elemento/pila especificado al suelo en el punto actual del personaje.
#
# Integer 1 — la solicitud de transferencia fue aceptada por el cliente; 0 - no completado. Esto
# no es serial ni una confirmación del servidor.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # loot se especifica a través de AddObject.
    # Exists verifica la disponibilidad, no el permiso del servidor para migrar.

    # loot se especifica a través de AddObject.
    IF UO.Exists('loot') THEN
        VAR ok = UO.DropHere('loot')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- loot se especifica a través de AddObject.
- Exists verifica la disponibilidad, no el permiso del servidor para migrar.

### Manejar el rechazo del cliente

```vb
# Manejar el rechazo del cliente
#
# Transfiere todo el elemento/pila especificado al suelo en el punto actual del personaje.
#
# Integer 1 — la solicitud de transferencia fue aceptada por el cliente; 0 - no completado. Esto
# no es serial ni una confirmación del servidor.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

SUB Main()
    # ok — Integer 1/0.
    # Para confirmar el resultado del servidor, verifique la posición y el contenedor del artículo
    # por separado.

    # ok — Integer 1/0.
    VAR ok = UO.DropHere('loot')
    IF ok = 0 THEN
        UO.Print('Drop request was not accepted')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ok — Integer 1/0.
- Para confirmar el resultado del servidor, verifique la posición y el contenedor del artículo por separado.

---

[ru](API-UO-DropHere) · [en](API-UO-DropHere-en) · [uk](API-UO-DropHere-uk) · [de](API-UO-DropHere-de) · [fr](API-UO-DropHere-fr) · [it](API-UO-DropHere-it) · [es](API-UO-DropHere-es) · [zh-tw](API-UO-DropHere-zh-tw) · [ja](API-UO-DropHere-ja) · [ko](API-UO-DropHere-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
