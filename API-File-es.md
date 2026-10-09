# File

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Crea un objeto para leer línea por línea de números enteros y escribir en un archivo local. La llamada File por sí sola no abre el archivo.

## Sintaxis exacta

```text
File(fileName:Any) -> Any
```

## Parámetros

- `fileName` — Ruta al archivo como una cadena. Una ruta absoluta selecciona una ubicación exacta; relativo se resuelve desde el directorio de trabajo del proceso del cliente. La carpeta principal debe existir.

## Devuelve

Object con los métodos Open(), Create(), Close(), WriteLn(value), ReadNumber(). Este es un objeto de secuencia de comandos, no un serial, ni un texto de contenido ni un identificador de Integer. Se producen errores de ruta/acceso al abrir o escribir.

## Comportamiento

- Open() abre un archivo existente para leerlo desde el principio. Create() crea un archivo para escribir o restablece completamente el contenido anterior; Este no es append. La repetición de Open/Create primero cierra el modo anterior.
- WriteLn(value) escribe la representación de cadena del valor y una nueva línea, luego vacía el búfer. El método devuelve Unit. Sin el modo, Create provoca un error en lugar de perder el registro silenciosamente.
- ReadNumber() lee la siguiente línea y devuelve Integer. Una cadena no numérica, una cadena vacía, un desbordamiento o un final de archivo dan como resultado 0. Este método no tiene una característica separada EOF; utilizar un número conocido de registros.
- Open/Create/Close devuelve Unit. Close libera el archivo; Close repetido es seguro. Cierre explícitamente el archivo cuando haya terminado. La apertura del script en el editor IDE se realiza mediante botones separados File/Open, y no mediante este objeto.

### Funciones internas: parámetros, estado e implementación real.

Se analiza la creación de File y las operaciones posteriores de los ejemplos. File(path) crea un identificador privado. Open, Create y Close son llamadas independientes a métodos de este objeto.

#### 1. File

Crea un objeto para leer línea por línea de números enteros y escribir en un archivo local. La llamada File por sí sola no abre el archivo. Open() abre un archivo existente para leerlo desde el principio. Create() crea un archivo para escribir o restablece completamente el contenido anterior; Este no es append. La repetición de Open/Create cierra primero el modo anterior. WriteLn(value) escribe la representación de cadena del valor y una nueva línea, luego vacía el búfer. El método devuelve Unit. Sin modo, Create provoca un error en lugar de perder silenciosamente el registro. ReadNumber() lee la siguiente línea y devuelve Integer. Una cadena no numérica, una cadena vacía, un desbordamiento o un final de archivo dan como resultado 0. Este método no tiene un signo separado EOF; utilizar un número conocido de registros. Open/Create/Close devuelve Unit. Close libera el archivo; repetir Close es seguro. Cierre explícitamente el archivo cuando haya terminado. La apertura del script en el editor IDE se realiza mediante botones separados File/Open, y no mediante este objeto.

```csharp
public InjectionValue File(InjectionValue fileName) => new InjectionValue(FileObject.Create((string)fileName));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `File`.

#### 2. Create

El método `Create` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal static FileObject Create(string fileName)
            => new FileObject(fileName);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; función `Create`.

#### 3. Create

El método `Create` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void Create()
        {
            Close();
            stream = File.Create(fileName);
            writer = new StreamWriter(stream);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; función `Create`.

#### 4. Open

El método `Open` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void Open()
        {
            Close();
            stream = File.OpenRead(fileName);
            reader = new StreamReader(stream);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; función `Open`.

#### 5. Close

El método `Close` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void Close()
        {
            try
            {
                // Dispose the wrappers before the underlying stream: a writer
                // still needs its stream to flush when changing access mode.
                writer?.Dispose();
                reader?.Dispose();
            }
            finally
            {
                stream?.Dispose();
                stream = null;
                reader = null;
                writer = null;
            }
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/FileObject.cs`; función `Close`.

Resultado del comando externo: Object con métodos Open(), Create(), Close(), WriteLn(value), ReadNumber(). Este es un objeto de secuencia de comandos, no un serial, ni un texto de contenido ni un identificador de Integer. Se producen errores de ruta/acceso al abrir o escribir.


## Ejemplos

### Crea un archivo con dos cadenas numéricas

