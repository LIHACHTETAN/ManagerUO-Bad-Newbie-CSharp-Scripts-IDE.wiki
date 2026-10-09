# UO.UseSecondaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

追加の武器能力を召喚します。

## 正確な構文

```text
UO.UseSecondaryAbility() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- UseSecondaryAbility は、Invoke 経由で GameActions.UseSecondaryAbility(_world) を送信します。受け入れサインは返されません。アクティブ能力は別途チェックされます。
- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
- GameActions は選択ビット 0x80 を切り替えます。選択済みなら能力 ID 0 を送って解除し、それ以外なら両方の選択ビットを消して選んだ ID を送り、ローカルで選択します。繰り返し呼ぶと能力を無効にする場合があります。ローカル変更は命中やサーバー確認ではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

追加の武器能力を召喚します。

UseSecondaryAbility は、Invoke 経由で GameActions.UseSecondaryAbility(_world) を送信します。受け入れサインは返されません。アクティブ能力は別途チェックされます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. UseSecondaryAbility

UseSecondaryAbility は、Invoke 経由で GameActions.UseSecondaryAbility(_world) を送信します。受け入れサインは返されません。アクティブ能力は別途チェックされます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UseSecondaryAbility`.

#### 3. UseSecondaryAbility

GameActions は選択ビット 0x80 を切り替えます。選択済みなら能力 ID 0 を送って解除し、それ以外なら両方の選択ビットを消して選んだ ID を送り、ローカルで選択します。繰り返し呼ぶと能力を無効にする場合があります。ローカル変更は命中やサーバー確認ではありません。

GameActions は選択ビット 0x80 を切り替えます。選択済みなら能力 ID 0 を送って解除し、それ以外なら両方の選択ビットを消して選んだ ID を送り、ローカルで選択します。繰り返し呼ぶと能力を無効にする場合があります。ローカル変更は命中やサーバー確認ではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/GameActions.cs`; 機能 `UseSecondaryAbility`.

例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 追加の武器能力を召喚します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 追加の武器能力を召喚します。

    # 追加の武器能力を召喚します。
    UO.UseSecondaryAbility()
End Sub
```

**パラメーターと実行の説明:**

- 追加の武器能力を召喚します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 追加の武器能力を召喚します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # UseSecondaryAbility は、Invoke 経由で GameActions.UseSecondaryAbility(_world) を送信します。
    # 受け入れサインは返されません。アクティブ能力は別途チェックされます。

    # UseSecondaryAbility は、Invoke 経由で GameActions.UseSecondaryAbility(_world) を送信します。受け入れサインは返されません。アクティブ能力は別途チェックされます。
    UO.Print(UO.GetWeaponAbilities())
    UO.UseSecondaryAbility()
End Sub
```

**パラメーターと実行の説明:**

- UseSecondaryAbility は、Invoke 経由で GameActions.UseSecondaryAbility(_world) を送信します。受け入れサインは返されません。アクティブ能力は別途チェックされます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 追加の武器能力を召喚します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止の終了はリクエストが完了したことを証明するものではありません
    # サーバー。

    # 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。
    UO.UseSecondaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**パラメーターと実行の説明:**

- 例では、WAIT はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

---

[ru](API-UO-UseSecondaryAbility) · [en](API-UO-UseSecondaryAbility-en) · [uk](API-UO-UseSecondaryAbility-uk) · [de](API-UO-UseSecondaryAbility-de) · [fr](API-UO-UseSecondaryAbility-fr) · [it](API-UO-UseSecondaryAbility-it) · [es](API-UO-UseSecondaryAbility-es) · [zh-tw](API-UO-UseSecondaryAbility-zh-tw) · [ja](API-UO-UseSecondaryAbility-ja) · [ko](API-UO-UseSecondaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
