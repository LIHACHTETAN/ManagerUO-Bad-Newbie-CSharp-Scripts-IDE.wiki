# UO.GetColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el objeto hue y lo formatea como una cadena hexadecimal.

## Sintaxis exacta

```text
UO.GetColor() -> String
UO.GetColor(id:Any) -> String
```

## Parámetros

- `id` — Objeto Serial/ID, no graphic/type. Número, cadena hex, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia es verificada por Exists. El formulario registrado sin argumentos utiliza self.

## Devuelve

String del formato "0x0481" - hue/código de color, cuatro dígitos hex después de 0x. Para un objeto faltante, se devuelve "0x0000"; El mismo código ocurre para un artículo sin pintar. El color no es graphic/type ni exclusivo de serial.

## Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Consulta Exists y las condiciones de una acción específica.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetColor

Lee el objeto hue y lo formatea como una cadena hexadecimal. Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor. Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Consulta Exists y las condiciones de una acción específica.

```csharp
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetColor`.

#### 2. GetColor

El método `GetColor` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetColor`.

```csharp
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetColor`.

#### 3. GetColor

El método `GetColor` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetColor`.

Resultado del comando externo: String de la forma "0x0481" - hue/código de color, cuatro dígitos hex después de 0x. Para un objeto faltante, se devuelve "0x0000"; El mismo código ocurre para un artículo sin pintar. El color no es graphic/type ni exclusivo de serial.


## Ejemplos

### Descubre el color del último artículo.

```vb
# Descubre el color del último artículo.
#
# Lee el objeto hue y lo formatea como una cadena hexadecimal.
#
# String del formato "0x0481" - hue/código de color, cuatro dígitos hex después de 0x. Para un
# objeto faltante, se devuelve "0x0000"; El mismo código ocurre para un artículo sin pintar. El
# color no es graphic/type ni exclusivo de serial.

SUB Main()
    # id=lastobject - último objeto utilizado.
    # El resultado ya es una cadena hex y no requiere Int2Hex.

    # id=lastobject - último objeto utilizado.
    VAR hue = UO.GetColor('lastobject')
    UO.Print(hue)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- id=lastobject - último objeto utilizado.
- El resultado ya es una cadena hex y no requiere Int2Hex.

### Busca un objeto del mismo color.

```vb
# Busca un objeto del mismo color.
#
# Lee el objeto hue y lo formatea como una cadena hexadecimal.
#
# String del formato "0x0481" - hue/código de color, cuatro dígitos hex después de 0x. Para un
# objeto faltante, se devuelve "0x0000"; El mismo código ocurre para un artículo sin pintar. El
# color no es graphic/type ni exclusivo de serial.

SUB Main()
    # type y hue son características diferentes de la muestra; FindType acepta ambas
    # representaciones hex.
    # match: se encontró serial o una cadena vacía. El color no reemplaza a type.

    # type y hue son características diferentes de la muestra; FindType acepta ambas representaciones hex.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        VAR type = UO.GetGraphic(sample)
        VAR hue = UO.GetColor(sample)
        VAR match = UO.FindType(type, hue, 'backpack')
        UO.Print(match)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- type y hue son características diferentes de la muestra; FindType acepta ambas representaciones hex.
- match: se encontró serial o una cadena vacía. El color no reemplaza a type.

### Convierta hue a un número entero para comparar

```vb
# Convierta hue a un número entero para comparar
#
# Lee el objeto hue y lo formatea como una cadena hexadecimal.
#
# String del formato "0x0481" - hue/código de color, cuatro dígitos hex después de 0x. Para un
# objeto faltante, se devuelve "0x0000"; El mismo código ocurre para un artículo sin pintar. El
# color no es graphic/type ni exclusivo de serial.

SUB Main()
    # GetColor lee self; Hex2Int convierte texto hex a Integer.
    # El valor nulo hue no indica por sí solo si el personaje está presente en el mundo.

    # GetColor lee self; Hex2Int convierte texto hex a Integer.
    VAR hue = UO.Hex2Int(UO.GetColor('self'))
    IF hue = 0 THEN
        UO.Print('Hue is zero')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetColor lee self; Hex2Int convierte texto hex a Integer.
- El valor nulo hue no indica por sí solo si el personaje está presente en el mundo.

---

[ru](API-UO-GetColor) · [en](API-UO-GetColor-en) · [uk](API-UO-GetColor-uk) · [de](API-UO-GetColor-de) · [fr](API-UO-GetColor-fr) · [it](API-UO-GetColor-it) · [es](API-UO-GetColor-es) · [zh-tw](API-UO-GetColor-zh-tw) · [ja](API-UO-GetColor-ja) · [ko](API-UO-GetColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
