# UO.SetWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターの戦闘モードまたは平和モードを要求します。

## 正確な構文

```text
UO.SetWarMode(Value:Any) -> Unit
```

## パラメーター

- `Value` — 0 - 平和モード。ゼロ以外の整数は戦闘モードです。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- WarMode はモードを GameActions.ToggleWarMode に渡します。0 は無効になり、ゼロ以外の値は有効になります。 Player がなければアクションはありません。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

キャラクターの戦闘モードまたは平和モードを要求します。

WarMode はモードを GameActions.ToggleWarMode に渡します。0 は無効になり、ゼロ以外の値は有効になります。 Player がなければアクションはありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. WarMode

WarMode はモードを GameActions.ToggleWarMode に渡します。0 は無効になり、ゼロ以外の値は有効になります。 Player がなければアクションはありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WarMode`.

Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# キャラクターの戦闘モードまたは平和モードを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # キャラクターの戦闘モードまたは平和モードを要求します。

    # キャラクターの戦闘モードまたは平和モードを要求します。
    UO.SetWarMode(1)
End Sub
```

**パラメーターと実行の説明:**

- キャラクターの戦闘モードまたは平和モードを要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# キャラクターの戦闘モードまたは平和モードを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # WarMode はモードを GameActions.ToggleWarMode に転送します: 0 は無効になり、ゼロ以外の値はすべて無効になります
    # が含まれます。 Player がなければアクションはありません。

    # WarMode はモードを GameActions.ToggleWarMode に渡します。0 は無効になり、ゼロ以外の値は有効になります。 Player がなければアクションはありません。
    UO.SetWarMode(0)
End Sub
```

**パラメーターと実行の説明:**

- WarMode はモードを GameActions.ToggleWarMode に渡します。0 は無効になり、ゼロ以外の値は有効になります。 Player がなければアクションはありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# キャラクターの戦闘モードまたは平和モードを要求します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。組み込みの待機
    # 確認はありません。

    # Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode は別の引数として渡されます
    UO.SetWarMode(mode)
End Sub
```

**パラメーターと実行の説明:**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

---

[ru](API-UO-SetWarMode) · [en](API-UO-SetWarMode-en) · [uk](API-UO-SetWarMode-uk) · [de](API-UO-SetWarMode-de) · [fr](API-UO-SetWarMode-fr) · [it](API-UO-SetWarMode-it) · [es](API-UO-SetWarMode-es) · [zh-tw](API-UO-SetWarMode-zh-tw) · [ja](API-UO-SetWarMode-ja) · [ko](API-UO-SetWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
