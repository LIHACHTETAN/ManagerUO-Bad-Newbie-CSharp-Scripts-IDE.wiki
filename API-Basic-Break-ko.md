# Break

ClassicUO • Basic

<!-- yoko-manual: 1 -->
<!-- yoko-language-guide: 1 -->
<!-- yoko-locale: ko -->

Break는 현재 프로시저에서 가장 가까운 바깥 반복문을 끝냅니다. 필요한 아이템을 찾았을 때 등에 사용하며 그 반복문의 다음 반복은 시작하지 않습니다.

## 정확한 구문

```text
Break
```

## 매개변수


## 반환값

반환값이 없습니다. 함수가 아니므로 결과 대입이나 True/False 비교를 할 수 없습니다. 예제의 8, 3, 11은 Main이 계산합니다.

## 동작

- 인수, 괄호, UO 없이 Break만 한 줄에 씁니다. For, For Each, While, Do/Loop, Repeat/Until 지원. IF와 Select Case는 대상이 아니며 그 바깥 반복문을 찾습니다.
- 해당 반복문 다음으로 이동하며 바깥 반복문은 계속됩니다. 나가는 Finally와 Using 자원 해제를 실행하고 정리 오류는 이동을 중단할 수 있습니다. 이전 동작을 취소하거나 다른 스크립트를 멈추지 않습니다.
- 반복문 밖에서는 호환성을 위해 아무 동작 없이 SC010 경고를 냅니다. 호출한 프로시저의 반복문은 대상이 아닙니다. 프로시저 종료에는 Return, Exit Sub, Exit Function, Select 종료에는 Exit Select를 쓰세요.

## 예제

### 1. 첫 번째 일치값

```vb
# items는 3, 8, 12이고 기준은 5입니다. 8에서 found=8로 설정하고 For Each를 끝냅니다. 12는 검사하지 않으며 일치가 없으면 -1입니다.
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

**매개변수 및 실행 설명:**

items는 3, 8, 12이고 기준은 5입니다. 8에서 found=8로 설정하고 For Each를 끝냅니다. 12는 검사하지 않으며 일치가 없으면 -1입니다.

### 2. 안쪽 반복문만 종료

```vb
# 세 group 각각 candidate=1에서 Case 1을 실행합니다. Break는 안쪽 For와 count+=100을 건너뛰며 바깥 For는 계속됩니다. 결과는 3입니다.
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

**매개변수 및 실행 설명:**

세 group 각각 candidate=1에서 Case 1을 실행합니다. Break는 안쪽 For와 count+=100을 건너뛰며 바깥 For는 계속됩니다. 결과는 3입니다.

### 3. Finally 실행

```vb
# 첫 시도로 attempts=1. Break는 +100을 건너뛰지만 Finally로 cleanup=1이 됩니다. Do 이후 Main은 11을 반환합니다.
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

**매개변수 및 실행 설명:**

첫 시도로 attempts=1. Break는 +100을 건너뛰지만 Finally로 cleanup=1이 됩니다. Do 이후 Main은 11을 반환합니다.

<!-- implementation references (not callable script procedures):
Parsing/injection.g4: break / BREAK
Analysis/InvalidBreakVisitor.cs: VisitCodeBlock / VisitBreak
Runtime/Instructions/Generator.cs: AddTransfer
Runtime/Interpreter.cs: Transfer / Finally / Using disposal
-->

---

[ru](API-Basic-Break) · [en](API-Basic-Break-en) · [uk](API-Basic-Break-uk) · [de](API-Basic-Break-de) · [fr](API-Basic-Break-fr) · [it](API-Basic-Break-it) · [es](API-Basic-Break-es) · [zh-tw](API-Basic-Break-zh-tw) · [ja](API-Basic-Break-ja) · [ko](API-Basic-Break-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
