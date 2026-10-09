# UO.Drag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

特定の項目をカーソルに移動します。別の 4 つの引数フォームで、Windows ウィンドウ内でマウスをドラッグします。

## 正確な構文

```text
UO.Drag(fromX:Integer, fromY:Integer, toX:Integer, toY:Integer) -> Unit
UO.Drag(id:Any) -> Integer
UO.Drag(id:Any, amount:Any) -> Integer
UO.Drag(id:Any, amount:Any, timeout:Any) -> Integer
```

## パラメーター

- `id` — 特定の項目/文字の Serial: 数字、hex/10 進数文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus、または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。続行する前に、Exists を確認してください。
- `amount` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。存在しない場合は、0 と同等です。
- `timeout` — オプションの 3 番目の引数: 指定されたミリ秒数まで監視可能な Picking を待ちます。デフォルトは0。負の値は 0 と同じです。
- `fromX` — 4 つの Integer の形式のみ: クライアント ウィンドウのピクセル内のマウスの最初の X。
- `fromY` — クライアント ウィンドウ ピクセルの初期マウス Y。
- `toX` — マウスの最終的な X (ピクセル単位)。
- `toY` — マウスの最終的な Y (ピクセル単位)。

## 戻り値

1..3 引数 Integer の場合: 1 - リフト要求はクライアントによって受け入れられました (timeout>0 ではビジー カーソルも観察されました)。 0 - リフトが拒否されたか、タイムアウトが経過しました。 4 つの引数 Unit の場合: 戻り値はありません。これはIDの商品ではありません。

## 動作

- ゲーム転送の場合、推奨される形式は id[,amount[,timeout]] とそれに続く DropItem または 1 つの MoveItem です。
- fromX/fromY/toX/toY フォームは、Windows マウス イベント (移動、押し、移動、解放) を使用します。サーバーの確認はなく、ウィンドウの実際のコンテンツ/フォーカスに依存します。
- ビジー カーソルは、宛先への転送が成功したことを意味しません。キャプチャとリリースは別のアクションです。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. Drag

特定の項目をカーソルに移動します。別の 4 つの引数フォームで、Windows ウィンドウ内でマウスをドラッグします。ゲーム転送の場合、推奨される形式は id[,amount[,timeout]] とそれに続く DropItem または 1 つの MoveItem です。 fromX/fromY/toX/toY フォームは、Windows マウス イベント (移動、押し、移動、解放) を使用します。サーバーの確認はなく、ウィンドウの実際のコンテンツ/フォーカスに依存します。ビジー カーソルは、宛先への転送が成功したことを意味しません。キャプチャとリリースは別のアクションです。

```csharp
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Drag`.

#### 2. Drag

`Drag` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Drag`.

#### 3. Drag

`Drag` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`DragItem`、`Picking`、`Wait` が呼び出されます。

```csharp
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)
        {
            int serial = GetObject(id);
            if (serial == 0)
                return 0;
            int requestedAmount = NumberConversions.ToInt(amount);
            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));
            int result = bridge.DragItem(serial, requestedAmount);
            if (result == 0 || timeoutMs <= 0)
                return result;

            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);
            do
            {
                if (bridge.Picking() != 0)
                    return 1;
                if (DateTime.UtcNow >= deadline)
                    break;
                bridge.Wait(10);
            }
            while (true);

            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");
            return 0;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Drag`.

#### 4. Drag

`Drag` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Drag` が呼び出されます。

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Drag`.

#### 5. DragItem

`DragItem` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `DragItem`.

#### 6. Picking

`Picking` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Picking`.

#### 7. Wait

`Wait` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Wait`.

#### 8. Drag

`Drag` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => Invoke(() =>
        {
            WarpMouse(fromX, fromY);
            mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero);
            try { WarpMouse(toX, toY); }
            finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); }
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Drag`.

外部コマンドの結果: 1..3 引数 Integer の場合: 1 - リフト要求はクライアントによって受け入れられました (timeout>0 ではビジー カーソルも観察されました)。 0 - リフトが拒否されたか、タイムアウトが経過しました。 4 つの引数 Unit の場合: 戻り値はありません。これはIDの商品ではありません。


## 使用例

### スタック全体を拾ってバックパックに入れます

