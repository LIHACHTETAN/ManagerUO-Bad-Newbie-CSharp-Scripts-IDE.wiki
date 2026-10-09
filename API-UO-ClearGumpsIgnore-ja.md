# UO.ClearGumpsIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

無視された gump ID および gump serial runtime の両方のセットをクリアします。

## 正確な構文

```text
UO.ClearGumpsIgnore() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- 窓を閉めません。クリア後​​、GetGumpInfo は、以前に無視された gump のスナップショットを再び返すことができます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

無視された gump ID および gump serial runtime の両方のセットをクリアします。 `IgnoredGumpIds`、`IgnoredGumpSerials`のステータスを読み出しまたは変更します。窓を閉めません。クリア後​​、GetGumpInfo は、以前に無視された gump のスナップショットを再び返すことができます。

```csharp
case "cleargumpsignore":
                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### クリア状態

```vb
# クリア状態
#
# 無視された gump ID および gump serial runtime の両方のセットをクリアします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 無視された gump ID および gump serial runtime の両方のセットをクリアします。

    # 無視された gump ID および gump serial runtime の両方のセットをクリアします。
    UO.ClearGumpsIgnore()
END SUB
```

**パラメーターと実行の説明:**

- 無視された gump ID および gump serial runtime の両方のセットをクリアします。

### セットアップ後クリア

```vb
# セットアップ後クリア
#
# 無視された gump ID および gump serial runtime の両方のセットをクリアします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 追加された無視ルールを削除します。

    # 追加された無視ルールを削除します。
    UO.AddGumpIgnoreByID(0x1234)
    UO.ClearGumpsIgnore()
END SUB
```

**パラメーターと実行の説明:**

- 追加された無視ルールを削除します。

### 再洗浄

```vb
# 再洗浄
#
# 無視された gump ID および gump serial runtime の両方のセットをクリアします。
#
# Unit - 戻り値はありません。

SUB Main()
    # 空のセットをクリアすることは許容され、新しい設定は作成されません。

    # 空のセットをクリアすることは許容され、新しい設定は作成されません。
    UO.ClearGumpsIgnore()
    UO.ClearGumpsIgnore()
END SUB
```

**パラメーターと実行の説明:**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

---

[ru](API-UO-ClearGumpsIgnore) · [en](API-UO-ClearGumpsIgnore-en) · [uk](API-UO-ClearGumpsIgnore-uk) · [de](API-UO-ClearGumpsIgnore-de) · [fr](API-UO-ClearGumpsIgnore-fr) · [it](API-UO-ClearGumpsIgnore-it) · [es](API-UO-ClearGumpsIgnore-es) · [zh-tw](API-UO-ClearGumpsIgnore-zh-tw) · [ja](API-UO-ClearGumpsIgnore-ja) · [ko](API-UO-ClearGumpsIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
