# MemoryStream

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Crea una secuencia binaria vacía en la memoria para instrucciones compatibles, como HTTP_Get(URL,stream).

## Sintaxis exacta

```text
MemoryStream() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Object MemoryStream, no Array y no una cadena. Sus métodos: Length()/Position() devuelven el tamaño/posición de Integer en bytes; ReadByte() - 0..255 o -1 al final; ToArray() - Array Integer-bytes. Clear(), Rewind(), SaveToFile(fileName) devuelven Unit.

## Comportamiento

- No hay parámetros de constructor. Clear restablece la longitud y la posición; Rewind coloca una posición en 0; ReadByte lo avanza un byte en caso de éxito.
- ToArray crea una copia de todos los bytes independientemente de la posición de lectura. SaveToFile(fileName) escribe estos bytes completamente en el archivo especificado, reemplazando el contenido anterior. La carpeta principal debe existir.
- Dos MemoryStream() separados son objetos diferentes incluso con los mismos bytes. La asignación a una segunda variable conserva una referencia al mismo objeto.

### Funciones internas: parámetros, estado e implementación real.

Se analiza la creación de MemoryStream y las operaciones posteriores de los ejemplos. El constructor crea una secuencia vacía; Luego se llama explícitamente a WriteLn y ReadNumber en el objeto.

#### 1. MemoryStream

Crea una secuencia binaria vacía en la memoria para instrucciones compatibles, como HTTP_Get(URL,stream). No hay parámetros de constructor. Clear restablece la longitud y la posición; Rewind coloca una posición en 0; ReadByte lo avanza un byte en caso de éxito. ToArray crea una copia de todos los bytes independientemente de la posición de lectura. SaveToFile(fileName) escribe estos bytes completamente en el archivo especificado, reemplazando el contenido anterior. La carpeta principal debe existir. Dos MemoryStream() separados son objetos diferentes incluso con los mismos bytes. La asignación a una segunda variable conserva una referencia al mismo objeto.

```csharp
public InjectionValue MemoryStream() => new InjectionValue(new MemoryStreamObject());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `MemoryStream`.

#### 2. MemoryStreamObject

El método `MemoryStreamObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal MemoryStreamObject() : base("MemoryStream")
        {
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Length", (Func<int>)Length));
            Register(new NativeSubrutineDefinition("Position", (Func<int>)Position));
            Register(new NativeSubrutineDefinition("Rewind", (Action)Rewind));
            Register(new NativeSubrutineDefinition("ReadByte", (Func<int>)ReadByte));
            Register(new NativeSubrutineDefinition("ToArray", (Func<InjectionValue>)ToArray));
            Register(new NativeSubrutineDefinition("SaveToFile", (Action<string>)SaveToFile));
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/MemoryStreamObject.cs`; función `MemoryStreamObject`.

El resultado del comando externo es Object MemoryStream, no Array ni una cadena. Sus métodos: Length()/Position() devuelven el tamaño/posición de Integer en bytes; ReadByte() - 0..255 o -1 al final; ToArray() - Array Integer-bytes. Clear(), Rewind(), SaveToFile(fileName) devuelven Unit.


## Ejemplos

### Comprobar si hay flujo vacío

```vb
# Comprobar si hay flujo vacío
#
# Crea una secuencia binaria vacía en la memoria para instrucciones compatibles, como
# HTTP_Get(URL,stream).
#
# Object MemoryStream, no Array y no una cadena. Sus métodos: Length()/Position() devuelven el
# tamaño/posición de Integer en bytes; ReadByte() - 0..255 o -1 al final; ToArray() - Array
# Integer-bytes. Clear(), Rewind(), SaveToFile(fileName) devuelven Unit.

SUB Main()
    # No hay argumentos; la nueva secuencia está vacía.
    # Length() da 0, ReadByte() da -1. -1 no es un byte válido.

    # No hay argumentos; la nueva secuencia está vacía.
    VAR stream = MemoryStream()
    UO.Print(STR(stream.Length()))
    UO.Print(STR(stream.ReadByte()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos; la nueva secuencia está vacía.
- Length() da 0, ReadByte() da -1. -1 no es un byte válido.

### Obtener datos binarios por HTTP

```vb
# Obtener datos binarios por HTTP
#
# Crea una secuencia binaria vacía en la memoria para instrucciones compatibles, como
# HTTP_Get(URL,stream).
#
# Object MemoryStream, no Array y no una cadena. Sus métodos: Length()/Position() devuelven el
# tamaño/posición de Integer en bytes; ReadByte() - 0..255 o -1 al final; ToArray() - Array
# Integer-bytes. Clear(), Rewind(), SaveToFile(fileName) devuelven Unit.

SUB Main()
    # HTTP_Get recibe URL y el objeto stream. Utilice su propio URL deseado; Cuando se ejecuta, este
    # ejemplo accede a la red.
    # ToArray devuelve una copia de los bytes, no el texto decodificado. El tamaño de 0 no confirma
    # por sí solo una respuesta exitosa de HTTP; tener en cuenta el contrato HTTP_Get.

    # HTTP_Get recibe URL y el objeto stream. Utilice su propio URL deseado; Cuando se ejecuta, este ejemplo accede a la red.
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    VAR bytes = stream.ToArray()
    UO.Print('Downloaded bytes: ' + STR(GetArrayLength(bytes)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- HTTP_Get recibe URL y el objeto stream. Utilice su propio URL deseado; Cuando se ejecuta, este ejemplo accede a la red.
- ToArray devuelve una copia de los bytes, no el texto decodificado. El tamaño de 0 no confirma por sí solo una respuesta exitosa de HTTP; tener en cuenta el contrato HTTP_Get.

### Vuelva a leer el primer byte y luego borre

```vb
# Vuelva a leer el primer byte y luego borre
#
# Crea una secuencia binaria vacía en la memoria para instrucciones compatibles, como
# HTTP_Get(URL,stream).
#
# Object MemoryStream, no Array y no una cadena. Sus métodos: Length()/Position() devuelven el
# tamaño/posición de Integer en bytes; ReadByte() - 0..255 o -1 al final; ToArray() - Array
# Integer-bytes. Clear(), Rewind(), SaveToFile(fileName) devuelven Unit.

SUB Main()
    # Después de HTTP_Get, se comprueba la presencia de bytes antes de la lectura. Rewind devuelve
    # la posición al principio.
    # Las dos lecturas del primer byte son iguales; Clear elimina todos los datos de la transmisión
    # al final. El objeto en sí permanece disponible para la siguiente solicitud.

    # Después de HTTP_Get, se comprueba la presencia de bytes antes de la lectura. Rewind devuelve la posición al principio.
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    IF stream.Length() > 0 THEN
        VAR first = stream.ReadByte()
        stream.Rewind()
        UO.Print(STR(first = stream.ReadByte()))
    END IF
    stream.Clear()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Después de HTTP_Get, se comprueba la presencia de bytes antes de la lectura. Rewind devuelve la posición al principio.
- Las dos lecturas del primer byte son iguales; Clear elimina todos los datos de la transmisión al final. El objeto en sí permanece disponible para la siguiente solicitud.

---

[ru](API-MemoryStream) · [en](API-MemoryStream-en) · [uk](API-MemoryStream-uk) · [de](API-MemoryStream-de) · [fr](API-MemoryStream-fr) · [it](API-MemoryStream-it) · [es](API-MemoryStream-es) · [zh-tw](API-MemoryStream-zh-tw) · [ja](API-MemoryStream-ja) · [ko](API-MemoryStream-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
