# UO.StopScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

一時停止中も含め、一つの実行にキャンセルを要求します。後で再開するための一時停止ではなく、その実行を終了させる操作です。

## 正確な構文

```text
UO.StopScript(ScriptIndex:Any) -> Unit
```

## パラメーター

- `ScriptIndex` — ScriptIndex は必須です。GetScriptsList で得られる現在の添字で、0、1、2…と続きます。serial、ファイル名、StartScript の戻り値ではありません。負数や存在しない添字では何も変わりません。

## 戻り値

Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

## 動作

- 対象はこのセッションの実行だけです。実行していないエディターのタブは対象ではありません。停止してもファイルは削除されず、サーバー接続も切断されません。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。
- キャンセルは協調的に行われ、一時停止の待機を解除してエンジンが要求を確認します。送信済みのサーバー操作は取り消されません。後処理が残っていても、実行はすぐに一覧から除外されます。元の添字が別の実行を指す可能性があるため、それで終了を確認しないでください。

### 内部関数：呼び出しから結果まで

以下は実際の C# メソッドです。FindNamedRun/FindFileRun は通常の Basic 補助関数で、例に完全な定義を含めています。

#### 1. ExecuteClientApiCompatibility

ディスパッチャーが添字を Integer、名前を String に変換し、ブリッジを呼び出して Unit を返します。

Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `ExecuteClientApiCompatibility`.

#### 2. StopScript

ブリッジが現在のセッションの実行管理へ操作を渡します。

対象はこのセッションの実行だけです。実行していないエディターのタブは対象ではありません。停止してもファイルは削除されず、サーバー接続も切断されません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `StopScript`.

#### 3. StopScript

キャンセルは協調的に行われ、一時停止の待機を解除してエンジンが要求を確認します。送信済みのサーバー操作は取り消されません。後処理が残っていても、実行はすぐに一覧から除外されます。元の添字が別の実行を指す可能性があるため、それで終了を確認しないでください。

他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 関数 `StopScript`.

#### 4. TryStop

TryStop がキャンセルを要求し、PauseGate を開いて停止中の実行を終了可能にします。

キャンセルは協調的に行われ、一時停止の待機を解除してエンジンが要求を確認します。送信済みのサーバー操作は取り消されません。後処理が残っていても、実行はすぐに一覧から除外されます。元の添字が別の実行を指す可能性があるため、それで終了を確認しないでください。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 関数 `TryStop`.

対象はこのセッションの実行だけです。実行していないエディターのタブは対象ではありません。停止してもファイルは削除されず、サーバー接続も切断されません。


## 使用例

### 一つの手続きを終了する

```vb
# 一つの手続きを終了する
#
# 一時停止中も含め、一つの実行にキャンセルを要求します。後で再開するための一時停止ではなく、その実行を終了させる操作です。
#
# Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

SUB Main()
    # MineOre は実行名です。-1 は渡さず、StopScript の後で元の添字を使い回しません。
    # 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait
    # を挟んで添字を保持しないでください。

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.StopScript(index)
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**パラメーターと実行の説明:**

- MineOre は実行名です。-1 は渡さず、StopScript の後で元の添字を使い回しません。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

### 一時停止中の実行を取り消す

```vb
# 一時停止中の実行を取り消す
#
# 一時停止中も含め、一つの実行にキャンセルを要求します。後で再開するための一時停止ではなく、その実行を終了させる操作です。
#
# Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

SUB Main()
    # 状態 2 を対象にします。StopScript は再開ではなく終了を要求し、他のタスクは継続します。
    # 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait
    # を挟んで添字を保持しないでください。

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 2 Then
            UO.StopScript(index)
        End If
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**パラメーターと実行の説明:**

- 状態 2 を対象にします。StopScript は再開ではなく終了を要求し、他のタスクは継続します。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

### 指定ファイルの実行を終了する

```vb
# 指定ファイルの実行を終了する
#
# 一時停止中も含め、一つの実行にキャンセルを要求します。後で再開するための一時停止ではなく、その実行を終了させる操作です。
#
# Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

SUB Main()
    # 絶対パスに一致する最初の実行だけを選びます。ファイル削除や、そのファイルの全手続きの停止ではありません。
    # 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait
    # を挟んで添字を保持しないでください。

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.StopScript(index)
    End If
END SUB

Function FindFileRun(wantedPath) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If LCase(Replace(UO.GetScriptPath(index), Chr(92), "/")) = LCase(Replace(wantedPath, Chr(92), "/")) Then
            Return index
        End If
    Next
    Return -1
End Function
```

**パラメーターと実行の説明:**

- 絶対パスに一致する最初の実行だけを選びます。ファイル削除や、そのファイルの全手続きの停止ではありません。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

---

[ru](API-UO-StopScript) · [en](API-UO-StopScript-en) · [uk](API-UO-StopScript-uk) · [de](API-UO-StopScript-de) · [fr](API-UO-StopScript-fr) · [it](API-UO-StopScript-it) · [es](API-UO-StopScript-es) · [zh-tw](API-UO-StopScript-zh-tw) · [ja](API-UO-StopScript-ja) · [ko](API-UO-StopScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
