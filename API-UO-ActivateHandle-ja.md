# UO.ActivateHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のクライアントのウィンドウを最前面に移動するリクエストを Windows/SDL に送信します。引数や結果はありません。これはウィンドウ コマンドであり、アイテム、スキル、ターゲット アプリケーションではありません。実際のフォーカスはウィンドウ システムによって異なります。

## 正確な構文

```text
UO.ActivateHandle() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

`Unit`。この呼び出しはウィンドウのアクティブ化のみを要求します。ウィンドウ システムがそれをフォアグラウンドに持ってきたことを認識していません。

## 動作

- クライアントは、SDL を介してゲーム ビュー ウィンドウを表示します。このコマンドは、ゲーム パケットを送信したり、ワールド内でアクションを実行したりしません。最小化されたウィンドウやウィンドウ システムの制限により、実際のフォーカスが妨げられる場合があります。
- RequireGameView には Client.Game が必要です。 ClassicUO グラフィックス ウィンドウが開いていない場合、bridge は InvalidOperationException をスローします。 SDL_RaiseWindow は、既存のウィンドウの引き上げを要求します。フォーカスに関する決定はウィンドウ システムに委ねられます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ActivateHandle

現在のクライアントのウィンドウを最前面に移動するリクエストを Windows/SDL に送信します。引数や結果はありません。これはウィンドウ コマンドであり、アイテム、スキル、ターゲット アプリケーションではありません。実際のフォーカスはウィンドウ システムによって異なります。この段階で、`ActivateHandle` が呼び出されます。クライアントは、SDL を介してゲーム ビュー ウィンドウを表示します。このコマンドは、ゲーム パケットを送信したり、ワールド内でアクションを実行したりしません。最小化されたウィンドウやウィンドウ システムの制限により、実際のフォーカスが妨げられる場合があります。

```csharp
public void ActivateHandle() => bridge.ActivateHandle();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ActivateHandle`.

#### 2. ActivateHandle

`ActivateHandle` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void ActivateHandle() => Invoke(() => SDL3.SDL.SDL_RaiseWindow(RequireGameView("ActivateHandle").Window.Handle));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ActivateHandle`.

#### 3. RequireGameView

RequireGameView には Client.Game が必要です。 ClassicUO グラフィックス ウィンドウが開いていない場合、bridge は InvalidOperationException をスローします。 SDL_RaiseWindow は、既存のウィンドウの引き上げを要求します。フォーカスに関する決定はウィンドウ システムに委ねられます。

```csharp
private static GameController RequireGameView(string command) => Client.Game
            ?? throw new InvalidOperationException(command + " requires an open graphical ClassicUO window. Open it in Manager.");
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RequireGameView`.

外部コマンド結果: `Unit`。この呼び出しはウィンドウのアクティブ化のみを要求します。ウィンドウ システムがそれをフォアグラウンドに持ってきたことを認識していません。


## 使用例

### クライアント ウィンドウを最前面に表示するように要求します。

```vb
# クライアント ウィンドウを最前面に表示するように要求します。
#
# 現在のクライアントのウィンドウを最前面に移動するリクエストを Windows/SDL に送信します。引数や結果はありません。これはウィンドウ コマンドであり、アイテム、スキル、ターゲット
# アプリケーションではありません。実際のフォーカスはウィンドウ システムによって異なります。
#
# `Unit`。この呼び出しはウィンドウのアクティブ化のみを要求します。ウィンドウ システムがそれをフォアグラウンドに持ってきたことを認識していません。

SUB Main()
    # クライアント ウィンドウを最前面に表示するように要求します。

    # クライアント ウィンドウを最前面に表示するように要求します。
    UO.ActivateHandle()
END SUB
```

**パラメーターと実行の説明:**

- クライアント ウィンドウを最前面に表示するように要求します。

### ゲームに接続する前にウィンドウのフォーカスを要求しないでください。

```vb
# ゲームに接続する前にウィンドウのフォーカスを要求しないでください。
#
# 現在のクライアントのウィンドウを最前面に移動するリクエストを Windows/SDL に送信します。引数や結果はありません。これはウィンドウ コマンドであり、アイテム、スキル、ターゲット
# アプリケーションではありません。実際のフォーカスはウィンドウ システムによって異なります。
#
# `Unit`。この呼び出しはウィンドウのアクティブ化のみを要求します。ウィンドウ システムがそれをフォアグラウンドに持ってきたことを認識していません。

SUB Main()
    # ゲームに接続する前にウィンドウのフォーカスを要求しないでください。

    # ゲームに接続する前にウィンドウのフォーカスを要求しないでください。
    IF UO.Connected THEN
        UO.ActivateHandle()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ゲームに接続する前にウィンドウのフォーカスを要求しないでください。

### ウィンドウ アクションを再利用可能なプロシージャにラップします。

```vb
# ウィンドウ アクションを再利用可能なプロシージャにラップします。
#
# 現在のクライアントのウィンドウを最前面に移動するリクエストを Windows/SDL に送信します。引数や結果はありません。これはウィンドウ コマンドであり、アイテム、スキル、ターゲット
# アプリケーションではありません。実際のフォーカスはウィンドウ システムによって異なります。
#
# `Unit`。この呼び出しはウィンドウのアクティブ化のみを要求します。ウィンドウ システムがそれをフォアグラウンドに持ってきたことを認識していません。

SUB RunAction()
    # ウィンドウ アクションを再利用可能なプロシージャにラップします。
    UO.ActivateHandle()
END SUB

SUB Main()
    # ウィンドウ アクションを再利用可能なプロシージャにラップします。
    # 補助プロシージャを通じてリクエストを実行します。

    # 補助プロシージャを通じてリクエストを実行します。
    RunAction()
END SUB
```

**パラメーターと実行の説明:**

- ウィンドウ アクションを再利用可能なプロシージャにラップします。
- 補助プロシージャを通じてリクエストを実行します。

---

[ru](API-UO-ActivateHandle) · [en](API-UO-ActivateHandle-en) · [uk](API-UO-ActivateHandle-uk) · [de](API-UO-ActivateHandle-de) · [fr](API-UO-ActivateHandle-fr) · [it](API-UO-ActivateHandle-it) · [es](API-UO-ActivateHandle-es) · [zh-tw](API-UO-ActivateHandle-zh-tw) · [ja](API-UO-ActivateHandle-ja) · [ko](API-UO-ActivateHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
