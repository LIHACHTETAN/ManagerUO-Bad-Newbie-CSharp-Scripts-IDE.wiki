# Break

ClassicUO • Basic

<!-- yoko-manual: 1 -->
<!-- yoko-language-guide: 1 -->
<!-- yoko-locale: ru -->

Break завершает ближайший окружающий цикл в текущей процедуре. Используйте его, когда найден нужный предмет или больше не нужно повторять действие. Следующая итерация этого цикла не начинается.

## Точный синтаксис

```text
Break
```

## Параметры


## Возвращает

Ничего не возвращает. Это оператор управления, а не функция; присваивать его результат или сравнивать с True/False нельзя. Возвращаемые 8, 3 и 11 в примерах вычисляет Main.

## Поведение

- Пишите Break отдельной строкой, без параметров, скобок и UO. Работает в For, For Each, While, Do/Loop и Repeat/Until. IF и Select Case не являются целями: внутри них Break ищет окружающий цикл.
- Продолжение — после конца выбранного цикла. Внешние циклы продолжаются. При выходе выполняются Finally и освобождаются покидаемые ресурсы Using; ошибка при завершении может прервать переход. Уже выполненные действия не отменяются. Это не аварийная остановка остальных скриптов.
- Вне цикла Break остаётся совместимым пустым действием и выдаёт предупреждение SC010. Цикл вызывающей процедуры не учитывается. Для выхода из процедуры используйте Return, Exit Sub или Exit Function; для одного Select — Exit Select.

## Примеры

### 1. Первое подходящее значение

```vb
# items содержит 3, 8, 12; порог 5. Проверка для 8 записывает found=8 и завершает For Each. Значение 12 уже не проверяется. При отсутствии совпадений сохраняется -1.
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

**Разбор параметров и выполнения:**

items содержит 3, 8, 12; порог 5. Проверка для 8 записывает found=8 и завершает For Each. Значение 12 уже не проверяется. При отсутствии совпадений сохраняется -1.

### 2. Только внутренний цикл

```vb
# В каждой из трёх групп candidate=1 попадает в Case 1. Break выходит из внутреннего For, пропускает count+=100 и сохраняет внешний For. Main возвращает 3, а не 1 и не 303.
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

**Разбор параметров и выполнения:**

В каждой из трёх групп candidate=1 попадает в Case 1. Break выходит из внутреннего For, пропускает count+=100 и сохраняет внешний For. Main возвращает 3, а не 1 и не 303.

### 3. Завершение с Finally

```vb
# Первая попытка увеличивает attempts до 1. Break пропускает прибавление 100, но Finally увеличивает cleanup до 1. Затем Do заканчивается и Main возвращает 1*10+1=11.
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

**Разбор параметров и выполнения:**

Первая попытка увеличивает attempts до 1. Break пропускает прибавление 100, но Finally увеличивает cleanup до 1. Затем Do заканчивается и Main возвращает 1*10+1=11.

<!-- implementation references (not callable script procedures):
Parsing/injection.g4: break / BREAK
Analysis/InvalidBreakVisitor.cs: VisitCodeBlock / VisitBreak
Runtime/Instructions/Generator.cs: AddTransfer
Runtime/Interpreter.cs: Transfer / Finally / Using disposal
-->

---

[ru](API-Basic-Break) · [en](API-Basic-Break-en) · [uk](API-Basic-Break-uk) · [de](API-Basic-Break-de) · [fr](API-Basic-Break-fr) · [it](API-Basic-Break-it) · [es](API-Basic-Break-es) · [zh-tw](API-Basic-Break-zh-tw) · [ja](API-Basic-Break-ja) · [ko](API-Basic-Break-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
