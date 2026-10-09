# UO.ClearShopList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

アクティブなプロファイルの自動売買のルールを削除します。

## 正確な構文

```text
UO.ClearShopList() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- BackNewbieAutoBuyRules と BackNewbieAutoSellRules をクリアし、一般的な AutoBuy/AutoSell を無効にし、OptionsGump を更新してプロファイルを保存します。戦利品のリストは変わりません。プロファイルが存在しない場合、空のアクションが与えられます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

アクティブなプロファイルの自動売買のルールを削除します。この段階で、`ClearAutoShopRules` が呼び出されます。 BackNewbieAutoBuyRules と BackNewbieAutoSellRules をクリアし、一般的な AutoBuy/AutoSell を無効にし、OptionsGump を更新してプロファイルを保存します。戦利品のリストは変わりません。プロファイルが存在しない場合、空のアクションが与えられます。

```csharp
case "clearshoplist":
                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ClearAutoShopRules

`ClearAutoShopRules` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void ClearAutoShopRules() => Invoke(() =>
        {
            Profile profile = ProfileManager.CurrentProfile;
            if (profile == null) return;
            profile.BackNewbieAutoBuyRules.Clear();
            profile.BackNewbieAutoSellRules.Clear();
            profile.BackNewbieAutoBuyEnabled = false;
            profile.BackNewbieAutoSellEnabled = false;
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoBuy, false);
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoSell, false);
            ProfileManager.SaveCurrentProfile();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ClearAutoShopRules`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### クリア状態

```vb
# クリア状態
#
# アクティブなプロファイルの自動売買のルールを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # アクティブなプロファイルの自動売買のルールを削除します。

    # アクティブなプロファイルの自動売買のルールを削除します。
    UO.ClearShopList()
END SUB
```

**パラメーターと実行の説明:**

- アクティブなプロファイルの自動売買のルールを削除します。

### セットアップ後クリア

```vb
# セットアップ後クリア
#
# アクティブなプロファイルの自動売買のルールを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 残りの取引ルールとともに包帯購入のルールも削除します。

    # 残りの取引ルールとともに包帯購入のルールも削除します。
    UO.AutoBuy(0x0E21,-1,10)
    UO.ClearShopList()
END SUB
```

**パラメーターと実行の説明:**

- 残りの取引ルールとともに包帯購入のルールも削除します。

### 再洗浄

```vb
# 再洗浄
#
# アクティブなプロファイルの自動売買のルールを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 空のセットをクリアすることは許容され、新しい設定は作成されません。

    # 空のセットをクリアすることは許容され、新しい設定は作成されません。
    UO.ClearShopList()
    UO.ClearShopList()
END SUB
```

**パラメーターと実行の説明:**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-ClearShopList) · [en](API-UO-ClearShopList-en) · [uk](API-UO-ClearShopList-uk) · [de](API-UO-ClearShopList-de) · [fr](API-UO-ClearShopList-fr) · [it](API-UO-ClearShopList-it) · [es](API-UO-ClearShopList-es) · [zh-tw](API-UO-ClearShopList-zh-tw) · [ja](API-UO-ClearShopList-ja) · [ko](API-UO-ClearShopList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