```vb
# Crea un archivo con dos cadenas numéricas
#
# Crea un objeto para leer línea por línea de números enteros y escribir en un archivo local. La
# llamada File por sí sola no abre el archivo.
#
# Object con los métodos Open(), Create(), Close(), WriteLn(value), ReadNumber(). Este es un
# objeto de secuencia de comandos, no un serial, ni un texto de contenido ni un identificador de
# Integer. Se producen errores de ruta/acceso al abrir o escribir.

SUB Main()
    # fileName es una ruta relativa aproximada. Create sobrescribe completamente este archivo;
    # seleccione un nombre que no contenga los datos requeridos.
    # Dos WriteLn crean las cadenas 50 y 350. Estos métodos no devuelven el número de filas
    # escritas. Sale Close.

    # fileName es una ruta relativa aproximada. Create sobrescribe completamente este archivo; seleccione un nombre que no contenga los datos requeridos.
    VAR file = File('yoko-counts-example.txt')
    file.Create()
    file.WriteLn(50)
    file.WriteLn(350)
    file.Close()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- fileName es una ruta relativa aproximada. Create sobrescribe completamente este archivo; seleccione un nombre que no contenga los datos requeridos.
- Dos WriteLn crean las cadenas 50 y 350. Estos métodos no devuelven el número de filas escritas. Sale Close.

### Lee las famosas dos líneas.

```vb
# Lee las famosas dos líneas.
#
# Crea un objeto para leer línea por línea de números enteros y escribir en un archivo local. La
# llamada File por sí sola no abre el archivo.
#
# Object con los métodos Open(), Create(), Close(), WriteLn(value), ReadNumber(). Este es un
# objeto de secuencia de comandos, no un serial, ni un texto de contenido ni un identificador de
# Integer. Se producen errores de ruta/acceso al abrir o escribir.

SUB Main()
    # Antes de ejecutarse, el archivo debe contener dos cadenas numéricas, como en el ejemplo
    # anterior.
    # ReadNumber devuelve el número de cada fila por turno. 0 no demuestra éxito: también significa
    # EOF o una cadena no válida.

    # Antes de ejecutarse, el archivo debe contener dos cadenas numéricas, como en el ejemplo anterior.
    VAR file = File('yoko-counts-example.txt')
    file.Open()
    VAR count = file.ReadNumber()
    VAR delay = file.ReadNumber()
    file.Close()
    UO.Print('Count=' + STR(count) + '; delay=' + STR(delay))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Antes de ejecutarse, el archivo debe contener dos cadenas numéricas, como en el ejemplo anterior.
- ReadNumber devuelve el número de cada fila por turno. 0 no demuestra éxito: también significa EOF o una cadena no válida.

### Pasar de escritura a lectura con el mismo objeto

```vb
# Pasar de escritura a lectura con el mismo objeto
#
# Crea un objeto para leer línea por línea de números enteros y escribir en un archivo local. La
# llamada File por sí sola no abre el archivo.
#
# Object con los métodos Open(), Create(), Close(), WriteLn(value), ReadNumber(). Este es un
# objeto de secuencia de comandos, no un serial, ni un texto de contenido ni un identificador de
# Integer. Se producen errores de ruta/acceso al abrir o escribir.

SUB Main()
    # Create sobrescribe un archivo de ejemplo independiente, WriteLn sobrescribe 7.
    # Open cierra el modo de escritura y abre el modo de lectura desde el principio. value recibe 7.
    # No es necesario crear un segundo objeto File para la misma ruta.

    # Create sobrescribe un archivo de ejemplo independiente, WriteLn sobrescribe 7.
    VAR file = File('yoko-switch-example.txt')
    file.Create()
    file.WriteLn(7)
    file.Open()
    VAR value = file.ReadNumber()
    file.Close()
    UO.Print(STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Create sobrescribe un archivo de ejemplo independiente, WriteLn sobrescribe 7.
- Open cierra el modo de escritura y abre el modo de lectura desde el principio. value recibe 7. No es necesario crear un segundo objeto File para la misma ruta.

---

[ru](API-File) · [en](API-File-en) · [uk](API-File-uk) · [de](API-File-de) · [fr](API-File-fr) · [it](API-File-it) · [es](API-File-es) · [zh-tw](API-File-zh-tw) · [ja](API-File-ja) · [ko](API-File-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
