# Rnd

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Returns a pseudo-random fraction with sequence control.

## Exact syntax

```text
Rnd() -> Decimal
Rnd(seedMode:Any) -> Decimal
```

## Parameters

- `seedMode` — Optional number. >0 or absence - the next number; 0 - repeat the last one (creates it the first time it is called); <0 - reinitializes the sequence using this value and returns its first number.

## Returns

Decimal in the half-interval [0,1): 0 is acceptable, 1 is not returned. This is not a random whole. The sequence belongs to the current runtime and is not intended for cryptography.

## Behavior

- A negative value resets the generator every time. To continue after Rnd(-123), call Rnd() or Rnd(1), rather than Rnd(-123) again.
- For integers in the inclusive range, use Random(min,max).

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. BasicRnd

Returns a pseudo-random fraction with sequence control. A negative value resets the generator every time. To continue after Rnd(-123), call Rnd() or Rnd(1), rather than Rnd(-123) again. For integers in the inclusive range, use Random(min,max).

```csharp
private double BasicRnd() => BasicRnd(1d);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicRnd`.

#### 2. BasicRnd

The `BasicRnd` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
private double BasicRnd(double seedMode)
        {
            lock (RandomLock)
            {
                if (seedMode < 0d)
                {
                    long bits = BitConverter.DoubleToInt64Bits(seedMode);
                    BasicRandom = new Random(unchecked((int)(bits ^ (bits >> 32))));
                }
                if (seedMode != 0d || !hasRandom)
                {
                    lastRandom = BasicRandom.NextDouble();
                    hasRandom = true;
                }
                return lastRandom;
            }
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `BasicRnd`.

#### 3. Register

The `Register` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
                    "RESULT -> natural logarithm as Decimal" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `Register`.

#### 4. Register

The `Register` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
                    "ARGUMENT -> position 1 seedMode: BASIC-compatible seed/repetition selector",
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `Register`.

Result of the external command: Decimal in the half-interval [0,1): 0 is acceptable, 1 is not returned. This is not a random whole. The sequence belongs to the current runtime and is not intended for cryptography.


## Examples

### New random fraction

```vb
# New random fraction
#
# Returns a pseudo-random fraction with sequence control.
#
# Decimal in the half-interval [0,1): 0 is acceptable, 1 is not returned. This is not a random
# whole. The sequence belongs to the current runtime and is not intended for cryptography.

SUB Main()
    # There are no arguments: the next element of the sequence is taken.
    # The result is no less than 0 and strictly less than 1.

    # There are no arguments: the next element of the sequence is taken.
    VAR value = Rnd()
    UO.Print(CStr(value))
END SUB
```

**Parameter and execution notes:**

- There are no arguments: the next element of the sequence is taken.
- The result is no less than 0 and strictly less than 1.

### Repeat last result

```vb
# Repeat last result
#
# Returns a pseudo-random fraction with sequence control.
#
# Decimal in the half-interval [0,1): 0 is acceptable, 1 is not returned. This is not a random
# whole. The sequence belongs to the current runtime and is not intended for cryptography.

SUB Main()
    # seedMode=0 repeats the already created result.
    # The comparison will yield 1 if between these lines there was no other call to Rnd in the same
    # runtime.

    # seedMode=0 repeats the already created result.
    VAR first = Rnd()
    VAR same = Rnd(0)
    UO.Print(STR(first = same))
END SUB
```

**Parameter and execution notes:**

- seedMode=0 repeats the already created result.
- The comparison will yield 1 if between these lines there was no other call to Rnd in the same runtime.

### Playable sequence

```vb
# Playable sequence
#
# Returns a pseudo-random fraction with sequence control.
#
# Decimal in the half-interval [0,1): 0 is acceptable, 1 is not returned. This is not a random
# whole. The sequence belongs to the current runtime and is not intended for cryptography.

SUB Main()
    # -123 resets the sequence; a call without an argument continues it.
    # The first and repeated will coincide. Repeated reset does not produce second.

    # -123 resets the sequence; a call without an argument continues it.
    VAR first = Rnd(-123)
    VAR second = Rnd()
    VAR repeated = Rnd(-123)
    UO.Print(STR(first = repeated))
END SUB
```

**Parameter and execution notes:**

- -123 resets the sequence; a call without an argument continues it.
- The first and repeated will coincide. Repeated reset does not produce second.

---

[ru](API-Rnd) · [en](API-Rnd-en) · [uk](API-Rnd-uk) · [de](API-Rnd-de) · [fr](API-Rnd-fr) · [it](API-Rnd-it) · [es](API-Rnd-es) · [zh-tw](API-Rnd-zh-tw) · [ja](API-Rnd-ja) · [ko](API-Rnd-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
