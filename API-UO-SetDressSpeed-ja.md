# UO.SetDressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

着替えのリクエストの間に一時停止を設定します。

## 正確な構文

```text
UO.SetDressSpeed(delayms:Integer) -> Unit
```

## パラメーター

- `delayms` — Integer、ミリ秒。値は 10 ～ 10000 に制限されます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- SetDressSpeed は、state.DressSpeed = max(10, min(10000, delayms)) を保存します。保存セットの操作はこれを利用します。サーバーによって許可されるアクションの速度は変わりません。
- 10 より小さい値は 10 になり、10000 より大きい値は 10000 になります。チームはアイテムの着脱を行いません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. SetDressSpeed

着替えのリクエストの間に一時停止を設定します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SetDressSpeed`.

10 より小さい値は 10 になり、10000 より大きい値は 10000 になります。チームはアイテムの着脱を行いません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 着替えのリクエストの間に一時停止を設定します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 着替えのリクエストの間に一時停止を設定します。

    # 着替えのリクエストの間に一時停止を設定します。
    UO.SetDressSpeed(250)
End Sub
```

**パラメーターと実行の説明:**

- 着替えのリクエストの間に一時停止を設定します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 着替えのリクエストの間に一時停止を設定します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # SetDressSpeed は、state.DressSpeed = max(10, min(10000, delayms)) を保存します。彼らはこれを利用します
    # 保存されたセットの操作。サーバーによって許可されるアクションの速度は変わりません。

    # SetDressSpeed は、state.DressSpeed = max(10, min(10000, delayms)) を保存します。保存セットの操作はこれを利用します。サーバーによって許可されるアクションの速度は変わりません。
    UO.SetDressSpeed(0)
    UO.Print(UO.DressSpeed())
End Sub
```

**パラメーターと実行の説明:**

- SetDressSpeed は、state.DressSpeed = max(10, min(10000, delayms)) を保存します。保存セットの操作はこれを利用します。サーバーによって許可されるアクションの速度は変わりません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 着替えのリクエストの間に一時停止を設定します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 10 より小さい値は 10 になり、10000 より大きい値は 10000 になります。チームは着たり脱いだりしない
    # アイテム。

    # 10 より小さい値は 10 になり、10000 より大きい値は 10000 になります。チームはアイテムの着脱を行いません。
    UO.SetDressSpeed(20000)
    UO.Print(UO.DressSpeed())
End Sub
```

**パラメーターと実行の説明:**

- 10 より小さい値は 10 になり、10000 より大きい値は 10000 になります。チームはアイテムの着脱を行いません。

---

[ru](API-UO-SetDressSpeed) · [en](API-UO-SetDressSpeed-en) · [uk](API-UO-SetDressSpeed-uk) · [de](API-UO-SetDressSpeed-de) · [fr](API-UO-SetDressSpeed-fr) · [it](API-UO-SetDressSpeed-it) · [es](API-UO-SetDressSpeed-es) · [zh-tw](API-UO-SetDressSpeed-zh-tw) · [ja](API-UO-SetDressSpeed-ja) · [ko](API-UO-SetDressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
