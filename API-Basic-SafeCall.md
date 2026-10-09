# Safe Call

ClassicUO • Basic

<!-- yoko-manual: 1 -->
<!-- yoko-language-guide: 1 -->
<!-- yoko-locale: ru -->

Safe Call — совместимый префикс обычного вызова. Он не добавляет защиту от ошибок, тайм-аут, блокировку или фоновое выполнение.

## Точный синтаксис

```text
Safe Call FunctionName(arguments)
VAR value = Safe Call FunctionName(arguments)
```

## Параметры

- `FunctionName` — Имя существующей процедуры/функции. Игровые команды требуют UO.; встроенные функции BASIC пишутся без префикса.
- `arguments` — Обычные аргументы выбранной функции. Скобки обязательны. Между Safe и Call используются пробелы.

## Возвращает

Возвращается исходный результат вызываемой функции. Unit остаётся отсутствием значения; Safe Call не преобразует результат в true/false.

## Поведение

- Вызов выполняется в текущем потоке скрипта по обычным правилам аргументов, ByRef, возврата и остановки. Отдельная задача не создаётся.
- Ошибка не подавляется. Используйте Try/Catch для обработки; Safe Call сам по себе не является обработчиком ошибок.
- В RaiseEvent этот префикс не разрешён. Для нового кода обычно достаточно обычного FunctionName(...). Это совместимость данного движка, а не стандартная конструкция VB.NET.

## Примеры

### 1. Вызвать свою функцию

```vb
# Sum получает x=20 и y=22, возвращает 42. Safe Call не меняет возвращаемый тип или число.
FUNCTION Sum(x, y)
    RETURN x + y
END FUNCTION
SUB Main()
    RETURN Safe Call Sum(20, 22)
END SUB
```

**Разбор параметров и выполнения:**

Sum получает x=20 и y=22, возвращает 42. Safe Call не меняет возвращаемый тип или число.

### 2. Использовать результат встроенной функции в выражении

```vb
# Val получает строку "123" и возвращает число. К нему прибавляется 7; итог — 130. Val — встроенная функция BASIC, поэтому UO. не добавляется.
SUB Main()
    VAR text = "123"
    RETURN Safe Call Val(text) + 7
END SUB
```

**Разбор параметров и выполнения:**

Val получает строку "123" и возвращает число. К нему прибавляется 7; итог — 130. Val — встроенная функция BASIC, поэтому UO. не добавляется.

### 3. Перехватить ошибку явно

```vb
# Fail явно выбрасывает ошибку. Она доходит до Catch, где caught становится TRUE (1). Без Try/Catch ошибка распространялась бы дальше. Полный код Fail приведён ниже.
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

**Разбор параметров и выполнения:**

Fail явно выбрасывает ошибку. Она доходит до Catch, где caught становится TRUE (1). Без Try/Catch ошибка распространялась бы дальше. Полный код Fail приведён ниже.

<!-- implementation references (not callable script procedures):
Parsing/injection.g4: call / SAFE_CALL
Runtime/Interpreter.cs: VisitCall
Analysis/EventValidator.cs: VisitRaiseEvent
-->

---

[ru](API-Basic-SafeCall) · [en](API-Basic-SafeCall-en) · [uk](API-Basic-SafeCall-uk) · [de](API-Basic-SafeCall-de) · [fr](API-Basic-SafeCall-fr) · [it](API-Basic-SafeCall-it) · [es](API-Basic-SafeCall-es) · [zh-tw](API-Basic-SafeCall-zh-tw) · [ja](API-Basic-SafeCall-ja) · [ko](API-Basic-SafeCall-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
