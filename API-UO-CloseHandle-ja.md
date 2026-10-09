# UO.CloseHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のクライアント アプリケーションに Client.Game.Exit 経由で終了するよう要求します。

## 正確な構文

```text
UO.CloseHandle() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- CloseUO は同じ bridge.CloseHandle に送信されます。 Exit はゲーム スレッドで実行されます。 Client.Game が欠落している場合、アクションはありません。このコマンドは別の gump を閉じていません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. CloseHandle

現在のクライアント アプリケーションに Client.Game.Exit 経由で終了するよう要求します。この段階で、`CloseHandle` が呼び出されます。 CloseUO は同じ bridge.CloseHandle に送信されます。 Exit はゲーム スレッドで実行されます。 Client.Game が欠落している場合、アクションはありません。このコマンドは別の gump を閉じていません。

```csharp
public void CloseHandle() => bridge.CloseHandle();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CloseHandle`.

#### 2. CloseHandle

`CloseHandle` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CloseHandle`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### クライアントを終了する

```vb
# クライアントを終了する
#
# 現在のクライアント アプリケーションに Client.Game.Exit 経由で終了するよう要求します。
#
# Unit - 戻り値はありません。

SUB Main()
    # この呼び出しは、クライアント アプリケーションの終了を要求します。

    # この呼び出しは、クライアント アプリケーションの終了を要求します。
    UO.CloseHandle()
END SUB
```

**パラメーターと実行の説明:**

- この呼び出しは、クライアント アプリケーションの終了を要求します。

### 明示的な終了条件

```vb
# 明示的な終了条件
#
# 現在のクライアント アプリケーションに Client.Game.Exit 経由で終了するよう要求します。
#
# Unit - 戻り値はありません。

SUB Main()
    # この例は制御された状態を示しています。値 0 はクライアントを開いたままにします。

    # この例は制御された状態を示しています。値 0 はクライアントを開いたままにします。
    VAR finishClient = 0
    IF finishClient THEN
        UO.CloseHandle()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- この例は制御された状態を示しています。値 0 はクライアントを開いたままにします。

### 完了手順

```vb
# 完了手順
#
# 現在のクライアント アプリケーションに Client.Game.Exit 経由で終了するよう要求します。
#
# Unit - 戻り値はありません。

SUB FinishClient(enabled)
    # 出力は、enabled がゼロ以外の場合にのみ送信されます。
    IF enabled THEN
        UO.CloseHandle()
    END IF
END SUB

SUB Main()
    # 完全に宣言された helper により、出力を明示的に有効にすることができます。

    FinishClient(0)
END SUB
```

**パラメーターと実行の説明:**

- 完全に宣言された helper により、出力を明示的に有効にすることができます。

---

[ru](API-UO-CloseHandle) · [en](API-UO-CloseHandle-en) · [uk](API-UO-CloseHandle-uk) · [de](API-UO-CloseHandle-de) · [fr](API-UO-CloseHandle-fr) · [it](API-UO-CloseHandle-it) · [es](API-UO-CloseHandle-es) · [zh-tw](API-UO-CloseHandle-zh-tw) · [ja](API-UO-CloseHandle-ja) · [ko](API-UO-CloseHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
