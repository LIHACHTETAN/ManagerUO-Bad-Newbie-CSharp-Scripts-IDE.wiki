# UO.Grab

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。

## 正確な構文

```text
UO.Grab() -> Integer
UO.Grab(Count:Any, ObjID:Any) -> Any
UO.Grab(amount:Any, item:Any, container:Any) -> Integer
UO.Grab(amount:Any, item:Any, container:Any, timeout:Any) -> Integer
UO.Grab(amount:Integer, id:Integer) -> Integer
UO.Grab(amount:Integer, id:String) -> Integer
UO.Grab(amount:String, id:String) -> Integer
UO.Grab(id:Any) -> Integer
```

## パラメーター

- `id` — Serial/アイテムのエイリアス。引数がない場合、対話型の選択が始まります。引数を 1 つ指定すると、この項目の 1 単位が取得されます。
- `item` — Serial/アイテムのエイリアス。引数がない場合、対話型の選択が始まります。引数を 1 つ指定すると、この項目の 1 単位が取得されます。
- `ObjID` — Serial/アイテムのエイリアス。引数がない場合、対話型の選択が始まります。引数を 1 つ指定すると、この項目の 1 単位が取得されます。
- `amount` — 2..4 の形式では、数量が最初の引数で、次に item です。 0 は、MoveItem のルールに従ったスタック全体を意味します。 Grab(item) の形式で順序を変更しないでください。
- `Count` — 2..4 の形式では、数量が最初の引数で、次に item です。 0 は、MoveItem のルールに従ったスタック全体を意味します。 Grab(item) の形式で順序を変更しないでください。
- `container` — フォーム 3/4 のみ: 明示的な割り当て。それなし - state.ReceivingContainer、>0の場合、それ以外の場合はbackpack。目的地の self/my/backpack という行はバックパックを意味します。 ground - 接地。
- `timeout` — 形式は 4 のみ (ミリ秒)。 CompactMoveItem に送信され、確認を待っています。座標 ground は、self、コンテナ - 0xFFFF/0xFFFF/0 から取得されます。

## 戻り値

Integer Boolean: 1 - 対話型の選択が受け入れられるか、選択されたフォームに従って転送が受け入れ/確認されます。 0 - 失敗/適切なアイテムがありません。引数のない結果は、項目がすでに転送されたことを意味するものではありません。

## 動作

- CompactGrab は、履歴形式 Grab(item)=1 ユニットを保持します。 timeout のないフォームは、確認の待機を強制せずに CompactMoveItem を使用します。 timeout の形式では、wait=true を指定します。
- Serial 0 はすぐに 0 を与えます。未解決/不適切なオブジェクトは、MoveItem によってさらにチェックされます。サーバー ルール、stack amount、および現在のコンテナーが結果に影響します。 3/4 つの引数は drop 座標ではありません。
- amount<=0 は全スタックを要求します。timeout 形式の負数は 0 になり、最低一回はローカル確認を行います。確認間隔は 10 ms です。一部の移動は元の数量減少、全体は移動先と地面の X/Y/Z を確認します。これは世界状態の観察で、新しい対応済み応答ではありません。すでに一致する状態なら即座に成功し、送信済みでも timeout で 0 になります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. CompactGrab

アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。

CompactGrab は、履歴形式 Grab(item)=1 ユニットを保持します。 timeout のないフォームは、確認の待機を強制せずに CompactMoveItem を使用します。 timeout の形式では、wait=true を指定します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CompactGrab`.

#### 2. CompactMoveItem

CompactGrab は、履歴形式 Grab(item)=1 ユニットを保持します。 timeout のないフォームは、確認の待機を強制せずに CompactMoveItem を使用します。 timeout の形式では、wait=true を指定します。

Serial 0 はすぐに 0 を与えます。未解決/不適切なオブジェクトは、MoveItem によってさらにチェックされます。サーバー ルール、stack amount、および現在のコンテナーが結果に影響します。 3/4 つの引数は drop 座標ではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CompactMoveItem`.

#### 3. RequestInteractiveGrabTarget

Serial 0 はすぐに 0 を与えます。未解決/不適切なオブジェクトは、MoveItem によってさらにチェックされます。サーバー ルール、stack amount、および現在のコンテナーが結果に影響します。 3/4 つの引数は drop 座標ではありません。

