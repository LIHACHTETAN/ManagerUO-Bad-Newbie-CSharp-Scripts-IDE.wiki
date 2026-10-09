# UO.DressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee o fija la pausa entre operaciones de equipo de este runtime para espaciar peticiones según las reglas del servidor.

## Sintaxis exacta

```text
UO.DressSpeed() -> Any
UO.DressSpeed(value:Any) -> Any
```

## Parámetros

- `value` — Milisegundos opcionales. Sin argumento lee; con argumento limita a 10..10000. Antes de configurarlo, un runtime nuevo puede devolver 0; el comando no permite escribir 0.

## Devuelve

Sin argumento: Integer, milisegundos actuales. Con argumento: Unit, sin valor; lee UO.DressSpeed() aparte después. No Boolean.

## Comportamiento

- EquipItems/UnequipItems aplican DressSpeed tras una petición aceptada antes de la siguiente; Disarm/Undress tras cada capa ocupada. Retirar también respeta DropDelay si se acepta. Otros runtimes no cambian; reducir pausas no evita reglas del servidor.
- [UO.EquipItems](API-UO-EquipItems-es) · [UO.UnequipItems](API-UO-UnequipItems-es) · [UO.DressSpeed](API-UO-DressSpeed-es) · [UO.DropDelay](API-UO-DropDelay-es) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-es)

### Funciones internas: de la llamada al resultado

EquipItems/UnequipItems aplican DressSpeed tras una petición aceptada antes de la siguiente; Disarm/Undress tras cada capa ocupada. Retirar también respeta DropDelay si se acepta. Otros runtimes no cambian; reducir pausas no evita reglas del servidor.

#### 1. SetDressSpeed

Milisegundos opcionales. Sin argumento lee; con argumento limita a 10..10000. Antes de configurarlo, un runtime nuevo puede devolver 0; el comando no permite escribir 0.

C# void: no devuelve valor.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SetDressSpeed`.




## Ejemplos

### DressSpeed — 1

```vb
# DressSpeed — 1
#
# Lee o fija la pausa entre operaciones de equipo de este runtime para espaciar peticiones según
# las reglas del servidor.
#
# Sin argumento: Integer, milisegundos actuales. Con argumento: Unit, sin valor; lee
# UO.DressSpeed() aparte después. No Boolean.

SUB Main()
    # Lee la pausa y elige un mínimo para el siguiente conjunto; 0 indica que aún no se configuró.

    VAR delay = UO.DressSpeed()
    IF delay < 350 THEN
        UO.DressSpeed(350)
    END IF
    RETURN UO.DressSpeed()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Lee la pausa y elige un mínimo para el siguiente conjunto; 0 indica que aún no se configuró.

### DressSpeed — 2

```vb
# DressSpeed — 2
#
# Lee o fija la pausa entre operaciones de equipo de este runtime para espaciar peticiones según
# las reglas del servidor.
#
# Sin argumento: Integer, milisegundos actuales. Con argumento: Unit, sin valor; lee
# UO.DressSpeed() aparte después. No Boolean.

SUB Main()
    # Fija 350 ms y lee el valor aparte. El setter devuelve Unit, no un resultado asignable.

    UO.DressSpeed(350)
    RETURN UO.DressSpeed()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Fija 350 ms y lee el valor aparte. El setter devuelve Unit, no un resultado asignable.

### DressSpeed — 3

```vb
# DressSpeed — 3
#
# Lee o fija la pausa entre operaciones de equipo de este runtime para espaciar peticiones según
# las reglas del servidor.
#
# Sin argumento: Integer, milisegundos actuales. Con argumento: Unit, sin valor; lee
# UO.DressSpeed() aparte después. No Boolean.

SUB Main()
    # ConfigureDressDelay recibe un ajuste del script. 15000 se limita a 10000 ms; devuelve el valor
    # guardado.

    RETURN ConfigureDressDelay(15000)
END SUB

FUNCTION ConfigureDressDelay(requested)
    UO.DressSpeed(requested)
    RETURN UO.DressSpeed()
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- ConfigureDressDelay recibe un ajuste del script. 15000 se limita a 10000 ms; devuelve el valor guardado.

---

[ru](API-UO-DressSpeed) · [en](API-UO-DressSpeed-en) · [uk](API-UO-DressSpeed-uk) · [de](API-UO-DressSpeed-de) · [fr](API-UO-DressSpeed-fr) · [it](API-UO-DressSpeed-it) · [es](API-UO-DressSpeed-es) · [zh-tw](API-UO-DressSpeed-zh-tw) · [ja](API-UO-DressSpeed-ja) · [ko](API-UO-DressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
