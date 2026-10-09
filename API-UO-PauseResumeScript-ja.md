# UO.PauseResumeScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

実行中の処理一つについて、手動一時停止を切り替えます。処理の途中状態を保持したまま中断できます。

## 正確な構文

```text
UO.PauseResumeScript(ScriptIndex:Any) -> Unit
```

## パラメーター

- `ScriptIndex` — ScriptIndex は必須です。GetScriptsList で得られる現在の添字で、0、1、2…と続きます。serial、ファイル名、StartScript の戻り値ではありません。負数や存在しない添字では何も変わりません。

## 戻り値

Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

## 動作

- 対象はこのセッションの実行だけです。実行していないエディターのタブは対象ではありません。停止してもファイルは削除されず、サーバー接続も切断されません。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。
- 手動フラグの切り替えであり、常に再開する命令ではありません。手動停止と切断による停止は独立しており、前者を切り替えても後者は解除されません。状態 2 だけでは原因は分かりません。自分自身を停止したスクリプトは再開命令まで進めないため、IDE、マネージャー、別のスクリプトから再開してください。

### 内部関数：呼び出しから結果まで

以下は実際の C# メソッドです。FindNamedRun/FindFileRun は通常の Basic 補助関数で、例に完全な定義を含めています。

#### 1. ExecuteClientApiCompatibility

ディスパッチャーが添字を Integer、名前を String に変換し、ブリッジを呼び出して Unit を返します。

Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `ExecuteClientApiCompatibility`.

#### 2. PauseResumeScript

ブリッジが現在のセッションの実行管理へ操作を渡します。

対象はこのセッションの実行だけです。実行していないエディターのタブは対象ではありません。停止してもファイルは削除されず、サーバー接続も切断されません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `PauseResumeScript`.

#### 3. PauseResumeScript

手動フラグの切り替えであり、常に再開する命令ではありません。手動停止と切断による停止は独立しており、前者を切り替えても後者は解除されません。状態 2 だけでは原因は分かりません。自分自身を停止したスクリプトは再開命令まで進めないため、IDE、マネージャー、別のスクリプトから再開してください。

他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 関数 `PauseResumeScript`.

#### 4. ToggleManualPause

ToggleManualPause がロック内で ManualPaused を変更します。UpdateGate は両方の停止理由がなくなったときだけ実行を再開可能にします。

手動フラグの切り替えであり、常に再開する命令ではありません。手動停止と切断による停止は独立しており、前者を切り替えても後者は解除されません。状態 2 だけでは原因は分かりません。自分自身を停止したスクリプトは再開命令まで進めないため、IDE、マネージャー、別のスクリプトから再開してください。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 関数 `ToggleManualPause`.

対象はこのセッションの実行だけです。実行していないエディターのタブは対象ではありません。停止してもファイルは削除されず、サーバー接続も切断されません。


## 使用例

### 名前で切り替える

```vb
# 名前で切り替える
#
# 実行中の処理一つについて、手動一時停止を切り替えます。処理の途中状態を保持したまま中断できます。
#
# Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

SUB Main()
    # MineOre は実行名の例です。FindNamedRun は最初の一致の添字、なければ -1
    # を返します。別の制御スクリプトから呼び出してください。二回目は手動停止を元に戻す切り替えになります。
    # 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait
    # を挟んで添字を保持しないでください。

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- MineOre は実行名の例です。FindNamedRun は最初の一致の添字、なければ -1 を返します。別の制御スクリプトから呼び出してください。二回目は手動停止を元に戻す切り替えになります。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

### 実行中の場合だけ停止する

```vb
# 実行中の場合だけ停止する
#
# 実行中の処理一つについて、手動一時停止を切り替えます。処理の途中状態を保持したまま中断できます。
#
# Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

SUB Main()
    # = 1 の確認で実行中だけを対象にします。状態 2 は切断停止の場合もあるため、手動再開の指示には使いません。
    # 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait
    # を挟んで添字を保持しないでください。

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 1 Then
            UO.PauseResumeScript(index)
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

- = 1 の確認で実行中だけを対象にします。状態 2 は切断停止の場合もあるため、手動再開の指示には使いません。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

### ソースファイルで選ぶ

```vb
# ソースファイルで選ぶ
#
# 実行中の処理一つについて、手動一時停止を切り替えます。処理の途中状態を保持したまま中断できます。
#
# Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

SUB Main()
    # 絶対パスを自分のものに置き換えます。FindFileRun は大文字・小文字を区別せず、ファイルの最初の実行を選びます。同じファイルから複数の手続きが動くこともあります。
    # 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait
    # を挟んで添字を保持しないでください。

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- 絶対パスを自分のものに置き換えます。FindFileRun は大文字・小文字を区別せず、ファイルの最初の実行を選びます。同じファイルから複数の手続きが動くこともあります。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

---

[ru](API-UO-PauseResumeScript) · [en](API-UO-PauseResumeScript-en) · [uk](API-UO-PauseResumeScript-uk) · [de](API-UO-PauseResumeScript-de) · [fr](API-UO-PauseResumeScript-fr) · [it](API-UO-PauseResumeScript-it) · [es](API-UO-PauseResumeScript-es) · [zh-tw](API-UO-PauseResumeScript-zh-tw) · [ja](API-UO-PauseResumeScript-ja) · [ko](API-UO-PauseResumeScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
