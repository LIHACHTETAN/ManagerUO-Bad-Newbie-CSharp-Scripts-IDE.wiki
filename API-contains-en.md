# contains

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Checks the presence of all bits of a mask, substring or array element depending on the types of arguments.

## Exact syntax

```text
contains(collection:Any, flag:Any) -> Integer
```

## Parameters

- `collection` — Integer for a bitmask, String for a substring, or Array for an element.
- `flag` — Integer-mask, String-substring or the desired array value, respectively.

## Returns

Integer Boolean: 1 - the condition is met, 0 - not. For the pair Integer, (collection AND mask)=mask is checked, so the null mask always gives 1. For strings, the empty substring matches. Nested Array and reference Object are compared by reference identity. Exception - Structure: values ​​of the same declared type with equal fields are equal; fields Array/Object retain their comparison rules. Search does not traverse nested arrays.

## Behavior

- Comparing external elements does not change the collection. Integer 1 is equal to Decimal 1.0, but the string "1" is not equal to them.
- To compare the contents of two different arrays, iterate over their elements explicitly; the same form Array does not mean equality.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. Contains

Checks the presence of all bits of a mask, substring or array element depending on the types of arguments. Comparing external elements does not change the collection. Integer 1 is equal to Decimal 1.0, but the string "1" is not equal to them. To compare the contents of two different arrays, iterate over their elements explicitly; the same appearance Array does not mean equality.

```csharp
public int Contains(InjectionValue collection, InjectionValue flag)
        {
            if (collection.Kind == InjectionValueKind.Integer && flag.Kind == InjectionValueKind.Integer)
                return (collection.Integer & flag.Integer) == flag.Integer ? 1 : 0;
            if (collection.Kind == InjectionValueKind.String && flag.Kind == InjectionValueKind.String)
                return collection.String.IndexOf(flag.String, StringComparison.Ordinal) >= 0 ? 1 : 0;
            if (collection.Kind == InjectionValueKind.Array)
                return collection.Array.Any(value => value == flag) ? 1 : 0;
            return 0;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; function `Contains`.

Result of the external command: Integer Boolean: 1 - the condition is met, 0 - not. For the pair Integer, (collection AND mask)=mask is checked, so the null mask always gives 1. For strings, the empty substring matches. Nested Array and reference Object are compared by reference identity. Exception - Structure: values ​​of the same declared type with equal fields are equal; fields Array/Object retain their comparison rules. Search does not traverse nested arrays.


## Examples

### Check list item

```vb
# Check list item
#
# Checks the presence of all bits of a mask, substring or array element depending on the types
# of arguments.
#
# Integer Boolean: 1 - the condition is met, 0 - not. For the pair Integer, (collection AND
# mask)=mask is checked, so the null mask always gives 1. For strings, the empty substring
# matches. Nested Array and reference Object are compared by reference identity. Exception -
# Structure: values ​​of the same declared type with equal fields are equal; fields Array/Object
# retain their comparison rules. Search does not traverse nested arrays.

SUB Main()
    # DIM values(1) creates two elements. The first argument of the command is Array, the second is
    # the number 20.
    # A match at the external level gives 1; the element index is not returned.

    # DIM values(1) creates two elements. The first argument of the command is Array, the second is the number 20.
    DIM values(1)
    values[0] = 10
    values[1] = 20
    IF contains(values, 20) THEN
        UO.Print('20 is in the array')
    END IF
END SUB
```

**Parameter and execution notes:**

- DIM values(1) creates two elements. The first argument of the command is Array, the second is the number 20.
- A match at the external level gives 1; the element index is not returned.

### Don't confuse numeric text with numbers

```vb
# Don't confuse numeric text with numbers
#
# Checks the presence of all bits of a mask, substring or array element depending on the types
# of arguments.
#
# Integer Boolean: 1 - the condition is met, 0 - not. For the pair Integer, (collection AND
# mask)=mask is checked, so the null mask always gives 1. For strings, the empty substring
# matches. Nested Array and reference Object are compared by reference identity. Exception -
# Structure: values ​​of the same declared type with equal fields are equal; fields Array/Object
# retain their comparison rules. Search does not traverse nested arrays.

