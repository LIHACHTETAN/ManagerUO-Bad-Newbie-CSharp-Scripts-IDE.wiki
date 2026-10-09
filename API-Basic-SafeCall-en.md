# Safe Call

ClassicUO • Basic

<!-- yoko-manual: 1 -->
<!-- yoko-language-guide: 1 -->
<!-- yoko-locale: en -->

Safe Call is a compatibility prefix for an ordinary call. It adds no error protection, timeout, lock, or background execution.

## Exact syntax

```text
Safe Call FunctionName(arguments)
VAR value = Safe Call FunctionName(arguments)
```

## Parameters

- `FunctionName` — The name of an existing procedure/function. Game calls require UO.; BASIC built-ins use no prefix.
- `arguments` — The normal arguments of the selected function. Parentheses are required. Use spaces between Safe and Call.

## Returns

The original function result is returned. Unit still means no value; Safe Call does not convert the result to true/false.

## Behavior

- Execution stays in the current script flow with normal argument, ByRef, return and cancellation rules. No separate task is created.
- Errors are not suppressed. Use Try/Catch to handle them; Safe Call alone is not an error handler.
- The prefix is not allowed in RaiseEvent. New code can normally use FunctionName(...) directly. This is engine compatibility syntax, not a standard VB.NET construct.

## Examples

### 1. Call a user function

```vb
# Sum receives x=20 and y=22 and returns 42. Safe Call changes neither the result type nor the number.
FUNCTION Sum(x, y)
    RETURN x + y
END FUNCTION
SUB Main()
    RETURN Safe Call Sum(20, 22)
END SUB
```

**Parameter and execution notes:**

Sum receives x=20 and y=22 and returns 42. Safe Call changes neither the result type nor the number.

### 2. Use a built-in result in an expression

```vb
# Val receives "123" and returns a number. Adding 7 gives 130. Val is a BASIC built-in, so do not add UO.
SUB Main()
    VAR text = "123"
    RETURN Safe Call Val(text) + 7
END SUB
```

**Parameter and execution notes:**

Val receives "123" and returns a number. Adding 7 gives 130. Val is a BASIC built-in, so do not add UO.

### 3. Catch an error explicitly

```vb
# Fail explicitly throws an error. Catch receives it and sets caught to TRUE (1). Without Try/Catch it would propagate. The full Fail implementation is included below.
FUNCTION Fail()
    THROW "sample error"
END FUNCTION
SUB Main()
    VAR caught = FALSE
    TRY
        VAR value = Safe Call Fail()
    CATCH problem
        caught = TRUE
    END TRY
    RETURN caught
END SUB
```

**Parameter and execution notes:**

Fail explicitly throws an error. Catch receives it and sets caught to TRUE (1). Without Try/Catch it would propagate. The full Fail implementation is included below.

<!-- implementation references (not callable script procedures):
Parsing/injection.g4: call / SAFE_CALL
Runtime/Interpreter.cs: VisitCall
Analysis/EventValidator.cs: VisitRaiseEvent
-->

---

[ru](API-Basic-SafeCall) · [en](API-Basic-SafeCall-en) · [uk](API-Basic-SafeCall-uk) · [de](API-Basic-SafeCall-de) · [fr](API-Basic-SafeCall-fr) · [it](API-Basic-SafeCall-it) · [es](API-Basic-SafeCall-es) · [zh-tw](API-Basic-SafeCall-zh-tw) · [ja](API-Basic-SafeCall-ja) · [ko](API-Basic-SafeCall-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
