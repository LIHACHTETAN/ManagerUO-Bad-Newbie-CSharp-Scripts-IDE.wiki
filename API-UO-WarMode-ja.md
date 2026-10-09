# UO.WarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターの戦闘モードを読み取るかクエリします。

## 正確な構文

```text
UO.WarMode() -> Integer
UO.WarMode(mode:Integer) -> Unit
```

## パラメーター

- `mode` — オプションの Integer: 0 は無効になり、ゼロ以外の値は有効になります。引数のない形式は読み取りのみを行います。

## 戻り値

引数なし Integer Boolean: 1 - 戦闘モードの現在の Player、0 - 平和モード / Player なし。 mode ～ Unit では、結果はありません。

## 動作

- WarMode() は Player.InWarMode をローカルで読み取ります。 WarMode(mode) は、選択したモードで GameActions.ToggleWarMode を呼び出します。 Player がない場合、リクエストは実行されません。
- 引数を含むフォームの結果を変数に代入しないでください。即時再読はオンラインでの確認ではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. WarMode

キャラクターの戦闘モードを読み取るかクエリします。

WarMode() は Player.InWarMode をローカルで読み取ります。 WarMode(mode) は、選択したモードで GameActions.ToggleWarMode を呼び出します。 Player がない場合、リクエストは実行されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WarMode`.

#### 2. WarMode

WarMode() は Player.InWarMode をローカルで読み取ります。 WarMode(mode) は、選択したモードで GameActions.ToggleWarMode を呼び出します。 Player がない場合、リクエストは実行されません。

引数なし Integer Boolean: 1 - 戦闘モードの現在の Player、0 - 平和モード / Player なし。 mode ～ Unit では、結果はありません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WarMode`.

引数を含むフォームの結果を変数に代入しないでください。即時再読はオンラインでの確認ではありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# キャラクターの戦闘モードを読み取るかクエリします。
#
# 引数なし Integer Boolean: 1 - 戦闘モードの現在の Player、0 - 平和モード/いいえ
# Player。 mode ～ Unit では、結果はありません。

Sub Main()
    # キャラクターの戦闘モードを読み取るかクエリします。

    # キャラクターの戦闘モードを読み取るかクエリします。
    Dim active = UO.WarMode()
    UO.Print(active)
End Sub
```

**パラメーターと実行の説明:**

- キャラクターの戦闘モードを読み取るかクエリします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# キャラクターの戦闘モードを読み取るかクエリします。
#
# 引数なし Integer Boolean: 1 - 戦闘モードの現在の Player、0 - 平和モード/いいえ
# Player。 mode ～ Unit では、結果はありません。

Sub Main()
    # WarMode() は Player.InWarMode をローカルで読み取ります。 WarMode(mode) は GameActions.ToggleWarMode を次のように呼び出します。
    # 選択されたモード。 Player がない場合、リクエストは実行されません。

    # WarMode() は Player.InWarMode をローカルで読み取ります。 WarMode(mode) は、選択したモードで GameActions.ToggleWarMode を呼び出します。 Player がない場合、リクエストは実行されません。
    UO.WarMode(1)
    UO.Wait(250)
    UO.Print(UO.WarMode())
End Sub
```

**パラメーターと実行の説明:**

- WarMode() は Player.InWarMode をローカルで読み取ります。 WarMode(mode) は、選択したモードで GameActions.ToggleWarMode を呼び出します。 Player がない場合、リクエストは実行されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# キャラクターの戦闘モードを読み取るかクエリします。
#
# 引数なし Integer Boolean: 1 - 戦闘モードの現在の Player、0 - 平和モード/いいえ
# Player。 mode ～ Unit では、結果はありません。

Sub Main()
    # 引数を含むフォームの結果を変数に代入しないでください。すぐに再読することはできません
    # ネットワークの確認です。

    # 引数を含むフォームの結果を変数に代入しないでください。即時再読はオンラインでの確認ではありません。
    Dim before = UO.WarMode()
    UO.WarMode(0)
    UO.Print(before)
End Sub
```

**パラメーターと実行の説明:**

- 引数を含むフォームの結果を変数に代入しないでください。即時再読はオンラインでの確認ではありません。

---

[ru](API-UO-WarMode) · [en](API-UO-WarMode-en) · [uk](API-UO-WarMode-uk) · [de](API-UO-WarMode-de) · [fr](API-UO-WarMode-fr) · [it](API-UO-WarMode-it) · [es](API-UO-WarMode-es) · [zh-tw](API-UO-WarMode-zh-tw) · [ja](API-UO-WarMode-ja) · [ko](API-UO-WarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
