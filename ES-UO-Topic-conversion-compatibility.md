[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# Conversión y compatibilidad

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Convierte números, serial y formatos de secuencias de comandos heredados. Un nombre compatible puede tener restricciones o una operación explícitamente prohibida; esto se indica en la tarjeta.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Hex / int | [UO.Hex2Int](ES-UO-Topic-conversion-compatibility#uo-hex2int) · [UO.Int2Hex](ES-UO-Topic-conversion-compatibility#uo-int2hex) |
| EUO ↔ Injection | [UO.EUO2ID](ES-UO-Topic-conversion-compatibility#uo-euo2id) · [UO.EUO2Type](ES-UO-Topic-conversion-compatibility#uo-euo2type) · [UO.EUO2Inj](ES-UO-Topic-conversion-compatibility#uo-euo2inj) · [UO.Inj2EUO](ES-UO-Topic-conversion-compatibility#uo-inj2euo) |
| EasyUO | [UO.GetEasyUO](ES-UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](ES-UO-Topic-profiles-configuration#uo-seteasyuo) |
| Conversión de tipo | [C# y biblioteca estándar](ES-CSharp-Language-Manual) [C# y biblioteca estándar](ES-CSharp-Language-Manual) [C# y biblioteca estándar](ES-CSharp-Language-Manual) [C# y biblioteca estándar](ES-CSharp-Language-Manual) [C# y biblioteca estándar](ES-CSharp-Language-Manual) · [C# y biblioteca estándar](ES-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Conversión

[UO.Hex2Int](ES-UO-Topic-conversion-compatibility#uo-hex2int) · [UO.Int2Hex](ES-UO-Topic-conversion-compatibility#uo-int2hex) · [UO.ScanInt](ES-UO-Topic-conversion-compatibility#uo-scanint) · [UO.EUO2ID](ES-UO-Topic-conversion-compatibility#uo-euo2id) · [UO.EUO2Inj](ES-UO-Topic-conversion-compatibility#uo-euo2inj) · [UO.EUO2Type](ES-UO-Topic-conversion-compatibility#uo-euo2type) · [UO.Inj2EUO](ES-UO-Topic-conversion-compatibility#uo-inj2euo)

### Límites de compatibilidad

[UO.BoxHack](ES-UO-Topic-conversion-compatibility#uo-boxhack) · [UO.ShutdownWindows](ES-UO-Topic-conversion-compatibility#uo-shutdownwindows)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.Int2Hex

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-conversion-compatibility#uo-int2hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-conversion-compatibility#uo-euo2id)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

## Referencia completa de comandos

---

<a name="uo-boxhack"></a>
## UO.BoxHack

[Українська](UO-Topic-conversion-compatibility#uo-boxhack) · [Русский](RU-UO-Topic-conversion-compatibility#uo-boxhack) · [English](EN-UO-Topic-conversion-compatibility#uo-boxhack) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-boxhack) · [Français](FR-UO-Topic-conversion-compatibility#uo-boxhack) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-boxhack) · [Español](ES-UO-Topic-conversion-compatibility#uo-boxhack) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-boxhack) · [日本語](JA-UO-Topic-conversion-compatibility#uo-boxhack) · [한국어](KO-UO-Topic-conversion-compatibility#uo-boxhack)

<a name="uo-boxhack-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.BoxHack();
```

Imprime un aviso de que ClassicUO no requiere el parche de cliente nativo heredado BoxHack.

<a name="uo-boxhack-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-boxhack-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-boxhack-comportamiento"></a>
### Comportamiento

- La rama ExecuteLegacyManualAlias solo llama a SystemMessage. No corrige el movimiento, la voz, los contenedores ni el protocolo de red.

<a name="uo-boxhack-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-boxhack-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.BoxHack");
UO.BoxHack();
```

<a name="uo-boxhack-1-aviso-de-compatibilidad-secuencia-de-comandos-directa"></a>
#### 1. Aviso de compatibilidad: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- El mensaje describe la falta de necesidad del parche antiguo.

```csharp
UO.BoxHack();
```

<a name="uo-boxhack-2-procedimiento-de-llamada-función-de-script"></a>
#### 2. Procedimiento de llamada: función de script

**Parámetros y flujo de ejecución:**

- El procedimiento de compatibilidad no cambia el mundo del juego.

```csharp
return  RunScenario();
 object? RunScenario()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.BoxHack();
}
```

<a name="uo-boxhack-3-continuación-de-guión---clase-de-guión"></a>
#### 3. Continuación de guión - Clase de guión

**Parámetros y flujo de ejecución:**

- Después del mensaje de diagnóstico, la ejecución continúa.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.BoxHack();
        UO.Print("continued");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-boxhack-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-boxhack-uoboxhack--uoboxhack"></a>
#### `UO.BoxHack()` — `UO.BoxHack()`

**Parámetros:** Sin parámetros.

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-4#helper-42d052e9ec1072e3).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-euo2id"></a>
## UO.EUO2ID

[Українська](UO-Topic-conversion-compatibility#uo-euo2id) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2id) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2id) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2id) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2id) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2id) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2id) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2id) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2id) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2id)

<a name="uo-euo2id-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.EUO2ID(object? euo);
```

Decodifica la notación literal EasyUO en base 26 con A=0.

<a name="uo-euo2id-parámetros"></a>
### Parámetros

- `euo` — Cadena/valor de EasyUO. Las letras se convierten a mayúsculas; se omiten los caracteres que no son letras.

<a name="uo-euo2id-valor-devuelto"></a>
### Valor devuelto

int: el valor numérico de 32-bit resultante; Esta no es una cadena hexadecimal.

<a name="uo-euo2id-comportamiento"></a>
### Comportamiento

- Calcula secuencialmente valor=valor*26+(letra-A). El acumulador uint se ejecuta sin control, por lo que el desbordamiento envuelve los bits 32. La cadena vacía y la cadena sin letras dan 0. No busca ningún objeto en el mundo.

<a name="uo-euo2id-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-euo2id-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.EUO2ID("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-euo2id-1-valor-de-una-sola-letra-guión-directo"></a>
#### 1. Valor de una sola letra: guión directo

**Parámetros y flujo de ejecución:**

- B codifica el número 1.

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2id-2-caracteres-que-no-son-letras-función-de-secuencia-de-comandos"></a>
#### 2. Caracteres que no son letras: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El caso no es importante; Se omiten el guión y el signo de exclamación.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2ID("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2id-3-entrada-nula-clase-de-secuencia-de-comandos"></a>
#### 3. Entrada nula: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- A codifica cero; el resultado no indica el objeto encontrado.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = UO.EUO2ID("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-euo2id-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-euo2id-uoeuo2ideuo--uoeuo2idany"></a>
#### `UO.EUO2ID(euo)` — `UO.EUO2ID(Any)`

**Parámetros:** `euo` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-B#helper-b32bf6513d81c2d9).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](ES-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-euo2inj"></a>
## UO.EUO2Inj

[Українська](UO-Topic-conversion-compatibility#uo-euo2inj) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2inj) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2inj) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2inj) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2inj) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2inj) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2inj) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2inj) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2inj) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2inj)

<a name="uo-euo2inj-firmas-de-c"></a>
### Firmas de C#

```csharp
string UO.EUO2Inj(object? easyValue);
```

Decodifica la notación literal EasyUO en base 26 con A=0.

<a name="uo-euo2inj-parámetros"></a>
### Parámetros

- `easyValue` — Cadena/valor de EasyUO. Las letras se convierten a mayúsculas; se omiten los caracteres que no son letras.

<a name="uo-euo2inj-valor-devuelto"></a>
### Valor devuelto

string es la cadena hexadecimal de la inyección del serial resultante.

<a name="uo-euo2inj-comportamiento"></a>
### Comportamiento

- Calcula secuencialmente valor=valor*26+(letra-A). El acumulador uint se ejecuta sin control, por lo que el desbordamiento envuelve los bits 32. La cadena vacía y la cadena sin letras dan 0. No busca ningún objeto en el mundo.

<a name="uo-euo2inj-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-euo2inj-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.EUO2Inj("B");
UO.Print("EUO2Inj: " + Convert.ToString(result));
```

<a name="uo-euo2inj-1-valor-de-una-sola-letra-guión-directo"></a>
#### 1. Valor de una sola letra: guión directo

**Parámetros y flujo de ejecución:**

- B codifica el número 1.

```csharp
var value = UO.EUO2Inj("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2inj-2-caracteres-que-no-son-letras-función-de-secuencia-de-comandos"></a>
#### 2. Caracteres que no son letras: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El caso no es importante; Se omiten el guión y el signo de exclamación.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Inj("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2inj-3-entrada-nula-clase-de-secuencia-de-comandos"></a>
#### 3. Entrada nula: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- A codifica cero; el resultado no indica el objeto encontrado.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = UO.EUO2Inj("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-euo2inj-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-euo2inj-uoeuo2injeasyvalue--uoeuo2injany"></a>
#### `UO.EUO2Inj(easyValue)` — `UO.EUO2Inj(Any)`

**Parámetros:** `easyValue` (Any)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.EUO2Inj`](ES-Runtime-Helpers-7#helper-799f5b754d15a611).
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `easyValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](ES-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(unchecked((int)value))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string EUO2Inj(InjectionValue easyValue)

        {

            uint value = 0;

            foreach (char c in easyValue.ToString().ToUpperInvariant())

            {

                if (c < 'A' || c > 'Z')

                    continue;

                value = unchecked(value * 26 + (uint)(c - 'A'));

            }

            return NumberConversions.ToHex(unchecked((int)value));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-euo2type"></a>
## UO.EUO2Type

[Українська](UO-Topic-conversion-compatibility#uo-euo2type) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2type) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2type) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2type) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2type) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2type) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2type) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2type) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2type) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2type)

<a name="uo-euo2type-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.EUO2Type(object? euo);
```

Decodifica la notación literal EasyUO en base 26 con A=0.

<a name="uo-euo2type-parámetros"></a>
### Parámetros

- `euo` — Cadena/valor de EasyUO. Las letras se convierten a mayúsculas; se omiten los caracteres que no son letras.

<a name="uo-euo2type-valor-devuelto"></a>
### Valor devuelto

int: el valor numérico de 32-bit resultante; Esta no es una cadena hexadecimal.

<a name="uo-euo2type-comportamiento"></a>
### Comportamiento

- Calcula secuencialmente valor=valor*26+(letra-A). El acumulador uint se ejecuta sin control, por lo que el desbordamiento envuelve los bits 32. La cadena vacía y la cadena sin letras dan 0. No busca ningún objeto en el mundo.

<a name="uo-euo2type-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-euo2type-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.EUO2Type("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-euo2type-1-valor-de-una-sola-letra-guión-directo"></a>
#### 1. Valor de una sola letra: guión directo

**Parámetros y flujo de ejecución:**

- B codifica el número 1.

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2type-2-caracteres-que-no-son-letras-función-de-secuencia-de-comandos"></a>
#### 2. Caracteres que no son letras: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El caso no es importante; Se omiten el guión y el signo de exclamación.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2type-3-entrada-nula-clase-de-secuencia-de-comandos"></a>
#### 3. Entrada nula: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- A codifica cero; el resultado no indica el objeto encontrado.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-euo2type-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-euo2type-uoeuo2typeeuo--uoeuo2typeany"></a>
#### `UO.EUO2Type(euo)` — `UO.EUO2Type(Any)`

**Parámetros:** `euo` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-C#helper-ce33b78a55472106).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](ES-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-hex2int"></a>
## UO.Hex2Int

[Українська](UO-Topic-conversion-compatibility#uo-hex2int) · [Русский](RU-UO-Topic-conversion-compatibility#uo-hex2int) · [English](EN-UO-Topic-conversion-compatibility#uo-hex2int) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-hex2int) · [Français](FR-UO-Topic-conversion-compatibility#uo-hex2int) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-hex2int) · [Español](ES-UO-Topic-conversion-compatibility#uo-hex2int) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-hex2int) · [日本語](JA-UO-Topic-conversion-compatibility#uo-hex2int) · [한국어](KO-UO-Topic-conversion-compatibility#uo-hex2int)

<a name="uo-hex2int-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.Hex2Int(object? value);
```

Convierte un valor numérico o texto numérico en un int.

<a name="uo-hex2int-parámetros"></a>
### Parámetros

- `value` — int, double, double-texto o texto hexadecimal con 0x. Se permiten espacios alrededor de los bordes y del letrero. Las cadenas de alias "self"/"lasttarget" no están permitidas aquí.

<a name="uo-hex2int-valor-devuelto"></a>
### Valor devuelto

int con bits 32; hexadecimal 0xFFFFFFFF da -1. double se trunca a cero con una verificación de rango. Matriz y null en NumberConversions.ToInt da 0.

<a name="uo-hex2int-comportamiento"></a>
### Comportamiento

- A pesar del nombre, se acepta texto decimal. El texto no válido indica FormatException, el tipo no admitido indica InvalidCastException; desbordamiento double: error de conversión.
- El formato inverso es UO.Int2Hex. Una transformación no prueba la existencia de un objeto.

<a name="uo-hex2int-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-hex2int-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Hex2Int("0x40001234");
UO.Print("Hex2Int: " + Convert.ToString(result));
```

<a name="uo-hex2int-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Convierte un valor numérico o texto numérico en un int.

```csharp
UO.Print(UO.Hex2Int("0x40001234"));
```

<a name="uo-hex2int-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- A pesar del nombre, se acepta texto decimal. El texto no válido indica FormatException, el tipo no admitido indica InvalidCastException; desbordamiento double: error de conversión.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Hex2Int("255"));
    UO.Print(UO.Hex2Int("0xFFFFFFFF"));
    return null;
}
```

<a name="uo-hex2int-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El formato inverso es UO.Int2Hex. Una transformación no prueba la existencia de un objeto.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var number = UO.Hex2Int("0x000000FF");
        UO.Print(UO.Int2Hex(number));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-hex2int-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-hex2int-uohex2intvalue--uohex2intany"></a>
#### `UO.Hex2Int(value)` — `UO.Hex2Int(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Hex2Int`](ES-Runtime-Helpers-A#helper-a02791b3a003926a).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Hex2Int(InjectionValue value) => NumberConversions.ToInt(value);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-inj2euo"></a>
## UO.Inj2EUO

[Українська](UO-Topic-conversion-compatibility#uo-inj2euo) · [Русский](RU-UO-Topic-conversion-compatibility#uo-inj2euo) · [English](EN-UO-Topic-conversion-compatibility#uo-inj2euo) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-inj2euo) · [Français](FR-UO-Topic-conversion-compatibility#uo-inj2euo) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-inj2euo) · [Español](ES-UO-Topic-conversion-compatibility#uo-inj2euo) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-inj2euo) · [日本語](JA-UO-Topic-conversion-compatibility#uo-inj2euo) · [한국어](KO-UO-Topic-conversion-compatibility#uo-inj2euo)

<a name="uo-inj2euo-firmas-de-c"></a>
### Firmas de C#

```csharp
string UO.Inj2EUO(object? serialValue);
```

Codifica el número de bits 32 serial con las letras A..Z para EasyUO.

<a name="uo-inj2euo-parámetros"></a>
### Parámetros

- `serialValue`: número hasta NumberConversions.ToInt, luego uint sin firmar con bits conservados. Para un alias, primero obtenga GetSerial/Hex2Int.

<a name="uo-inj2euo-valor-devuelto"></a>
### Valor devuelto

string son los dígitos base habituales 26 con A=0..Z=25. Cero da "A". Este no es un hexadecimal ni un nombre de objeto.

<a name="uo-inj2euo-comportamiento"></a>
### Comportamiento

- El algoritmo inserta la letra A + valor % 26 a la izquierda y divide uint por 26 a cero. Esta es la conversión del proyecto, no el número de columna de Excel A1.
- EUO2Inj realiza la conversión inversa a una cadena hexadecimal. La codificación no crea un objeto y no lo solicita al cliente.

<a name="uo-inj2euo-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-inj2euo-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Inj2EUO(0);
UO.Print("Inj2EUO: " + Convert.ToString(result));
```

<a name="uo-inj2euo-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Codifica el número de bits 32 serial con las letras A..Z para EasyUO.

```csharp
UO.Print(UO.Inj2EUO(0));
```

<a name="uo-inj2euo-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- El algoritmo inserta la letra A + valor % 26 a la izquierda y divide uint por 26 a cero. Esta es la conversión del proyecto, no el número de columna de Excel A1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

<a name="uo-inj2euo-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- EUO2Inj realiza la conversión inversa a una cadena hexadecimal. La codificación no crea un objeto y no lo solicita al cliente.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-inj2euo-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-inj2euo-uoinj2euoserialvalue--uoinj2euoany"></a>
#### `UO.Inj2EUO(serialValue)` — `UO.Inj2EUO(Any)`

**Parámetros:** `serialValue` (Any)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Inj2EUO`](ES-Runtime-Helpers-7#helper-747d9022e3296b9e).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serialValue)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string Inj2EUO(InjectionValue serialValue)

        {

            uint value = unchecked((uint)NumberConversions.ToInt(serialValue));

            if (value == 0)

                return "A";

            var result = new StringBuilder();

            while (value > 0)

            {

                result.Insert(0, (char)('A' + value % 26));

                value /= 26;

            }

            return result.ToString();

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-int2hex"></a>
## UO.Int2Hex

[Українська](UO-Topic-conversion-compatibility#uo-int2hex) · [Русский](RU-UO-Topic-conversion-compatibility#uo-int2hex) · [English](EN-UO-Topic-conversion-compatibility#uo-int2hex) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-int2hex) · [Français](FR-UO-Topic-conversion-compatibility#uo-int2hex) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-int2hex) · [Español](ES-UO-Topic-conversion-compatibility#uo-int2hex) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-int2hex) · [日本語](JA-UO-Topic-conversion-compatibility#uo-int2hex) · [한국어](KO-UO-Topic-conversion-compatibility#uo-int2hex)

<a name="uo-int2hex-firmas-de-c"></a>
### Firmas de C#

```csharp
string UO.Int2Hex(object? value);
```

Formatea un int como una cadena serial hexadecimal.

<a name="uo-int2hex-parámetros"></a>
### Parámetros

- `value` — texto int o numérico/hexadecimal; double se trunca a cero con una comprobación de desbordamiento. No se puede encontrar el alias del objeto.

<a name="uo-int2hex-valor-devuelto"></a>
### Valor devuelto

string "0xXXXXXXXX": ocho dígitos hexadecimales, todos 32 bits int. Un valor negativo se representa en complemento a dos.

<a name="uo-int2hex-comportamiento"></a>
### Comportamiento

- NumberConversions.ToInt realiza la conversión, luego ToHex usa el formato X8. Por ejemplo -1 da "0xFFFFFFFF". El texto numérico no válido provoca un error; Esta no es una prueba de la existencia de serial.
- Para representar un número, la conversión es suficiente; la presencia del objeto se comprueba mediante UO.Exists por separado.

<a name="uo-int2hex-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-int2hex-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Int2Hex(1073746484);
UO.Print("Int2Hex: " + Convert.ToString(result));
```

<a name="uo-int2hex-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Formatea un int como una cadena serial hexadecimal.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

<a name="uo-int2hex-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- NumberConversions.ToInt realiza la conversión, luego ToHex usa el formato X8. Por ejemplo -1 da "0xFFFFFFFF". El texto numérico no válido provoca un error; Esta no es una prueba de la existencia de serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

<a name="uo-int2hex-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Para representar un número, la conversión es suficiente; la presencia del objeto se comprueba mediante UO.Exists por separado.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-int2hex-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-int2hex-uoint2hexvalue--uoint2hexany"></a>
#### `UO.Int2Hex(value)` — `UO.Int2Hex(Any)`

**Parámetros:** `value` (Any)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Int2Hex`](ES-Runtime-Helpers-1#helper-19f8a4eace7437b6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](ES-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(NumberConversions.ToInt(value))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string Int2Hex(InjectionValue value) => NumberConversions.ToHex(NumberConversions.ToInt(value));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-scanint"></a>
## UO.ScanInt

[Українська](UO-Topic-conversion-compatibility#uo-scanint) · [Русский](RU-UO-Topic-conversion-compatibility#uo-scanint) · [English](EN-UO-Topic-conversion-compatibility#uo-scanint) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-scanint) · [Français](FR-UO-Topic-conversion-compatibility#uo-scanint) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-scanint) · [Español](ES-UO-Topic-conversion-compatibility#uo-scanint) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-scanint) · [日本語](JA-UO-Topic-conversion-compatibility#uo-scanint) · [한국어](KO-UO-Topic-conversion-compatibility#uo-scanint)

<a name="uo-scanint-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.ScanInt(object? textValue, object? startValue);
```

Encuentra el primer número double/hexadecimal con signo en la cadena, comenzando en la posición.

<a name="uo-scanint-parámetros"></a>
### Parámetros

- `textValue`: envía un mensaje de texto a través de ToString. Busca la primera coincidencia de la expresión regular [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` — int, posición cero UTF-16. Limitado a 0..text.Length; no indexar desde 1.

<a name="uo-scanint-valor-devuelto"></a>
### Valor devuelto

int es el primer número de bit 32 reconocido. No hay coincidencia o el número no encaja - 0; un cero real también da 0.

<a name="uo-scanint-comportamiento"></a>
### Comportamiento

- Regex.Match se aplica a la subcadena (inicio). Si la primera coincidencia no logra convertir TryStr2Int, no se buscan los siguientes números. La parte fraccionaria, como .5, no está incluida en el token numérico.
- Un inicio negativo se convierte en 0, un inicio más allá del final de la línea se convierte en texto.Longitud y el resultado es 0. La línea original no cambia.

<a name="uo-scanint-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-scanint-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.ScanInt("gold=123", 0);
UO.Print("ScanInt: " + Convert.ToString(result));
```

<a name="uo-scanint-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Encuentra el primer número double/hexadecimal con signo en la cadena, comenzando en la posición.

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

<a name="uo-scanint-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Regex.Match se aplica a la subcadena (inicio). Si la primera coincidencia no logra convertir TryStr2Int, no se buscan los siguientes números. La parte fraccionaria, como .5, no está incluida en el token numérico.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

<a name="uo-scanint-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Un inicio negativo se convierte en 0, un inicio más allá del final de la línea se convierte en texto.Longitud y el resultado es 0. La línea original no cambia.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-scanint-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-scanint-uoscaninttextvalue-startvalue--uoscanintanyany"></a>
#### `UO.ScanInt(textValue, startValue)` — `UO.ScanInt(Any,Any)`

**Parámetros:** `textValue` (Any), `startValue` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ScanInt`](ES-Runtime-Helpers-9#helper-93aa1a3abe2b81ca).
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `textValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(startValue)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ES-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(match.Value, out int value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int ScanInt(InjectionValue textValue, InjectionValue startValue)

        {

            string text = textValue.ToString() ?? string.Empty;

            int start = Math.Max(0, Math.Min(text.Length, NumberConversions.ToInt(startValue)));

            Match match = Regex.Match(text.Substring(start), @"[-+]?(?:0[xX][0-9A-Fa-f]+|\d+)", RegexOptions.CultureInvariant);

            return match.Success && NumberConversions.TryStr2Int(match.Value, out int value) ? value : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shutdownwindows"></a>
## UO.ShutdownWindows

[Українська](UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Русский](RU-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [English](EN-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Français](FR-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Español](ES-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [日本語](JA-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [한국어](KO-UO-Topic-conversion-compatibility#uo-shutdownwindows)

<a name="uo-shutdownwindows-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.ShutdownWindows(object? state);
```

Siempre rechaza un intento de apagar Windows desde un script.

<a name="uo-shutdownwindows-parámetros"></a>
### Parámetros

- `state`: el argumento heredado se almacena en la firma, pero no se utiliza: cualquier llamada se bloquea.

<a name="uo-shutdownwindows-valor-devuelto"></a>
### Valor devuelto

No hay un resultado normal: NativeSubrutineException con el mensaje "el cierre de Windows está bloqueado intencionalmente: es posible que los scripts no cierren Windows".

<a name="uo-shutdownwindows-comportamiento"></a>
### Comportamiento

- ExecuteLegacyManualAlias lanza una excepción inmediatamente. No se realiza ningún apagado, reinicio o inicio de un proceso externo.
- Los tres ejemplos muestran deliberadamente llamadas prohibidas y fallan cuando se ejecutan. No pueden utilizarse como condición para un cierre exitoso.

<a name="uo-shutdownwindows-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-shutdownwindows-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

```csharp
try { UO.ShutdownWindows(0); }
catch (Exception error) { UO.Print(error.Message); }
```

<a name="uo-shutdownwindows-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Siempre rechaza un intento de apagar Windows desde un script.

```csharp
UO.ShutdownWindows(0);
```

<a name="uo-shutdownwindows-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias lanza una excepción inmediatamente. No se realiza ningún apagado, reinicio o inicio de un proceso externo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ShutdownWindows(1);
    return null;
}
```

<a name="uo-shutdownwindows-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Los tres ejemplos muestran deliberadamente llamadas prohibidas y fallan cuando se ejecutan. No pueden utilizarse como condición para un cierre exitoso.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Print("The next command is expected to fail");
        UO.ShutdownWindows(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shutdownwindows-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="uo-shutdownwindows-uoshutdownwindowsstate--uoshutdownwindowsany"></a>
#### `UO.ShutdownWindows(state)` — `UO.ShutdownWindows(Any)`

**Parámetros:** `state` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ES-Runtime-Helpers-1#helper-1a75130fcbd459ed).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "shutdownwindows":

                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
