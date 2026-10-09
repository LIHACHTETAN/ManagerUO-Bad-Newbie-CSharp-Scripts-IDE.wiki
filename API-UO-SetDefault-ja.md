# UO.SetDefault

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

名前付き alias serial を状態 runtime に保存します。

## 正確な構文

```text
UO.SetDefault(name:Any, object:Any) -> Unit
```

## パラメーター

- `name` — テキストとしての名前 alias は、大文字と小文字が区別され、Objects 辞書によって処理されます。
- `object` — Serial/Arg/GetObject 経由のエイリアス。名前、serial の順です。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は state.Objects.Set(Text(0),Arg(1)) を呼び出します。インタラクティブな選択肢はありません。 serial の存在は確認されていません。
- これはオブジェクト名を記録するものであり、プロファイルをリセットしたり、defaults のすべての設定を変更したりするものではありません。後続の呼び出しでは、alias が再び有効になります。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

名前付き alias serial を状態 runtime に保存します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

これはオブジェクト名を記録するものであり、プロファイルをリセットしたり、defaults のすべての設定を変更したりするものではありません。後続の呼び出しでは、alias が再び有効になります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 名前付き alias serial を状態 runtime に保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 名前付き alias serial を状態 runtime に保存します。

    # 名前付き alias serial を状態 runtime に保存します。
    UO.SetDefault("manualObject", UO.Self())
End Sub
```

**パラメーターと実行の説明:**

- 名前付き alias serial を状態 runtime に保存します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 名前付き alias serial を状態 runtime に保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は state.Objects.Set(Text(0),Arg(1)) を呼び出します。インタラクティブな選択
    # いいえ。 serial の存在はチェックされません。

    # ExecuteLegacyManualAlias は state.Objects.Set(Text(0),Arg(1)) を呼び出します。インタラクティブな選択肢はありません。 serial の存在は確認されていません。
    UO.SetDefault("manualBag", UO.Backpack())
    UO.Print(UO.GetSerial("manualBag"))
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は state.Objects.Set(Text(0),Arg(1)) を呼び出します。インタラクティブな選択肢はありません。 serial の存在は確認されていません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 名前付き alias serial を状態 runtime に保存します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # これはオブジェクト名を記録するものであり、プロファイルをリセットしたり、defaults のすべての設定を変更したりするものではありません。いつ
    # 後続の alias への呼び出しが再び有効になります。

    # これはオブジェクト名を記録するものであり、プロファイルをリセットしたり、defaults のすべての設定を変更したりするものではありません。後続の呼び出しでは、alias が再び有効になります。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.SetDefault("manualTarget", id)
        UO.Print(UO.GetName("manualTarget"))
    End If
End Sub
```

**パラメーターと実行の説明:**

- これはオブジェクト名を記録するものであり、プロファイルをリセットしたり、defaults のすべての設定を変更したりするものではありません。後続の呼び出しでは、alias が再び有効になります。

---

[ru](API-UO-SetDefault) · [en](API-UO-SetDefault-en) · [uk](API-UO-SetDefault-uk) · [de](API-UO-SetDefault-de) · [fr](API-UO-SetDefault-fr) · [it](API-UO-SetDefault-it) · [es](API-UO-SetDefault-es) · [zh-tw](API-UO-SetDefault-zh-tw) · [ja](API-UO-SetDefault-ja) · [ko](API-UO-SetDefault-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
