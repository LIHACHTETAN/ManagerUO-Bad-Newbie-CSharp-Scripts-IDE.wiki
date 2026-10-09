# UO.GetParalysed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el indicador de parálisis de un mobile conocido por el cliente.

## Sintaxis exacta

```text
UO.GetParalysed() -> Integer
UO.GetParalysed(value:Any) -> Integer
```

## Parámetros

- `value` — Serial/ID opcional del mobile: entero, cadena hexadecimal, self, lasttarget, otro alias estándar o nombre AddObject. No es graphic/type. Sin argumento se elige self. Un alias desconocido da 0; no abre un cursor de selección.

## Devuelve

Integer Boolean: 1 = TRUE si un mobile cargado tiene IsParalyzed; 0 = FALSE si falta el indicador, el mobile es desconocido o está eliminado, o el objeto es un item. No es la duración restante; 0 no garantiza que pueda moverse.

## Comportamiento

- Usa Paralyzed para comprobar el indicador de parálisis. Las variantes Is/Get, GetParalisa, Frozen y GetLocked leen el mismo indicador.
- La consulta es local. No aplica ni cura la parálisis, no espera a que termine y no solicita una actualización al servidor.
- Para esta comprobación, value = TRUE, value = 1 e IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El resultado es un indicador, no una cantidad ni un ID.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. RegisterCharacterGetterAliases

Lee el indicador de parálisis de un mobile conocido por el cliente. Usa Paralyzed para comprobar el indicador de parálisis. Las variantes Is/Get, GetParalisa, Frozen y GetLocked leen el mismo indicador. La consulta es local. No aplica ni cura la parálisis, no espera a que termine y no solicita una actualización al servidor. Para esta comprobación, value = TRUE, value = 1 e IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El resultado es un indicador, no una cantidad ni un ID.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

void AddState(Func<int, int> getter, params string[] names)
            {
                AddInteger(() => getter(bridge.Self), names);
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 1))
                        metadata.Add(new NativeSubrutineDefinition(name,
                            (Func<InjectionValue, int>)(value => getter(GetObject(value)))));
                }
            }

AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `RegisterCharacterGetterAliases`.

#### 2. GetLocked

El método `GetLocked` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLocked`.

Resultado del comando externo: Integer Boolean: 1 = TRUE - El mobile cargado tiene el indicador IsParalyzed; 0 = FALSE: sin marca, mobile es desconocido, eliminado o el objeto es un elemento. Este no es un momento de parálisis y no garantiza la capacidad de moverse con un resultado de 0.


## Ejemplos

### Comprobar self con TRUE

```vb
# Comprobar self con TRUE
#
# Lee el indicador de parálisis de un mobile conocido por el cliente.
#
# Integer Boolean: 1 = TRUE si un mobile cargado tiene IsParalyzed; 0 = FALSE si falta el
# indicador, el mobile es desconocido o está eliminado, o el objeto es un item. No es la
# duración restante; 0 no garantiza que pueda moverse.

SUB Main()
    # Los paréntesis vacíos eligen self. state guarda una instantánea; TRUE es la constante numérica
    # 1.
    # FALSE no descarta una pared, falta de stamina u otra causa que impida moverse.

    VAR state = UO.GetParalysed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los paréntesis vacíos eligen self. state guarda una instantánea; TRUE es la constante numérica 1.
- FALSE no descarta una pared, falta de stamina u otra causa que impida moverse.

### Comprobar el mobile seleccionado

```vb
# Comprobar el mobile seleccionado
#
# Lee el indicador de parálisis de un mobile conocido por el cliente.
#
# Integer Boolean: 1 = TRUE si un mobile cargado tiene IsParalyzed; 0 = FALSE si falta el
# indicador, el mobile es desconocido o está eliminado, o el objeto es un item. No es la
# duración restante; 0 no garantiza que pueda moverse.

SUB Main()
    # target guarda el serial del último objetivo como cadena hexadecimal. IsNpc comprueba un mobile
    # cargado, incluidos los jugadores.
    # El argumento elige ese target guardado. No abre un cursor ni cambia lasttarget.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetParalysed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- target guarda el serial del último objetivo como cadena hexadecimal. IsNpc comprueba un mobile cargado, incluidos los jugadores.
- El argumento elige ese target guardado. No abre un cursor ni cambia lasttarget.

### Esperar el final con un límite

```vb
# Esperar el final con un límite
#
# Lee el indicador de parálisis de un mobile conocido por el cliente.
#
# Integer Boolean: 1 = TRUE si un mobile cargado tiene IsParalyzed; 0 = FALSE si falta el
# indicador, el mobile es desconocido o está eliminado, o el objeto es un item. No es la
# duración restante; 0 no garantiza que pueda moverse.

SUB Main()
    # Como máximo diez esperas de 100 ms. Cada llamada sin argumento vuelve a leer self.
    # Después del bucle se comprueba por separado que self siga disponible. Se observa
    # aproximadamente un segundo más la ejecución; no se garantiza la recuperación.

    VAR attempts = 0
    WHILE UO.GetParalysed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.GetParalysed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Como máximo diez esperas de 100 ms. Cada llamada sin argumento vuelve a leer self.
- Después del bucle se comprueba por separado que self siga disponible. Se observa aproximadamente un segundo más la ejecución; no se garantiza la recuperación.

---

[ru](API-UO-GetParalysed) · [en](API-UO-GetParalysed-en) · [uk](API-UO-GetParalysed-uk) · [de](API-UO-GetParalysed-de) · [fr](API-UO-GetParalysed-fr) · [it](API-UO-GetParalysed-it) · [es](API-UO-GetParalysed-es) · [zh-tw](API-UO-GetParalysed-zh-tw) · [ja](API-UO-GetParalysed-ja) · [ko](API-UO-GetParalysed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
