# UO.ClearUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

すべてのユーザー static runtime エントリとローカル静的マネージャー オブジェクトを削除します。

## 正確な構文

```text
UO.ClearUserStatics() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- State.UserStatics およびマネージャー オブジェクトはクリアされます。アップロードされたマップ ファイルと実サーバーのアイテムは削除されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

すべてのユーザー static runtime エントリとローカル静的マネージャー オブジェクトを削除します。この段階で、`ClearUserStatics` が呼び出されます。 `UserStatics` のステータスが読み取られるか変更されます。 State.UserStatics およびマネージャー オブジェクトはクリアされます。アップロードされたマップ ファイルと実サーバーのアイテムは削除されません。

```csharp
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ClearUserStatics

`ClearUserStatics` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ClearUserStatics`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### クリア状態

```vb
# クリア状態
#
# すべてのユーザー static runtime エントリとローカル静的マネージャー オブジェクトを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # すべてのユーザー static runtime エントリとローカル静的マネージャー オブジェクトを削除します。

    # すべてのユーザー static runtime エントリとローカル静的マネージャー オブジェクトを削除します。
    UO.ClearUserStatics()
END SUB
```

**パラメーターと実行の説明:**

- すべてのユーザー static runtime エントリとローカル静的マネージャー オブジェクトを削除します。

### セットアップ後クリア

```vb
# セットアップ後クリア
#
# すべてのユーザー static runtime エントリとローカル静的マネージャー オブジェクトを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 現在のセルにローカル静的静的を追加し、すべてのカスタム静的静的を削除します。

    # 現在のセルにローカル静的静的を追加し、すべてのカスタム静的静的を削除します。
    VAR localStatic = UO.AddUserStatic(0x0CCA,UO.GetX(),UO.GetY(),UO.GetZ(),0,UO.WorldNum())
    UO.ClearUserStatics()
END SUB
```

**パラメーターと実行の説明:**

- 現在のセルにローカル静的静的を追加し、すべてのカスタム静的静的を削除します。

### 再洗浄

```vb
# 再洗浄
#
# すべてのユーザー static runtime エントリとローカル静的マネージャー オブジェクトを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 空のセットをクリアすることは許容され、新しい設定は作成されません。

    # 空のセットをクリアすることは許容され、新しい設定は作成されません。
    UO.ClearUserStatics()
    UO.ClearUserStatics()
END SUB
```

**パラメーターと実行の説明:**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

---

[ru](API-UO-ClearUserStatics) · [en](API-UO-ClearUserStatics-en) · [uk](API-UO-ClearUserStatics-uk) · [de](API-UO-ClearUserStatics-de) · [fr](API-UO-ClearUserStatics-fr) · [it](API-UO-ClearUserStatics-it) · [es](API-UO-ClearUserStatics-es) · [zh-tw](API-UO-ClearUserStatics-zh-tw) · [ja](API-UO-ClearUserStatics-ja) · [ko](API-UO-ClearUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