```vb
# スタック全体を拾ってバックパックに入れます
#
# 特定の項目をカーソルに移動します。別の 4 つの引数フォームで、Windows ウィンドウ内でマウスをドラッグします。
#
# 1..3 引数 Integer の場合: 1 - リフト要求はクライアントによって受け入れられました (timeout>0 ではビジー カーソルも観察されました)。 0 -
# リフトが拒否されたか、タイムアウトが経過しました。 4 つの引数 Unit の場合: 戻り値はありません。これはIDの商品ではありません。

SUB Main()
    # loot - serial 経由 AddObject。 amount=0 はスタック全体を意味します。 -1/-1 はガンプ内に自動配置を設定します。
    # DropItem は同じ runtime のキャプチャを完了します。 1 つは、サーバーの確認ではなく、リクエストが送信されたことを意味します。

    # loot - serial 経由 AddObject。 amount=0 はスタック全体を意味します。 -1/-1 はガンプ内に自動配置を設定します。
    IF UO.Drag('loot', 0) THEN
        VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        UO.Print('Drop request: ' + STR(dropped))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- loot - serial 経由 AddObject。 amount=0 はスタック全体を意味します。 -1/-1 はガンプ内に自動配置を設定します。
- DropItem は同じ runtime のキャプチャを完了します。 1 つは、サーバーの確認ではなく、リクエストが送信されたことを意味します。

### 待ち時間を制限してスタックの一部を取得する

```vb
# 待ち時間を制限してスタックの一部を取得する
#
# 特定の項目をカーソルに移動します。別の 4 つの引数フォームで、Windows ウィンドウ内でマウスをドラッグします。
#
# 1..3 引数 Integer の場合: 1 - リフト要求はクライアントによって受け入れられました (timeout>0 ではビジー カーソルも観察されました)。 0 -
# リフトが拒否されたか、タイムアウトが経過しました。 4 つの引数 Unit の場合: 戻り値はありません。これはIDの商品ではありません。

SUB Main()
    # amount=10 - 1 つのスタックで最大 10 ユニット。 timeout=500ミリ秒。
    # 44/55 - 地図ではなく、バックパック内の座標。アイテムを取得できない場合、DropItem は呼び出されません。

    # amount=10 - 1 つのスタックで最大 10 ユニット。 timeout=500ミリ秒。
    IF UO.Drag('loot', 10, 500) THEN
        VAR dropped = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- amount=10 - 1 つのスタックで最大 10 ユニット。 timeout=500ミリ秒。
- 44/55 - 地図ではなく、バックパック内の座標。アイテムを取得できない場合、DropItem は呼び出されません。

### 握る前に手がふさがっているか確認してください

```vb
# 握る前に手がふさがっているか確認してください
#
# 特定の項目をカーソルに移動します。別の 4 つの引数フォームで、Windows ウィンドウ内でマウスをドラッグします。
#
# 1..3 引数 Integer の場合: 1 - リフト要求はクライアントによって受け入れられました (timeout>0 ではビジー カーソルも観察されました)。 0 -
# リフトが拒否されたか、タイムアウトが経過しました。 4 つの引数 Unit の場合: 戻り値はありません。これはIDの商品ではありません。

SUB Main()
    # 1 つの引数 Drag はスタック全体を意味し、timeout=0 となります。
    # Picking はクライアントの共有カーソルをチェックします。 2 つの独立した移行を同時に実行しないでください。

    # 1 つの引数 Drag はスタック全体を意味し、timeout=0 となります。
    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 1 つの引数 Drag はスタック全体を意味し、timeout=0 となります。
- Picking はクライアントの共有カーソルをチェックします。 2 つの独立した移行を同時に実行しないでください。

### 4 つのマウス座標

```vb
# 4 つのマウス座標
#
# 特定の項目をカーソルに移動します。別の 4 つの引数フォームで、Windows ウィンドウ内でマウスをドラッグします。
#
# 1..3 引数 Integer の場合: 1 - リフト要求はクライアントによって受け入れられました (timeout>0 ではビジー カーソルも観察されました)。 0 -
# リフトが拒否されたか、タイムアウトが経過しました。 4 つの引数 Unit の場合: 戻り値はありません。これはIDの商品ではありません。

SUB Main()
    # これらはウィンドウ ピクセルです: 開始 (100、120)、終了 (260、180)。 serial、amount、timeout はありません。
    # 必要な要素がこれらの場所にある場合にのみ使用してください。項目の場合は、serial でアドレス指定する方が確実です。

    # これらはウィンドウ ピクセルです: 開始 (100、120)、終了 (260、180)。 serial、amount、timeout はありません。
    UO.Drag(100, 120, 260, 180)
END SUB
```

**パラメーターと実行の説明:**

- これらはウィンドウ ピクセルです: 開始 (100、120)、終了 (260、180)。 serial、amount、timeout はありません。
- 必要な要素がこれらの場所にある場合にのみ使用してください。項目の場合は、serial でアドレス指定する方が確実です。

---

[ru](API-UO-Drag) · [en](API-UO-Drag-en) · [uk](API-UO-Drag-uk) · [de](API-UO-Drag-de) · [fr](API-UO-Drag-fr) · [it](API-UO-Drag-it) · [es](API-UO-Drag-es) · [zh-tw](API-UO-Drag-zh-tw) · [ja](API-UO-Drag-ja) · [ko](API-UO-Drag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
