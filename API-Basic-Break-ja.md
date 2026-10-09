# Break

ClassicUO • Basic

<!-- yoko-manual: 1 -->
<!-- yoko-language-guide: 1 -->
<!-- yoko-locale: ja -->

Break は現在の手続きで最も内側にある外囲ループを終了します。目的のアイテム発見後などに使い、そのループの次の反復は始まりません。

## 正確な構文

```text
Break
```

## パラメーター


## 戻り値

戻り値はありません。関数ではないので代入や True/False との比較はできません。例の 8、3、11 は Main の計算結果です。

## 動作

- Break を単独行に書き、引数、括弧、UO は付けません。For、For Each、While、Do/Loop、Repeat/Until に対応。IF と Select Case は対象ではなく、その外のループが対象です。
- 対象ループの後へ進み、外側のループは続きます。退出する Finally と Using の資源解放を実行します。後処理エラーは移動を妨げる場合があります。既に行った動作を取り消さず、他のスクリプトも停止しません。
- ループ外では互換性のため何もせず、SC010 を警告します。呼び出し元のループは対象外。手続き終了は Return、Exit Sub、Exit Function、Select 終了は Exit Select を使います。

## 使用例

### 1. 最初の一致

```vb
# items は3、8、12、しきい値は5です。8で found=8 を記録し For Each を終了。12は検査せず、一致なしなら -1 のままです。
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

**パラメーターと実行の説明:**

items は3、8、12、しきい値は5です。8で found=8 を記録し For Each を終了。12は検査せず、一致なしなら -1 のままです。

### 2. 内側だけ終了

```vb
# 3つの group それぞれで candidate=1 が Case 1 に入ります。Break は内側 For を終了して count+=100 を飛ばし、外側は続行。結果3です。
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

**パラメーターと実行の説明:**

3つの group それぞれで candidate=1 が Case 1 に入ります。Break は内側 For を終了して count+=100 を飛ばし、外側は続行。結果3です。

### 3. Finally を実行

```vb
# 最初に attempts=1。Break は +100 を飛ばしますが Finally で cleanup=1 になります。Do の後、Main は11を返します。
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

**パラメーターと実行の説明:**

最初に attempts=1。Break は +100 を飛ばしますが Finally で cleanup=1 になります。Do の後、Main は11を返します。

<!-- implementation references (not callable script procedures):
Parsing/injection.g4: break / BREAK
Analysis/InvalidBreakVisitor.cs: VisitCodeBlock / VisitBreak
Runtime/Instructions/Generator.cs: AddTransfer
Runtime/Interpreter.cs: Transfer / Finally / Using disposal
-->

---

[ru](API-Basic-Break) · [en](API-Basic-Break-en) · [uk](API-Basic-Break-uk) · [de](API-Basic-Break-de) · [fr](API-Basic-Break-fr) · [it](API-Basic-Break-it) · [es](API-Basic-Break-es) · [zh-tw](API-Basic-Break-zh-tw) · [ja](API-Basic-Break-ja) · [ko](API-Basic-Break-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
