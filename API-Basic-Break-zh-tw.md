# Break

ClassicUO • Basic

<!-- yoko-manual: 1 -->
<!-- yoko-language-guide: 1 -->
<!-- yoko-locale: zh-tw -->

Break 結束目前程序中最內層的外圍迴圈。例如找到所需物品後停止搜尋。該迴圈不再開始下一次迭代。

## 完整語法

```text
Break
```

## 參數


## 傳回值

不回傳值。這是控制陳述式，不能賦值或與 True/False 比較。範例的 8、3、11 由 Main 計算。

## 行為

- 單獨寫 Break，不帶參數、括號或 UO。適用 For、For Each、While、Do/Loop、Repeat/Until。IF 和 Select Case 不是目標；其中的 Break 仍退出外圍迴圈。
- 接著執行迴圈之後的程式，外層迴圈繼續。退出時執行 Finally，釋放離開的 Using 資源；清理錯誤可能中斷跳轉。不撤銷先前動作，也不停止其他腳本。
- 沒有外圍迴圈時保留相容的無作用行為並提示 SC010。呼叫者的迴圈不算。退出程序使用 Return、Exit Sub 或 Exit Function；退出 Select 使用 Exit Select。

## 範例

### 1. 第一個符合值

```vb
# items 為 3、8、12，門檻 5。8 符合後設 found=8 並結束 For Each，不檢查 12。無符合時保持 -1。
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

**參數與執行說明:**

items 為 3、8、12，門檻 5。8 符合後設 found=8 並結束 For Each，不檢查 12。無符合時保持 -1。

### 2. 只退出內層

```vb
# 三個 group 各在 candidate=1 進入 Case 1。Break 退出內層 For，跳過 count+=100，外層繼續。結果為 3。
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

**參數與執行說明:**

三個 group 各在 candidate=1 進入 Case 1。Break 退出內層 For，跳過 count+=100，外層繼續。結果為 3。

### 3. 先執行 Finally

```vb
# 第一次設 attempts=1。Break 跳過 +100，但 Finally 設 cleanup=1。離開 Do 後 Main 回傳 11。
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

**參數與執行說明:**

第一次設 attempts=1。Break 跳過 +100，但 Finally 設 cleanup=1。離開 Do 後 Main 回傳 11。

<!-- implementation references (not callable script procedures):
Parsing/injection.g4: break / BREAK
Analysis/InvalidBreakVisitor.cs: VisitCodeBlock / VisitBreak
Runtime/Instructions/Generator.cs: AddTransfer
Runtime/Interpreter.cs: Transfer / Finally / Using disposal
-->

---

[ru](API-Basic-Break) · [en](API-Basic-Break-en) · [uk](API-Basic-Break-uk) · [de](API-Basic-Break-de) · [fr](API-Basic-Break-fr) · [it](API-Basic-Break-it) · [es](API-Basic-Break-es) · [zh-tw](API-Basic-Break-zh-tw) · [ja](API-Basic-Break-ja) · [ko](API-Basic-Break-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
