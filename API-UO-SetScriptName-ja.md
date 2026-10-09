# UO.SetScriptName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

実行中の処理の表示名を変更します。一覧や GetScriptName で各処理を区別するために使います。

## 正確な構文

```text
UO.SetScriptName(ScriptIndex:Any, Value:Any) -> Unit
```

## パラメーター

- `ScriptIndex` — ScriptIndex は必須です。GetScriptsList で得られる現在の添字で、0、1、2…と続きます。serial、ファイル名、StartScript の戻り値ではありません。負数や存在しない添字では何も変わりません。
- `Value` — Value は必須で、String に変換されます。空白や空文字列も指定できます。現在の実行の表示名だけを変更し、ファイルやソース内の手続き名は変更しません。

## 戻り値

Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

## 動作

- 対象はこのセッションの実行だけです。実行していないエディターのタブは対象ではありません。停止してもファイルは削除されず、サーバー接続も切断されません。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。
- 現在の実行だけを改名します。次回の起動では元の手続き名になります。ファイル、Sub のソース、パス、手続きキーは変わりません。空や重複した名前も使えるので、必要ならパスで区別します。名前に paused と書いても実際の一時停止にはなりません。

### 内部関数：呼び出しから結果まで

以下は実際の C# メソッドです。FindNamedRun/FindFileRun は通常の Basic 補助関数で、例に完全な定義を含めています。

#### 1. ExecuteClientApiCompatibility

ディスパッチャーが添字を Integer、名前を String に変換し、ブリッジを呼び出して Unit を返します。

Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `ExecuteClientApiCompatibility`.

#### 2. SetScriptName

ブリッジが現在のセッションの実行管理へ操作を渡します。

対象はこのセッションの実行だけです。実行していないエディターのタブは対象ではありません。停止してもファイルは削除されず、サーバー接続も切断されません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `SetScriptName`.

#### 3. SetScriptName

現在の実行だけを改名します。次回の起動では元の手続き名になります。ファイル、Sub のソース、パス、手続きキーは変わりません。空や重複した名前も使えるので、必要ならパスで区別します。名前に paused と書いても実際の一時停止にはなりません。

他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 関数 `SetScriptName`.

#### 4. MarkRuntimeStateChanged

MarkRuntimeStateChanged が改名後に状態のリビジョンを進め、画面の表示名更新を可能にします。

現在の実行だけを改名します。次回の起動では元の手続き名になります。ファイル、Sub のソース、パス、手続きキーは変わりません。空や重複した名前も使えるので、必要ならパスで区別します。名前に paused と書いても実際の一時停止にはなりません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 関数 `MarkRuntimeStateChanged`.

対象はこのセッションの実行だけです。実行していないエディターのタブは対象ではありません。停止してもファイルは削除されず、サーバー接続も切断されません。


## 使用例

### 分かりやすい名前を付ける

```vb
# 分かりやすい名前を付ける
#
# 実行中の処理の表示名を変更します。一覧や GetScriptName で各処理を区別するために使います。
#
# Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

SUB Main()
    # 実行一覧から MineOre を探し、Mining に変えます。引用符内の名前は自由に置き換えられます。
    # 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait
    # を挟んで添字を保持しないでください。

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.SetScriptName(index, "Mining")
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

- 実行一覧から MineOre を探し、Mining に変えます。引用符内の名前は自由に置き換えられます。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

### ファイルで区別する

```vb
# ファイルで区別する
#
# 実行中の処理の表示名を変更します。一覧や GetScriptName で各処理を区別するために使います。
#
# Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

SUB Main()
    # wantedPath を自分の絶対パスに変えてください。最初の実行だけを改名し、ディスク上のファイルは移動しません。
    # 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait
    # を挟んで添字を保持しないでください。

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.SetScriptName(index, "Worker A")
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

- wantedPath を自分の絶対パスに変えてください。最初の実行だけを改名し、ディスク上のファイルは移動しません。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

### 表示名に状態を入れる

```vb
# 表示名に状態を入れる
#
# 実行中の処理の表示名を変更します。一覧や GetScriptName で各処理を区別するために使います。
#
# Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

SUB Main()
    # 状態 2 なら paused を名前に追加します。一回だけの表示変更なので、再開後に自動更新されず、実際の一時停止も制御しません。
    # 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait
    # を挟んで添字を保持しないでください。

    Dim index = FindNamedRun("Mining")
    If index >= 0 Then
        Dim newName = "Mining"
        If UO.GetScriptState(index) = 2 Then
            newName = "Mining (paused)"
        End If
        UO.SetScriptName(index, newName)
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

- 状態 2 なら paused を名前に追加します。一回だけの表示変更なので、再開後に自動更新されず、実際の一時停止も制御しません。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

---

[ru](API-UO-SetScriptName) · [en](API-UO-SetScriptName-en) · [uk](API-UO-SetScriptName-uk) · [de](API-UO-SetScriptName-de) · [fr](API-UO-SetScriptName-fr) · [it](API-UO-SetScriptName-it) · [es](API-UO-SetScriptName-es) · [zh-tw](API-UO-SetScriptName-zh-tw) · [ja](API-UO-SetScriptName-ja) · [ko](API-UO-SetScriptName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
