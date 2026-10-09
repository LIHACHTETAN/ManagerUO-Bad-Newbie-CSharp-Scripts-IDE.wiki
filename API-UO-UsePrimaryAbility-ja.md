# UO.UsePrimaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

武器の主な能力を召喚します。

## 正確な構文

```text
UO.UsePrimaryAbility() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- UsePrimaryAbility は、Invoke 経由で GameActions.UsePrimaryAbility(_world) を送信します。受け入れサインは返されません。アクティブ能力は別途チェックされます。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
- GameActions は選択ビット 0x80 を切り替えます。選択済みなら能力 ID 0 を送って解除し、それ以外なら両方の選択ビットを消して選んだ ID を送り、ローカルで選択します。繰り返し呼ぶと能力を無効にする場合があります。ローカル変更は命中やサーバー確認ではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

武器の主な能力を召喚します。

UsePrimaryAbility は、Invoke 経由で GameActions.UsePrimaryAbility(_world) を送信します。受け入れサインは返されません。アクティブ能力は別途チェックされます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. UsePrimaryAbility

UsePrimaryAbility は、Invoke 経由で GameActions.UsePrimaryAbility(_world) を送信します。受け入れサインは返されません。アクティブ能力は別途チェックされます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UsePrimaryAbility`.

#### 3. UsePrimaryAbility

GameActions は選択ビット 0x80 を切り替えます。選択済みなら能力 ID 0 を送って解除し、それ以外なら両方の選択ビットを消して選んだ ID を送り、ローカルで選択します。繰り返し呼ぶと能力を無効にする場合があります。ローカル変更は命中やサーバー確認ではありません。

GameActions は選択ビット 0x80 を切り替えます。選択済みなら能力 ID 0 を送って解除し、それ以外なら両方の選択ビットを消して選んだ ID を送り、ローカルで選択します。繰り返し呼ぶと能力を無効にする場合があります。ローカル変更は命中やサーバー確認ではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/GameActions.cs`; 機能 `UsePrimaryAbility`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 武器の主な能力を召喚します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 武器の主な能力を召喚します。

    # 武器の主な能力を召喚します。
    UO.UsePrimaryAbility()
End Sub
```

**パラメーターと実行の説明:**

- 武器の主な能力を召喚します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 武器の主な能力を召喚します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # UsePrimaryAbility は、Invoke 経由で GameActions.UsePrimaryAbility(_world) を送信します。リターナブル
    # 受け入れられる気配はない。アクティブ能力は別途チェックされます。

    # UsePrimaryAbility は、Invoke 経由で GameActions.UsePrimaryAbility(_world) を送信します。受け入れサインは返されません。アクティブ能力は別途チェックされます。
    UO.Print(UO.GetWeaponAbilities())
    UO.UsePrimaryAbility()
End Sub
```

**パラメーターと実行の説明:**

- UsePrimaryAbility は、Invoke 経由で GameActions.UsePrimaryAbility(_world) を送信します。受け入れサインは返されません。アクティブ能力は別途チェックされます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 武器の主な能力を召喚します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    UO.UsePrimaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-UsePrimaryAbility) · [en](API-UO-UsePrimaryAbility-en) · [uk](API-UO-UsePrimaryAbility-uk) · [de](API-UO-UsePrimaryAbility-de) · [fr](API-UO-UsePrimaryAbility-fr) · [it](API-UO-UsePrimaryAbility-it) · [es](API-UO-UsePrimaryAbility-es) · [zh-tw](API-UO-UsePrimaryAbility-zh-tw) · [ja](API-UO-UsePrimaryAbility-ja) · [ko](API-UO-UsePrimaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
