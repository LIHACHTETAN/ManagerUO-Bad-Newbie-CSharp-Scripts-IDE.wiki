# UO.IsMovable

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba las señales locales de portabilidad de un artículo conocido según las reglas de selección Classic UO.

## Sintaxis exacta

```text
UO.IsMovable(ObjID:Any) -> Integer
```

## Parámetros

- `ObjID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo.

## Devuelve

Integer 1: el artículo no se ha eliminado, no es multi y no está bloqueado por la regla local de peso/Movable para artículos en el suelo. Integer 0 - mobile, multi, elemento desconocido/eliminado o elemento bloqueado en el suelo. 1 no garantiza el éxito de Drag/MoveItem: el rango, el acceso, el estado del cursor y la decisión final del servidor se comprueban por separado.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.
- En el terreno, un elemento se considera bloqueado cuando su peso récord tiledata es mayor que 90 y falta la bandera del servidor Movable. El peso 90 y menores no requiere esta bandera.
- Dentro de un contenedor, no se aplica la regla de bloquear un artículo en el suelo. El peso de tiledata es un atributo de servicio aquí, y no GetQuantity ni el peso actual del personaje.
- Otra documentación del cliente puede tener descripciones de peso diferentes. La regla real de este cliente GameActions.PickUp se describe aquí.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Comprueba las señales locales de portabilidad de un artículo conocido según las reglas de selección Classic UO.

Formularios registrados:
```text
UO.IsMovable(ObjID:Any) -> Integer
```

Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.

Fragmento probado C#:
```csharp
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. IsMovable

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

Fragmento probado C#:
```csharp
public int IsMovable(int id) => Invoke(() =>
            _world.Items.Get(unchecked((uint)id)) is Item item
            && !item.IsDestroyed && !item.IsMulti
            && (!item.OnGround || !item.IsLocked) ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsMovable`.

Integer 1: el artículo no se ha eliminado, no es multi y no está bloqueado por la regla local de peso/Movable para artículos en el suelo. Integer 0 - mobile, multi, elemento desconocido/eliminado o elemento bloqueado en el suelo. 1 no garantiza el éxito de Drag/MoveItem: el rango, el acceso, el estado del cursor y la decisión final del servidor se comprueban por separado.


## Ejemplos

### Verifique el último elemento sin moverlo

```vb
# Verifique el último elemento sin moverlo
#
# Comprueba las señales locales de portabilidad de un artículo conocido según las reglas de selección Classic UO.
#
# Integer 1: el artículo no se elimina, no es multi y no está bloqueado por la regla de peso local/Movable para
# objetos en el suelo. Integer 0 - mobile, multi, artículo desconocido/eliminado o
# objeto bloqueado en el suelo. 1 no garantiza el éxito de Drag/MoveItem: alcance, acceso,
# el estado del cursor y la decisión final del servidor se verifican por separado.

SUB Main()
    # item - serial del último artículo utilizado. El número movable no es su cantidad.
    # El ejemplo no recoge nada ni envía nada al servidor.

    VAR item = UO.GetSerial('lastobject')
    VAR movable = UO.IsMovable(item)
    UO.Print('Locally movable 1/0: ' + STR(movable))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- item - serial del último artículo utilizado. El número movable no es su cantidad.
- El ejemplo no recoge nada ni envía nada al servidor.

### Calcule por separado el signo y la distancia.

```vb
# Calcule por separado el signo y la distancia.
#
# Comprueba las señales locales de portabilidad de un artículo conocido según las reglas de selección Classic UO.
#
# Integer 1: el artículo no se elimina, no es multi y no está bloqueado por la regla de peso local/Movable para
# objetos en el suelo. Integer 0 - mobile, multi, artículo desconocido/eliminado o
# objeto bloqueado en el suelo. 1 no garantiza el éxito de Drag/MoveItem: alcance, acceso,
# el estado del cursor y la decisión final del servidor se verifican por separado.

SUB Main()
    # Para un elemento en el suelo, GetDistance muestra el alcance conocido del cliente.
    # Incluso con movable=1 el objeto puede estar demasiado lejos. Un resultado positivo no
    # permiso del servidor para transferir.

    VAR item = UO.GetSerial('lasttarget')
    IF UO.Exists(item) THEN
        VAR movable = UO.IsMovable(item)
        VAR distance = UO.GetDistance(item)
        UO.Print('Movable: ' + STR(movable))
        UO.Print('Distance: ' + STR(distance))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Para un elemento en el suelo, GetDistance muestra el alcance conocido del cliente.
- Incluso con movable=1 el objeto puede estar demasiado lejos. Un resultado positivo no indica permiso del servidor para realizar la transferencia.

### Verifique toda la pila encontrada

```vb
# Verifique toda la pila encontrada
#
# Comprueba las señales locales de portabilidad de un artículo conocido según las reglas de selección Classic UO.
#
# Integer 1: el artículo no se elimina, no es multi y no está bloqueado por la regla de peso local/Movable para
# objetos en el suelo. Integer 0 - mobile, multi, artículo desconocido/eliminado o
# objeto bloqueado en el suelo. 1 no garantiza el éxito de Drag/MoveItem: alcance, acceso,
# el estado del cursor y la decisión final del servidor se verifican por separado.

SUB Main()
    # FindType selecciona un oro serial de cualquier color en la mochila.
    # IsMovable comprueba todo el artículo. GetQuantity lee por separado el número de unos; resultado
    # IsMovable no reemplaza este contador.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.IsMovable(item) THEN
            VAR units = UO.GetQuantity(item)
            UO.Print('Selected stack units: ' + STR(units))
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- FindType selecciona un oro serial de cualquier color en la mochila.
- IsMovable comprueba todo el artículo. GetQuantity lee por separado el número de unos; el resultado IsMovable no reemplaza este contador.

---

[ru](API-UO-IsMovable) · [en](API-UO-IsMovable-en) · [uk](API-UO-IsMovable-uk) · [de](API-UO-IsMovable-de) · [fr](API-UO-IsMovable-fr) · [it](API-UO-IsMovable-it) · [es](API-UO-IsMovable-es) · [zh-tw](API-UO-IsMovable-zh-tw) · [ja](API-UO-IsMovable-ja) · [ko](API-UO-IsMovable-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
