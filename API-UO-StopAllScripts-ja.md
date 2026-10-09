# UO.StopAllScripts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

呼び出し元を含む、現在のセッションのすべての Basic 実行を停止します。

## 正確な構文

```text
UO.StopAllScripts() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

## 動作

- 対象はこのセッションの実行だけです。実行していないエディターのタブは対象ではありません。停止してもファイルは削除されず、サーバー接続も切断されません。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。
- 引数はありません。実行中・一時停止中の処理、準備中の起動要求、再起動待ちもキャンセルします。呼び出し元も停止するため、必要な保存や報告は呼び出し前に行ってください。他のプロファイルやプロセスには作用しません。

### 内部関数：呼び出しから結果まで

以下は実際の C# メソッドです。FindNamedRun/FindFileRun は通常の Basic 補助関数で、例に完全な定義を含めています。

#### 1. ExecuteClientApiCompatibility

ディスパッチャーが添字を Integer、名前を String に変換し、ブリッジを呼び出して Unit を返します。

Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `ExecuteClientApiCompatibility`.

#### 2. StopAllScripts

ブリッジが現在のセッションの実行管理へ操作を渡します。

対象はこのセッションの実行だけです。実行していないエディターのタブは対象ではありません。停止してもファイルは削除されず、サーバー接続も切断されません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `StopAllScripts`.

#### 3. StopAll

引数はありません。実行中・一時停止中の処理、準備中の起動要求、再起動待ちもキャンセルします。呼び出し元も停止するため、必要な保存や報告は呼び出し前に行ってください。他のプロファイルやプロセスには作用しません。

他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 関数 `StopAll`.

#### 4. TerminateProcedures

TerminateProcedures("all") が実行と準備済み起動をキャンセルします。ネットワークの Disconnect は要求しません。

引数はありません。実行中・一時停止中の処理、準備中の起動要求、再起動待ちもキャンセルします。呼び出し元も停止するため、必要な保存や報告は呼び出し前に行ってください。他のプロファイルやプロセスには作用しません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 関数 `TerminateProcedures`.

対象はこのセッションの実行だけです。実行していないエディターのタブは対象ではありません。停止してもファイルは削除されず、サーバー接続も切断されません。


## 使用例

### 即座に全体を停止する

```vb
# 即座に全体を停止する
#
# 呼び出し元を含む、現在のセッションのすべての Basic 実行を停止します。
#
# Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

SUB Main()
    # 括弧内は空です。必要なデータを先に保存してください。制御スクリプト自身も止まります。
    # 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait
    # を挟んで添字を保持しないでください。

    UO.StopAllScripts()
END SUB
```

**パラメーターと実行の説明:**

- 括弧内は空です。必要なデータを先に保存してください。制御スクリプト自身も止まります。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

### キャラクター死亡時に停止する

```vb
# キャラクター死亡時に停止する
#
# 呼び出し元を含む、現在のセッションのすべての Basic 実行を停止します。
#
# Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

SUB Main()
    # Connected はワールドへの参加、Dead は死亡を確認します。両方を一回だけ確認する例です。
    # 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait
    # を挟んで添字を保持しないでください。

    If UO.Connected() Then
        If UO.Dead() Then
            UO.StopAllScripts()
        End If
    End If
END SUB
```

**パラメーターと実行の説明:**

- Connected はワールドへの参加、Dead は死亡を確認します。両方を一回だけ確認する例です。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

### 五秒後に全体を停止する

```vb
# 五秒後に全体を停止する
#
# 呼び出し元を含む、現在のセッションのすべての Basic 実行を停止します。
#
# Unit：戻り値はありません。TRUE/1 と比較しないでください。GetScriptState は別途読み取ります。0 は存在しない、1 は実行中、2 は一時停止です。

SUB Main()
    # 5000 は Wait のミリ秒であり、StopAllScripts の引数ではありません。制御スクリプトが停止されると遅れるため、独立したタイマーではありません。
    # 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait
    # を挟んで添字を保持しないでください。

    Dim delayMs = 5000
    UO.Wait(delayMs)
    UO.StopAllScripts()
END SUB
```

**パラメーターと実行の説明:**

- 5000 は Wait のミリ秒であり、StopAllScripts の引数ではありません。制御スクリプトが停止されると遅れるため、独立したタイマーではありません。
- 他の実行が終了すると添字が変わります。複数の API 呼び出しは一体の不可分な操作ではありません。例は選択中に一覧が変化しない前提です。操作直前に対象を探し直し、Wait を挟んで添字を保持しないでください。

---

[ru](API-UO-StopAllScripts) · [en](API-UO-StopAllScripts-en) · [uk](API-UO-StopAllScripts-uk) · [de](API-UO-StopAllScripts-de) · [fr](API-UO-StopAllScripts-fr) · [it](API-UO-StopAllScripts-it) · [es](API-UO-StopAllScripts-es) · [zh-tw](API-UO-StopAllScripts-zh-tw) · [ja](API-UO-StopAllScripts-ja) · [ko](API-UO-StopAllScripts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
