# UO.Bow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクター bow のアクションを GameActions.EmoteAction に送信します。

## 正確な構文

```text
UO.Bow() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- これはキャラクターのアニメーション/アクションです。このコマンドはサーバー確認を返さず、アニメーションの終了を待ちません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

キャラクター bow のアクションを GameActions.EmoteAction に送信します。この段階で、`Bow` が呼び出されます。これはキャラクターのアニメーション/アクションです。このコマンドはサーバー確認を返さず、アニメーションの終了を待ちません。

```csharp
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. Bow

`Bow` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Bow`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 弓

```vb
# 弓
#
# キャラクター bow のアクションを GameActions.EmoteAction に送信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 弓を1つ送ります。

    # 弓を1つ送ります。
    UO.Bow()
END SUB
```

**パラメーターと実行の説明:**

- 弓を1つ送ります。

### 接続時の弓

```vb
# 接続時の弓
#
# キャラクター bow のアクションを GameActions.EmoteAction に送信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # アクションを送信する前に、接続を確認します。

    # アクションを送信する前に、接続を確認します。
    IF UO.Connected THEN
        UO.Bow()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- アクションを送信する前に、接続を確認します。

### ウェルカム手順

```vb
# ウェルカム手順
#
# キャラクター bow のアクションを GameActions.EmoteAction に送信します。
#
# Unit - 戻り値はありません。

SUB Greet()
    # アニメーションを待たずに弓を 1 つ送ります。
    UO.Bow()
END SUB

SUB Main()
    # 完全に宣言されたプロシージャは同じアクションをディスパッチします。

    Greet()
END SUB
```

**パラメーターと実行の説明:**

- 完全に宣言されたプロシージャは同じアクションをディスパッチします。

---

[ru](API-UO-Bow) · [en](API-UO-Bow-en) · [uk](API-UO-Bow-uk) · [de](API-UO-Bow-de) · [fr](API-UO-Bow-fr) · [it](API-UO-Bow-it) · [es](API-UO-Bow-es) · [zh-tw](API-UO-Bow-zh-tw) · [ja](API-UO-Bow-ja) · [ko](API-UO-Bow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
