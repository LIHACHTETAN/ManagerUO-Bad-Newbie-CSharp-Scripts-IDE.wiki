# UO.MakeFakeItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカル クライアント アイテムのみを作成または変更します。

## 正確な構文

```text
UO.MakeFakeItem(type:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any, y:Any) -> Unit
```

## パラメーター

- `type` — 必須 graphic 1..65535; ResolveType 経由の名前のない type: この legacy ブランチは Arg/Integer を使用します。
- `serial` — オプション品serial。 0 (デフォルト) は、0x7FFEFFFF の周りのローカル範囲から空き ID を割り当てます。明示的な item serial は、すでにロードされている項目と一致し、そのローカル モデルを変更できます。
- `count` — オプションの数量、デフォルトは 1。非正は 1 になります。最大65535。
- `color` — オプションの hue、デフォルトは 0。 0..65535に限定されます。
- `x` — オプションの世界座標、デフォルトは self。負の値は self を使用し、その後 0..65535 に制限します。 Z は常に現在の Player.Z です。
- `y` — オプションの世界座標、デフォルトは self。負の値は self を使用し、その後 0..65535 に制限します。 Z は常に現在の Player.Z です。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- CreateFakeItem には、Player および有効な graphic/item serial が必要です。 GetOrCreateItem はローカル モデルを返します。コンテナ内にある場合は、接続を削除します。 ground container 0xFFFFFFFF、graphic/amount/hue/X/Y/Z、Layer.Invalid、AllowedToDraw=true、IsDamageable=falseを割り当て、 IsMulti=false。
- Legacy コマンドは、返された serial を破棄します。 0 でエラー メッセージが表示される場合。サーバーはアイテムを作成しません。アクションは実際のアイテム、戦利品、譲渡の権利を提供しません。たとえば、serial=0 のままにします。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

ローカル クライアント アイテムのみを作成または変更します。

CreateFakeItem には、Player および有効な graphic/item serial が必要です。 GetOrCreateItem はローカル モデルを返します。コンテナ内にある場合は、接続を削除します。 ground container 0xFFFFFFFF、graphic/amount/hue/X/Y/Z、Layer.Invalid、AllowedToDraw=true、IsDamageable=falseを割り当て、 IsMulti=false。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. CreateFakeItem

CreateFakeItem には、Player および有効な graphic/item serial が必要です。 GetOrCreateItem はローカル モデルを返します。コンテナ内にある場合は、接続を削除します。 ground container 0xFFFFFFFF、graphic/amount/hue/X/Y/Z、Layer.Invalid、AllowedToDraw=true、IsDamageable=falseを割り当て、 IsMulti=false。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CreateFakeItem`.

Legacy コマンドは、返された serial を破棄します。 0 でエラー メッセージが表示される場合。サーバーはアイテムを作成しません。アクションは実際のアイテム、戦利品、譲渡の権利を提供しません。たとえば、serial=0 のままにします。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ローカル クライアント アイテムのみを作成または変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ローカル クライアント アイテムのみを作成または変更します。

    # ローカル クライアント アイテムのみを作成または変更します。
    UO.MakeFakeItem(0x0E21)
End Sub
```

**パラメーターと実行の説明:**

- ローカル クライアント アイテムのみを作成または変更します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ローカル クライアント アイテムのみを作成または変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # CreateFakeItem には、Player および有効な graphic/item serial が必要です。 GetOrCreateItem が戻ります
    # ローカルモデル。コンテナ内にある場合は、接続を削除します。 ground container 0xFFFFFFFFを割り当て、
    # graphic/amount/hue/X/Y/Z、Layer.Invalid、AllowedToDraw=true、IsDamageable=false、および
    # IsMulti=false.

    # CreateFakeItem には、Player および有効な graphic/item serial が必要です。 GetOrCreateItem はローカル モデルを返します。コンテナ内にある場合は、接続を削除します。 ground container 0xFFFFFFFF、graphic/amount/hue/X/Y/Z、Layer.Invalid、AllowedToDraw=true、IsDamageable=falseを割り当て、 IsMulti=false。
    UO.MakeFakeItem(0x0E21, 0, 5, 0)
End Sub
```

**パラメーターと実行の説明:**

- CreateFakeItem には、Player および有効な graphic/item serial が必要です。 GetOrCreateItem はローカル モデルを返します。コンテナ内にある場合は、接続を削除します。 ground container 0xFFFFFFFF、graphic/amount/hue/X/Y/Z、Layer.Invalid、AllowedToDraw=true、IsDamageable=falseを割り当て、 IsMulti=false。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ローカル クライアント アイテムのみを作成または変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Legacy コマンドは、返された serial を破棄します。 0 でエラー メッセージが表示される場合。サーバー
    # アイテムは作成されません: このアクションは実際のアイテム、戦利品、権利を保持するものではありません。のために
    # たとえば、serial=0 のままにします。

    # Legacy コマンドは、返された serial を破棄します。 0 でエラー メッセージが表示される場合。サーバーはアイテムを作成しません。アクションは実際のアイテム、戦利品、譲渡の権利を提供しません。たとえば、serial=0 のままにします。
    UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY())
End Sub
```

**パラメーターと実行の説明:**

- Legacy コマンドは、返された serial を破棄します。 0 でエラー メッセージが表示される場合。サーバーはアイテムを作成しません。アクションは実際のアイテム、戦利品、譲渡の権利を提供しません。たとえば、serial=0 のままにします。

---

[ru](API-UO-MakeFakeItem) · [en](API-UO-MakeFakeItem-en) · [uk](API-UO-MakeFakeItem-uk) · [de](API-UO-MakeFakeItem-de) · [fr](API-UO-MakeFakeItem-fr) · [it](API-UO-MakeFakeItem-it) · [es](API-UO-MakeFakeItem-es) · [zh-tw](API-UO-MakeFakeItem-zh-tw) · [ja](API-UO-MakeFakeItem-ja) · [ko](API-UO-MakeFakeItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