Integer Boolean: 1 - 対話型の選択が受け入れられるか、選択されたフォームに従って転送が受け入れ/確認されます。 0 - 失敗/適切なアイテムがありません。引数のない結果は、項目がすでに転送されたことを意味するものではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RequestInteractiveGrabTarget`.

#### 4. WaitForMoveConfirmation

amount<=0 は全スタックを要求します。timeout 形式の負数は 0 になり、最低一回はローカル確認を行います。確認間隔は 10 ms です。一部の移動は元の数量減少、全体は移動先と地面の X/Y/Z を確認します。これは世界状態の観察で、新しい対応済み応答ではありません。すでに一致する状態なら即座に成功し、送信済みでも timeout で 0 になります。

amount<=0 は全スタックを要求します。timeout 形式の負数は 0 になり、最低一回はローカル確認を行います。確認間隔は 10 ms です。一部の移動は元の数量減少、全体は移動先と地面の X/Y/Z を確認します。これは世界状態の観察で、新しい対応済み応答ではありません。すでに一致する状態なら即座に成功し、送信済みでも timeout で 0 になります。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitForMoveConfirmation`.

Serial 0 はすぐに 0 を与えます。未解決/不適切なオブジェクトは、MoveItem によってさらにチェックされます。サーバー ルール、stack amount、および現在のコンテナーが結果に影響します。 3/4 つの引数は drop 座標ではありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。
#
# Integer Boolean: 1 - インタラクティブな選択が受け入れられ、または転送が受け入れられ/確認されました。
# 選択されたフォーム; 0 - 失敗/適切なアイテムがありません。決定的でない結果は意味しない
# アイテムはすでに転送されているということ。

Sub Main()
    # アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。

    # アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。
    Dim accepted = UO.Grab()
    UO.Print(accepted)
End Sub
```

**パラメーターと実行の説明:**

- アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。
#
# Integer Boolean: 1 - インタラクティブな選択が受け入れられ、または転送が受け入れられ/確認されました。
# 選択されたフォーム; 0 - 失敗/適切なアイテムがありません。決定的でない結果は意味しない
# アイテムはすでに転送されているということ。

Sub Main()
    # CompactGrab は、履歴形式 Grab(item)=1 ユニットを保持します。 timeoutを使用しないフォーム
    # 確認を強制的に待たずに CompactMoveItem; timeout の形式では、wait=true を指定します。

    # CompactGrab は、履歴形式 Grab(item)=1 ユニットを保持します。 timeout のないフォームは、確認の待機を強制せずに CompactMoveItem を使用します。 timeout の形式では、wait=true を指定します。
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab("lastobject"))
    End If
End Sub
```

**パラメーターと実行の説明:**

- CompactGrab は、履歴形式 Grab(item)=1 ユニットを保持します。 timeout のないフォームは、確認の待機を強制せずに CompactMoveItem を使用します。 timeout の形式では、wait=true を指定します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。
#
# Integer Boolean: 1 - インタラクティブな選択が受け入れられ、または転送が受け入れられ/確認されました。
# 選択されたフォーム; 0 - 失敗/適切なアイテムがありません。決定的でない結果は意味しない
# アイテムはすでに転送されているということ。

Sub Main()
    # Serial 0 はすぐに 0 を与えます。未解決/不適切なオブジェクトは、MoveItem によってさらにチェックされます。
    # サーバー ルール、stack amount、および現在のコンテナーが結果に影響します。 3 つまたは 4 つの引数
    # drop 座標ではありません。

    # Serial 0 はすぐに 0 を与えます。未解決/不適切なオブジェクトは、MoveItem によってさらにチェックされます。サーバー ルール、stack amount、および現在のコンテナーが結果に影響します。 3/4 つの引数は drop 座標ではありません。
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab(0, "lastobject", "backpack", 2000))
    End If
End Sub
```

**パラメーターと実行の説明:**

- Serial 0 はすぐに 0 を与えます。未解決/不適切なオブジェクトは、MoveItem によってさらにチェックされます。サーバー ルール、stack amount、および現在のコンテナーが結果に影響します。 3/4 つの引数は drop 座標ではありません。

---

[ru](API-UO-Grab) · [en](API-UO-Grab-en) · [uk](API-UO-Grab-uk) · [de](API-UO-Grab-de) · [fr](API-UO-Grab-fr) · [it](API-UO-Grab-it) · [es](API-UO-Grab-es) · [zh-tw](API-UO-Grab-zh-tw) · [ja](API-UO-Grab-ja) · [ko](API-UO-Grab-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
