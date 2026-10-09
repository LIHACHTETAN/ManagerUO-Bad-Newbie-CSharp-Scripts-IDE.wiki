# Break

ClassicUO • Basic

<!-- yoko-manual: 1 -->
<!-- yoko-language-guide: 1 -->
<!-- yoko-locale: uk -->

Break завершує найближчий навколишній цикл у поточній процедурі. Застосовуйте після знаходження потрібного предмета або коли повторення більше не потрібне. Наступна ітерація не починається.

## Точний синтаксис

```text
Break
```

## Параметри


## Повертає

Нічого не повертає; це оператор, не функція. Не присвоюйте результат і не порівнюйте з True/False. Результати 8, 3, 11 обчислює Main.

## Поведінка

- Окремий рядок Break без параметрів, дужок і UO. Цикли: For, For Each, While, Do/Loop, Repeat/Until. IF і Select Case не є цілями; всередині них шукається навколишній цикл.
- Виконання триває після циклу, зовнішні цикли продовжуються. Виконуються Finally та звільнення покинутих Using; помилка завершення може перервати перехід. Попередні дії не скасовуються, інші скрипти не зупиняються.
- Поза циклом це сумісна порожня дія з попередженням SC010. Цикл процедури, що викликала поточну, не враховується. Для виходу з процедури: Return, Exit Sub, Exit Function; з Select: Exit Select.

## Приклади

### 1. Перше відповідне значення

```vb
# items: 3, 8, 12; поріг 5. Значення 8 записується у found і завершує For Each. 12 не перевіряється; без збігу залишається -1.
Option Explicit On
Sub Main()
    Var items = List()
    items.Add(3)
    items.Add(8)
    items.Add(12)
    Var found = -1
    For Each item In items
        If item >= 5 Then
            found = item
            Break
        End If
    Next
    Return found
End Sub
```

**Пояснення параметрів і виконання:**

items: 3, 8, 12; поріг 5. Значення 8 записується у found і завершує For Each. 12 не перевіряється; без збігу залишається -1.

### 2. Лише внутрішній цикл

```vb
# У кожній із трьох груп candidate=1 обирає Case 1. Break завершує внутрішній For, пропускає count+=100; зовнішній триває. Результат 3.
Option Explicit On
Sub Main()
    Var count = 0
    For Var group = 1 To 3
        For Var candidate = 1 To 4
            Select Case candidate
            Case 1
                count += 1
                Break
            End Select
            count += 100
        Next
    Next
    Return count
End Sub
```

**Пояснення параметрів і виконання:**

У кожній із трьох груп candidate=1 обирає Case 1. Break завершує внутрішній For, пропускає count+=100; зовнішній триває. Результат 3.

### 3. Завершення Finally

```vb
# Перша спроба дає attempts=1. Break пропускає +100, але Finally дає cleanup=1. Після Do результат 11.
Option Explicit On
Sub Main()
    Var attempts = 0
    Var cleanup = 0
    Do While attempts < 3
        Try
            attempts += 1
            Break
            attempts += 100
        Finally
            cleanup += 1
        End Try
    Loop
    Return attempts * 10 + cleanup
End Sub
```

**Пояснення параметрів і виконання:**

Перша спроба дає attempts=1. Break пропускає +100, але Finally дає cleanup=1. Після Do результат 11.

<!-- implementation references (not callable script procedures):
Parsing/injection.g4: break / BREAK
Analysis/InvalidBreakVisitor.cs: VisitCodeBlock / VisitBreak
Runtime/Instructions/Generator.cs: AddTransfer
Runtime/Interpreter.cs: Transfer / Finally / Using disposal
-->

---

[ru](API-Basic-Break) · [en](API-Basic-Break-en) · [uk](API-Basic-Break-uk) · [de](API-Basic-Break-de) · [fr](API-Basic-Break-fr) · [it](API-Basic-Break-it) · [es](API-Basic-Break-es) · [zh-tw](API-Basic-Break-zh-tw) · [ja](API-Basic-Break-ja) · [ko](API-Basic-Break-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
