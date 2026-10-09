# UO.WaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

serial を次の target リクエストのキューに入れるか、フィルターを使用してターゲットを選択します。

## 正確な構文

```text
UO.WaitTarget(target:Any) -> Unit
UO.WaitTarget(target:Any, type:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Unit
```

## パラメーター

- `target` — 正の解決済み serial/エイリアスが直接設定され、他のパラメータは無視されます。 0 または -1 は検索を有効にします。別の数値 sentinel は次のターゲットをキャンセルします。
- `type` — オプションの graphic/type またはタイプマスク。制限なしの-1。名前付きタイプは、ResolveType/ParseTypeMask で許可されます。
- `color` — オプションの hue: -1 または 0xFFFF (制限なし)。
- `distance` — セル内のオプションの最大距離。デフォルトはGetFindDistance。 ResolveCompactDistance を解析すると、検索設定に従って特別な値が許可されます。
- `notoriety` — オプションの番号/マスク notoriety。空でないマスクは候補を Mobile に制限します。それがなければ、mobiles および world items が考慮されます。
- `nearest` — オプションの Boolean、デフォルトの TRUE: 距離、次に serial で並べ替えます。
- `maxZ` — オプションの最大値 abs(Z-selfZ)、デフォルトは GetFindVertical。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 検索時に除外する self, serial=0、 普通 ignore list そして名前を選択しました type-フィルター;重複は削除されます。ダイレクトポジティブ serial これらのフィルターは通過しません。
- 検索では、ロードされたオブジェクトのみが読み取られます。一致しない/無効な sentinel - メッセージと CancelNextTarget。選択が成功すると、WaitTargetObject が呼び出され、TicksTarget が更新されます。 WaitTarget 自体はアイテムを使用せず、target を開いたり、サーバーがアイテムを処理するのを待ちません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. CompactWaitTarget

serial を次の target リクエストのキューに入れるか、フィルターを使用してターゲットを選択します。

検索時に除外する self, serial=0、 普通 ignore list そして名前を選択しました type-フィルター;重複は削除されます。ダイレクトポジティブ serial これらのフィルターは通過しません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CompactWaitTarget`.

#### 2. FindFilteredTargetSerial

検索時に除外する self, serial=0、 普通 ignore list そして名前を選択しました type-フィルター;重複は削除されます。ダイレクトポジティブ serial これらのフィルターは通過しません。

検索では、ロードされたオブジェクトのみが読み取られます。一致しない/無効な sentinel - メッセージと CancelNextTarget。選択が成功すると、WaitTargetObject が呼び出され、TicksTarget が更新されます。 WaitTarget 自体はアイテムを使用せず、target を開いたり、サーバーがアイテムを処理するのを待ちません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `FindFilteredTargetSerial`.

#### 3. WaitTargetObject

検索では、ロードされたオブジェクトのみが読み取られます。一致しない/無効な sentinel - メッセージと CancelNextTarget。選択が成功すると、WaitTargetObject が呼び出され、TicksTarget が更新されます。 WaitTarget 自体はアイテムを使用せず、target を開いたり、サーバーがアイテムを処理するのを待ちません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetObject`.

検索では、ロードされたオブジェクトのみが読み取られます。一致しない/無効な sentinel - メッセージと CancelNextTarget。選択が成功すると、WaitTargetObject が呼び出され、TicksTarget が更新されます。 WaitTarget 自体はアイテムを使用せず、target を開いたり、サーバーがアイテムを処理するのを待ちません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# serial を次の target リクエストのキューに入れるか、フィルターを使用してターゲットを選択します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # serial を次の target リクエストのキューに入れるか、フィルターを使用してターゲットを選択します。

    # serial を次の target リクエストのキューに入れるか、フィルターを使用してターゲットを選択します。
    UO.WaitTarget("self")
End Sub
```

**パラメーターと実行の説明:**

- serial を次の target リクエストのキューに入れるか、フィルターを使用してターゲットを選択します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# serial を次の target リクエストのキューに入れるか、フィルターを使用してターゲットを選択します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 検索時に除外する self, serial=0、 普通 ignore list そして名前を選択しました type-フィルター;
    # 重複は削除されます。直接正の serial はこれらのフィルターを通過しません。

    # 検索時に除外する self, serial=0、 普通 ignore list そして名前を選択しました type-フィルター;重複は削除されます。ダイレクトポジティブ serial これらのフィルターは通過しません。
    UO.WaitTarget(0, -1, -1, 10, 3, True, 20)
End Sub
```

**パラメーターと実行の説明:**

- 検索時に除外する self, serial=0、 普通 ignore list そして名前を選択しました type-フィルター;重複は削除されます。ダイレクトポジティブ serial これらのフィルターは通過しません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# serial を次の target リクエストのキューに入れるか、フィルターを使用してターゲットを選択します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 検索では、ロードされたオブジェクトのみが読み取られます。一致しない/無効な sentinel - メッセージと
    # CancelNextTarget。選択が成功すると、WaitTargetObject が呼び出され、TicksTarget が更新されます。彼自身
    # WaitTarget はアイテムを使用せず、target を開かず、サーバーがアイテムを処理するのを待ちません。

    # 検索では、ロードされたオブジェクトのみが読み取られます。一致しない/無効な sentinel - メッセージと CancelNextTarget。選択が成功すると、WaitTargetObject が呼び出され、TicksTarget が更新されます。 WaitTarget 自体はアイテムを使用せず、target を開いたり、サーバーがアイテムを処理するのを待ちません。
    UO.WaitTarget("lasttarget")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**パラメーターと実行の説明:**

- 検索では、ロードされたオブジェクトのみが読み取られます。一致しない/無効な sentinel - メッセージと CancelNextTarget。選択が成功すると、WaitTargetObject が呼び出され、TicksTarget が更新されます。 WaitTarget 自体はアイテムを使用せず、target を開いたり、サーバーがアイテムを処理するのを待ちません。

---

[ru](API-UO-WaitTarget) · [en](API-UO-WaitTarget-en) · [uk](API-UO-WaitTarget-uk) · [de](API-UO-WaitTarget-de) · [fr](API-UO-WaitTarget-fr) · [it](API-UO-WaitTarget-it) · [es](API-UO-WaitTarget-es) · [zh-tw](API-UO-WaitTarget-zh-tw) · [ja](API-UO-WaitTarget-ja) · [ko](API-UO-WaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
