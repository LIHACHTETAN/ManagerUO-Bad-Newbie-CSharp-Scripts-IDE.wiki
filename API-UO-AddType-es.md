# UO.AddType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Almacena un nombre descriptivo para el tipo gráfico de un objeto o cuerpo mobile. Por ejemplo, después de UO.AddType("bandage", 0x0E21), puede buscar o usar vendas a través del nombre "bandage" sin repetir el número type en cada línea. Esta es una configuración de mapeo de nombre → Graphic, no crea un elemento ni recuerda un ID específico.

## Sintaxis exacta

```text
UO.AddType(name:Any) -> Unit
UO.AddType(name:Any, type:Any) -> Unit
```

## Parámetros

- `name` — La cadena requerida entre comillas es el nombre de su tipo. Se eliminan los espacios de los bordes, las mayúsculas y minúsculas no son importantes: "Bandage" y "bandage" son una entrada. Cadena vacía, nombre numérico, palabra any, carácter | y los personajes de control están prohibidos. Este es un valor de parámetro, no una nueva variable o comando UO: las llamadas posteriores también requieren comillas.
- `type` — Opcional Integer 0..65535: Graphic/type, por ejemplo 0x0E21 o 3617. Se acepta una cadena con un número decimal/hexadecimal o el nombre de un tipo ya guardado; este último copia su número actual, no crea una conexión entre nombres. No se aceptan ID de la forma 0x40001001, número negativo, fracción y nombre desconocido. Si no hay ningún argumento, aparece un cursor de selección: haga clic en el elemento cargado, incluso dentro del contenedor, o mobile. Se guarda el Graphic del objeto seleccionado; La superficie del suelo y las baldosas estáticas no son adecuadas.

## Devuelve

Unit: no hay valor de retorno. Escribir en línea aparte, sin VAR result = y sin comparación con True/1. El comando no devuelve el type, serial seleccionado ni un indicador de éxito. Al cancelar con el ratón se conserva la entrada anterior; si no había ningún nombre antes, permanece indefinido. La siguiente línea del script se ejecuta después de una cancelación normal, por lo que no active automáticamente la acción asumiendo que el usuario definitivamente ha seleccionado un nuevo elemento.

## Comportamiento

- El formulario AddType(name, type) almacena el número inmediatamente, sin cursor y sin acción de red. Una repetición con el mismo nombre reemplaza su tipo. Un valor erróneo no destruye la entrada anterior. El formulario AddType(name) está esperando ser seleccionado; Esc, reemplazar el cursor con otra acción o un objetivo inapropiado deja la entrada sin cambios. Detener por la fuerza el script interrumpe la espera y libera solo el cursor que le pertenece.
- Los nombres de los tipos se mantienen separados de AddObject: la misma palabra puede representar type en FindType y serial en UseObject. AddType("supply", 0x0E21) por sí solo no hace que UseObject("supply") sea válido. Para un artículo específico, utilice AddObject/GetSerial; para una familia de artículos: AddType y parámetro type.
- Los nombres se resuelven en los parámetros type para FindType (todas las formas), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround y WaitTargetObjectType. En máscaras de tipos GetMobiles/FindAnyType/WaitTarget puede combinar nombres mediante | o matriz; las reglas notoriety permanecen separadas. Las palabras human/near y otros filtros FindMobile no se anulan.
- También se admiten las opciones gráficas MassMove, MassPriceMove, AllPrice, MoveItems, AddIgnoreList/DeleteIgnoreList, SetBadObject, WaitTargetTile, Target completo, GetStaticArt y Morph. Esto no reemplaza ningún argumento numérico: cantidad, precio, color, capa, coordenadas, distancia, serial y Basic GetType no lea esta tabla. Wildcard -1 y 0xFFFF en los comandos de búsqueda conservan su propio significado; AddType no cambia las condiciones de búsqueda.
- Solo se guarda Graphic, sin color, cantidad, contenedor, nombre de artículo, capa o propiedades. Dos artículos del mismo tipo de colores diferentes requieren un color separado en la búsqueda. La entrada no confirma que el elemento exista actualmente, esté disponible o que el servidor permitirá la acción.
- En el cliente, la tabla hace referencia al estado actual Basic de este perfil y se incluye en el guardado normal del perfil. Un nuevo perfil limpio no recibe nombres de otras personas. Los nombres están disponibles para los scripts que utilizan este estado; El diccionario está protegido durante la lectura y escritura simultáneas. Las entradas antiguas correctas AddType con un número se transfieren automáticamente; la entrada anterior de solo nombre no contenía el type seleccionado y no se puede restaurar.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteLegacyManualAlias

Procesa exactamente una o dos posiciones de AddType y las transfiere a AddType.

El comando devuelve Unit; ya no agrega filas no utilizadas a una lista común.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. AddType