SUB Main()
    # DIM values(0) creates one element. The search string "10" differs in appearance from Integer
    # 10.
    # Result 0; The command does not perform the implicit val on strings.

    # DIM values(0) creates one element. The search string "10" differs in appearance from Integer 10.
    DIM values(0)
    values[0] = 10
    UO.Print(STR(contains(values, '10')))
END SUB
```

**Parameter and execution notes:**

- DIM values(0) creates one element. The search string "10" differs in appearance from Integer 10.
- Result 0; The command does not perform the implicit val on strings.

### Check reference to nested array

```vb
# Check reference to nested array
#
# Checks the presence of all bits of a mask, substring or array element depending on the types
# of arguments.
#
# Integer Boolean: 1 - the condition is met, 0 - not. For the pair Integer, (collection AND
# mask)=mask is checked, so the null mask always gives 1. For strings, the empty substring
# matches. Nested Array and reference Object are compared by reference identity. Exception -
# Structure: values ​​of the same declared type with equal fields are equal; fields Array/Object
# retain their comparison rules. Search does not traverse nested arrays.

SUB Main()
    # outer[0] contains the same array child; both DIM define a single index 0.
    # Result 1. Another separately created array with the same numbers would yield 0.

    # outer[0] contains the same array child; both DIM define a single index 0.
    DIM child(0)
    DIM outer(0)
    outer[0] = child
    UO.Print(STR(contains(outer, child)))
END SUB
```

**Parameter and execution notes:**

- outer[0] contains the same array child; both DIM define a single index 0.
- Result 1. Another separately created array with the same numbers would yield 0.

### Check bit set

```vb
# Check bit set
#
# Checks the presence of all bits of a mask, substring or array element depending on the types
# of arguments.
#
# Integer Boolean: 1 - the condition is met, 0 - not. For the pair Integer, (collection AND
# mask)=mask is checked, so the null mask always gives 1. For strings, the empty substring
# matches. Nested Array and reference Object are compared by reference identity. Exception -
# Structure: values ​​of the same declared type with equal fields are equal; fields Array/Object
# retain their comparison rules. Search does not traverse nested arrays.

SUB Main()
    # 7 has bits 1,2,4; the 3 mask requires the 1 and 2 bits at the same time.
    # Result 1. This is not a logical AND of two true numbers.

    # 7 has bits 1,2,4; the 3 mask requires the 1 and 2 bits at the same time.
    UO.Print(STR(contains(7, 3)))
END SUB
```

**Parameter and execution notes:**

- 7 has bits 1,2,4; the 3 mask requires the 1 and 2 bits at the same time.
- Result 1. This is not a logical AND of two true numbers.

### Find part of a string

```vb
# Find part of a string
#
# Checks the presence of all bits of a mask, substring or array element depending on the types
# of arguments.
#
# Integer Boolean: 1 - the condition is met, 0 - not. For the pair Integer, (collection AND
# mask)=mask is checked, so the null mask always gives 1. For strings, the empty substring
# matches. Nested Array and reference Object are compared by reference identity. Exception -
# Structure: values ​​of the same declared type with equal fields are equal; fields Array/Object
# retain their comparison rules. Search does not traverse nested arrays.

SUB Main()
    # Both arguments are String, so the exact substring is searched.
    # Result 1; the search is case sensitive and does not return position.

    # Both arguments are String, so the exact substring is searched.
    UO.Print(STR(contains('Iron ore', 'ore')))
END SUB
```

**Parameter and execution notes:**

- Both arguments are String, so the exact substring is searched.
- Result 1; the search is case sensitive and does not return position.

---

[ru](API-contains) · [en](API-contains-en) · [uk](API-contains-uk) · [de](API-contains-de) · [fr](API-contains-fr) · [it](API-contains-it) · [es](API-contains-es) · [zh-tw](API-contains-zh-tw) · [ja](API-contains-ja) · [ko](API-contains-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