Comprueba la cadena name. En la segunda forma, permite un número/nombre listo; el primero pide IApiTypeSelectionBridge.SelectType.

Guarda la entrada solo después de un valor o selección correcto. La cancelación no borra el Graphic anterior.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddType`.

#### 3. SelectType

Utiliza SelectObject con el cursor perteneciente a la solicitud. Lee Graphic del objeto en vivo seleccionado Entity en la transmisión del juego.

Devuelve nullable Integer: Graphic o sin elección. Este es un resultado interno, no un resultado UO.AddType.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SelectType`.

#### 4. ResolveType

En parámetros específicos, type primero busca el nombre de la cadena en state.Types; de lo contrario, utiliza una conversión numérica.

Devuelve Graphic. No cambia la conversión general de números, funciones serial y Basic.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveType`.

#### 5. ParseTypeMask

Permite nombres dentro de cadenas con | y matrices, luego aplica el análisis de máscara existente.

No mezcla la tabla de tipos con notoriety; la máscara desconocida no se convierte en una búsqueda de todos los objetos.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseTypeMask`.

Los nombres se resuelven en las opciones gráficas, luego se aplican las reglas normales del comando correspondiente. Crear un nombre no realiza una acción del juego.


## Ejemplos

### Recoge una pila de oro encontrada

```vb
SUB Main()
    # El nombre se refiere al tipo de todas estas pilas, no solo a una ID.
    UO.AddType("gold_stack", 0x0EED)
    VAR item = UO.FindType("gold_stack", -1, "ground", 2)
    IF item = "" THEN
        UO.Print("No loaded gold stack within 2 tiles")
        RETURN
    END IF
    # 0 significa la pila completa; el resultado de la búsqueda es un serial específico.
    VAR moved = UO.MoveItem(item, 0, "backpack")
    IF moved = 0 THEN
        UO.Print("Move request failed")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- gold_stack - nombre; 0x0EED - Graphic oro. FindType: -1 - cualquier color, ground - tierra, 2 - radio de búsqueda. Se devuelve la cadena serial o una cadena vacía.
- MoveItem recibe los serial, 0 encontrados para toda la pila y backpack como destino. Esta es una pila, no todas las pilas del radio. La disponibilidad de la transferencia y el resultado real dependen del servidor; la definición de tipo en sí no contiene nada.

### Utilice el vendaje sólo si tiene poca salud.

```vb
SUB Main()
    UO.AddType("bandage", "0x0E21")
    IF UO.Life() >= UO.MaxHP() THEN
        RETURN
    END IF
    VAR bandage = UO.FindType("bandage", -1, "backpack", -1, TRUE)
    IF bandage = "" THEN
        UO.Print("No loaded bandages in backpack")
        RETURN
    END IF
    # Primero es el turno de self, luego usa el objeto encontrado.
    UO.WaitTargetObject("self")
    UO.UseObject(bandage)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El número de cadena 0x0E21 se almacena como Integer Graphic. Life/MaxHP compara el carácter HP. FindType busca recursivamente cualquier color en la mochila; -1 a distance utiliza un comportamiento de búsqueda estándar.
- self es el propósito de la aplicación, bandage después de FindType es una variable con serial. La cola del objetivo se prepara antes de usar el artículo. El script envía el uso y no afirma que el tratamiento ya se haya completado; Las reglas del temporizador/tratamiento dependen del servidor.

### Asigne su herramienta al mouse, aplíquela como un procedimiento separado

```vb
SUB Main()
    # La única configuración aquí es hacer clic en la herramienta en el contenedor.
    # Esc conserva la misma asignación; no hay ninguna acción automática.
    UO.AddType("my_tool")
END SUB

SUB UseSavedTool()
    # Ejecútelo por separado después de configurar correctamente my_tool.
    VAR used = UO.UseType("my_tool", -1, "backpack")
    IF used = 0 THEN
        UO.Print("No matching loaded tool in backpack")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Main solo enumera name, por lo que se abre el cursor. Se guarda el tipo de herramienta, no su ID ni su color. UseSavedTool es un procedimiento independiente normal BASIC, no un comando integrado.
- UseType busca una instancia de un tipo guardado de cualquier color en la mochila y la usa; devuelve Integer serial o 0 si falta. Si el nombre nunca se definió, es un error de argumento, no el resultado de 0. Después de la desasignación, Main no llama a UseSavedTool.

---

[ru](API-UO-AddType) · [en](API-UO-AddType-en) · [uk](API-UO-AddType-uk) · [de](API-UO-AddType-de) · [fr](API-UO-AddType-fr) · [it](API-UO-AddType-it) · [es](API-UO-AddType-es) · [zh-tw](API-UO-AddType-zh-tw) · [ja](API-UO-AddType-ja) · [ko](API-UO-AddType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
