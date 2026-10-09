# UO.MoveItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

特定のアイテム/スタックを serial に沿って 1 つ転送します。キャプチャしてコンテナまたは地面にドロップします。

## 正確な構文

```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

## パラメーター

- `id` — 特定の項目/文字の Serial: 数字、hex/10 進数文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus、または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。続行する前に、Exists を確認してください。
- `item` — 特定の項目/文字の Serial: 数字、hex/10 進数文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus、または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。続行する前に、Exists を確認してください。
- `amount` — 1 つのスタック内のユニットの数。 0 または負の値はスタック全体を意味します。ポジティブは利用可能な数量によって制限されます。 MassMove を制限するのはスタックの数ではありません。デフォルトは0。
- `targetContainer` — Serial コンテナまたはセット名 AddObject; backpack/self/my はバックパックを選択し、receiving/catchbag ～ SetCatchBag はバックパックなしを選択します。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus は、正しいコンテナーに解決された場合に有効です。 ground または 0 は明らかに土地を選択します。 -1は以前のバックパックセレクターです。不明な名前または指定されていない名前を指定すると、アイテムがキャプチャされる前にエラーが発生します。宛先引数を指定しないと、バックパックが使用されます。
- `container` — Serial コンテナまたはセット名 AddObject; backpack/self/my はバックパックを選択し、receiving/catchbag ～ SetCatchBag はバックパックなしを選択します。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus は、正しいコンテナーに解決された場合に有効です。 ground または 0 は明らかに土地を選択します。 -1は以前のバックパックセレクターです。不明な名前または指定されていない名前を指定すると、アイテムがキャプチャされる前にエラーが発生します。宛先引数を指定しないと、バックパックが使用されます。
- `x` — コンテナの場合 - ガンプの X、デフォルトでは 65535 (自動的に)。地上 - ワールド X、デフォルト キャラクター X。
- `y` — ガンプまたはワールドの Y Y;コンテナの場合はデフォルトの 65535、土地の場合は Y 文字です。
- `z` — 高さ。デフォルトではコンテナ内の 0 、または地面上のキャラクターの Z です。
- `timeout` — 7 番目の引数: 最大待機時間 (ミリ秒)、デフォルトは 1000。負の値は 0 と同じです。 8 番目の waitConfirmation=true でのみ使用されます。
- `waitConfirmation` — 8 番目の引数: true/1 には、世界の変化が観察されるという期待が含まれます。 false/0 (デフォルト) リクエストの送信結果を返します。

## 戻り値

Integer 1 - クライアントはキャプチャおよびリセット要求を受け入れました。 0 - リクエストを完了できませんでした。 waitConfirmation=true の場合、ユニットはコンテナ/座標の観察可能な変化、または元のスタックの減少をさらに必要とします。これは新しいスタックの serial ではなく、転送された items の数でもありません。サーバーが動作を拒否する場合があります。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- 1 から 8 までのすべての引数の長さがサポートされます。 x が指定されている場合は、y/z を省略できます。それらには、説明されているデフォルト値が適用されます。
- 既知の宛先名はキャプチャ前に解決されます。土地の場合は明示的に ground/0 を使用します。名前のタイプミスによってアイテムが床に投げ込まれてはいけません。
- アイテムはチェスト、バッグ、またはバックパックに入れることができます。ground は、元のコンテナに関係なく、目的地を地上に設定します。最初の引数はチェストや type ではなく、アイテム自体の serial を指定します。チーム自体がタックルを実行します。最初にマウスで項目を掴む必要はありません。
- DropCheckCoord が有効な場合、2 セルを超えて地面へのダンプは拒否されます。サーバーはさらに、空きスペースをチェックします。 X/Y - ピクセルをガンプするのではなく、セルをマップします。 Z — 選択したサーフェスの高さ (負の値を含む)。コンテナの場合、X/Y は依然としてそのガンプ内の場所を意味します。
- 確認の待機では、クライアントのワールドの状態が使用されます。部分的なスタックの場合は数量の減少、全体の場合はコンテナー、地上の場合は別の X/Y/Z です。コンテナ内でのガンプの正確な位置は、この予想では確認できません。スタックの消失/マージにより検証が複雑になる可能性があります。
- これは個々の transaction ID の確認ではありません。アイテムがすでに同じコンテナ内にあった場合、コンテナを一致させても、ガンプ内での新しい移動は証明されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. MoveItem

特定のアイテム/スタックを serial に沿って 1 つ転送します。キャプチャしてコンテナまたは地面にドロップします。

登録フォーム:
```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

1 から 8 までのすべての引数の長さがサポートされます。 x が指定されている場合は、y/z を省略できます。これらには、説明されているデフォルト値が適用されます。

テストされたフラグメント C#:
```csharp
public int MoveItem(InjectionValue id)
            => CompactMoveItem(new[] { id });
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `MoveItem`.

#### 2. MoveItem

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

既知の宛先名はキャプチャ前に解決されます。土地の場合は、明示的に ground/0 を使用します。名前のタイプミスによってアイテムが床に投げ込まれてはいけません。

テストされたフラグメント C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount)
            => CompactMoveItem(new[] { id, amount });
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `MoveItem`.

#### 3. MoveItem

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

アイテムはチェスト、バッグ、またはバックパックに入れることができます。ground は、元のコンテナに関係なく、目的地を地上に設定します。最初の引数はチェストや type ではなく、アイテム自体の serial を指定します。チーム自体がタックルを実行します。最初にマウスで項目を掴む必要はありません。

テストされたフラグメント C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)
            => CompactMoveItem(new[] { id, amount, targetContainer });
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `MoveItem`.

#### 4. MoveItem

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

DropCheckCoord がオンの場合、2 セルを超えた地面へのダンプは拒否されます。サーバーはさらに、空きスペースをチェックします。 X/Y - ピクセルをガンプするのではなく、セルをマップします。 Z — 選択したサーフェスの高さ (負の値を含む)。コンテナの場合、X/Y は依然としてガンプ内の場所を意味します。

テストされたフラグメント C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)
            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `MoveItem`.

#### 5. Register

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

確認の待機では、クライアントのワールドの状態が使用されます。部分的なスタックの場合は数量の減少、全体の場合はコンテナー、地上の場合は別の X/Y/Z です。コンテナ内でのガンプの正確な位置は、この予想では確認できません。スタックの消失/マージにより検証が複雑になる可能性があります。

テストされたフラグメント C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 6. Register

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これは個々の transaction ID の確認ではありません。アイテムがすでに同じコンテナ内にあった場合、コンテナを一致させても、ガンプ内での新しい移動は証明されません。

テストされたフラグメント C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 7. Register

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これは個々の transaction ID の確認ではありません。アイテムがすでに同じコンテナ内にあった場合、コンテナを一致させても、ガンプ内での新しい移動は証明されません。

テストされたフラグメント C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 8. Register

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これは個々の transaction ID の確認ではありません。アイテムがすでに同じコンテナ内にあった場合、コンテナを一致させても、ガンプ内での新しい移動は証明されません。

テストされたフラグメント C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
            foreach (int arity in new[] { 4, 5, 7, 8 })
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

#### 9. Register

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これは個々の transaction ID の確認ではありません。アイテムがすでに同じコンテナ内にあった場合、コンテナを一致させても、ガンプ内での新しい移動は証明されません。

テストされたフラグメント C#:
```csharp
                string[] names = { "item", "amount", "container", "x", "y", "z", "timeout", "waitConfirmation" };
                metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", capturedArity,
                    values => new InjectionValue(CompactMoveItem(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactMoveItem", names, capturedArity,
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Register`.

Integer 1 - クライアントはキャプチャおよびリセット要求を受け入れました。 0 - リクエストを完了できませんでした。 waitConfirmation=true の場合、ユニットはコンテナ/座標の観察可能な変化、または元のスタックの減少をさらに必要とします。これは新しいスタックの serial ではなく、転送された items の数でもありません。サーバーが動作を拒否する場合があります。


## 使用例

### バックパック内のアイテム全体

```vb
# バックパック内のアイテム全体
#
# 特定のアイテム/スタックを serial に沿って 1 つ転送します。キャプチャしてコンテナまたは地面にドロップします。
#
# Integer 1 - クライアントはキャプチャおよびリセット要求を受け入れました。 0 - リクエストを完了できませんでした。いつ
# waitConfirmation=true ユニットにはさらに観察可能な変更が必要です
# コンテナ/座標を変更するか、元のスタックを減らします。これは新しいスタックの serial ではなく、数値でもありません
# itemsを転送しました。サーバーが動作を拒否する場合があります。

SUB Main()
    # loot - 名前は AddObject; amount は存在せず、0 と同等です。目的はバックパックです。
    # 特定のタイプのすべてのアイテムではなく、1 つのアイテム/スタックが転送されます。

    VAR ok = UO.MoveItem('loot')
    UO.Print('Move request: ' + STR(ok))
END SUB
```

**パラメーターと実行の説明:**

- loot - 名前は AddObject; amount は存在せず、0 と同等です。目的はバックパックです。
- 特定のタイプのすべてのアイテムではなく、1 つのアイテム/スタックが転送されます。

### スタックの一部を特定のチェストの位置に移動

```vb
# スタックの一部を特定のチェストの位置に移動
#
# 特定のアイテム/スタックを serial に沿って 1 つ転送します。キャプチャしてコンテナまたは地面にドロップします。
#
# Integer 1 - クライアントはキャプチャおよびリセット要求を受け入れました。 0 - リクエストを完了できませんでした。いつ
# waitConfirmation=true ユニットにはさらに観察可能な変更が必要です
# コンテナ/座標を変更するか、元のスタックを減らします。これは新しいスタックの serial ではなく、数値でもありません
# itemsを転送しました。サーバーが動作を拒否する場合があります。

SUB Main()
    # 1 つのスタックの amount=10 ユニット、chest - コンテナ名、ガンプ内の x/y=60/70、z=0。
    # 数量には、MassMove で採用されている「10 スタック」の値がありません。

    VAR ok = UO.MoveItem('loot', 10, 'chest', 60, 70, 0)
END SUB
```

**パラメーターと実行の説明:**

- 1 つのスタックの amount=10 ユニット、chest - コンテナ名、ガンプ内の x/y=60/70、z=0。
- 数量には、MassMove で採用されている「10 スタック」の値がありません。

### キャラクターの下の地面

```vb
# キャラクターの下の地面
#
# 特定のアイテム/スタックを serial に沿って 1 つ転送します。キャプチャしてコンテナまたは地面にドロップします。
#
# Integer 1 - クライアントはキャプチャおよびリセット要求を受け入れました。 0 - リクエストを完了できませんでした。いつ
# waitConfirmation=true ユニットにはさらに観察可能な変更が必要です
# コンテナ/座標を変更するか、元のスタックを減らします。これは新しいスタックの serial ではなく、数値でもありません
# itemsを転送しました。サーバーが動作を拒否する場合があります。

SUB Main()
    # ground は明らかに土地を選択しています。不足している X/Y/Z はキャラクターから取得されます。
    # 別の点については、範囲と DropCheckCoord を考慮して、そのワールド座標を渡します。

    VAR ok = UO.MoveItem('loot', 0, 'ground')
END SUB
```

**パラメーターと実行の説明:**

- ground は明らかに土地を選択しています。不足している X/Y/Z はキャラクターから取得されます。
- 別の点については、範囲と DropCheckCoord を考慮して、そのワールド座標を渡します。

### 胸からキャラクターの隣の地面まで

```vb
# 胸からキャラクターの隣の地面まで
#
# 特定のアイテム/スタックを serial に沿って 1 つ転送します。キャプチャしてコンテナまたは地面にドロップします。
#
# Integer 1 - クライアントはキャプチャおよびリセット要求を受け入れました。 0 - リクエストを完了できませんでした。いつ
# waitConfirmation=true ユニットにはさらに観察可能な変更が必要です
# コンテナ/座標を変更するか、元のスタックを減らします。これは新しいスタックの serial ではなく、数値でもありません
# itemsを転送しました。サーバーが動作を拒否する場合があります。

SUB Main()
    # ground_item - 選択したアイテムの serial が開いたチェストに保存されました。オリジナルチェスト
    # 別のパラメータとして渡されません。 amount=0 はスタック全体を取得します。たとえば、10 には最大 10 個かかります。
    # このスタックのユニット。
    # ground は明らかに土地を選択しています。 x/y - X に沿ったセルごとの絶対セル座標
    # キャラクター。 z はキャラクタから取得され、隣接するサーフェスが同じ高さにある場合に適しています。オン
    # 階段、テーブル、その他の床の場合は、目的の表面の実際の Z を設定します。
    # sent=1 は、クライアントによるリクエストの送信を意味します。 8 番目のパラメータを指定しないと、サーバーの確認はできません
    # 予想される。値 0 は、リクエストが失敗したことを意味します。これは 1/0 のチェックですので、
    # 有効な sent = TRUE および sent = FALSE。
    # 足元に直接リセットするには、UO.MoveItem('ground_item'、0、'ground') で十分です。
    # 3 つの座標がキャラクターから取得されます。チェスト内に配置するには、ground の代わりに、次のように指定します。
    # serial/胸ネームとガンプ座標。

    ' Select the item inside the open chest, not the chest itself.
    UO.AddObject('ground_item')
    ' World tile coordinates; use the actual height of the destination surface.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    ' amount=0 moves the complete stack. No preceding Drag is needed.
    VAR sent = UO.MoveItem('ground_item', 0, 'ground', x, y, z)
    IF sent = 1 THEN
        UO.Print('Ground move request sent')
    ELSE
        UO.Print('Ground move request was not sent')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ground_item - 選択したアイテムの serial が開いたチェストに保存されました。元のチェストは別のパラメータとして渡されません。 amount=0 はスタック全体を取得します。たとえば、10 はこのスタックの最大 10 ユニットを使用します。
- ground は明らかに土地を選択しています。 x/y - 絶対セルは、キャラクターから X に沿って 1 つのセルを座標します。 z はキャラクタから取得され、隣接するサーフェスが同じ高さにある場合に適しています。階段、テーブル、その他の床に、希望する面の実際の Z を設置します。
- sent=1 は、クライアントによるリクエストの送信を意味します。 8 番目のパラメータを指定しないと、サーバーの確認は期待されません。値 0 は、リクエストが失敗したことを意味します。これは 1/0 チェックであるため、sent = TRUE および sent = FALSE が有効です。
- 足元に直接ドロップするには、UO.MoveItem('ground_item', 0, 'ground') で十分です。3 つの座標はすべてキャラクターから取得されます。チェスト内に配置するには、ground の代わりに、serial/チェストの名前とガンプの座標を指定します。

### 観察可能な確認をリクエストする

```vb
# 観察可能な確認をリクエストする
#
# 特定のアイテム/スタックを serial に沿って 1 つ転送します。キャプチャしてコンテナまたは地面にドロップします。
#
# Integer 1 - クライアントはキャプチャおよびリセット要求を受け入れました。 0 - リクエストを完了できませんでした。いつ
# waitConfirmation=true ユニットにはさらに観察可能な変更が必要です
# コンテナ/座標を変更するか、元のスタックを減らします。これは新しいスタックの serial ではなく、数値でもありません
# itemsを転送しました。サーバーが動作を拒否する場合があります。

SUB Main()
    # waitConfirmation=TRUE であるため、timeout=1500 ミリ秒が使用されます。 x/y=-1 - 自動配置。
    # 0 は、すでに送信されたリクエストがタイムアウトしたことを意味する可能性があります。やみくもに転送を繰り返さないでください。まず
    # 商品の現在の状態を確認します。

    VAR ok = UO.MoveItem('loot', 0, 'backpack', -1, -1, 0, 1500, TRUE)
    IF ok = 0 THEN
        UO.Print('Move was rejected or not confirmed')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- waitConfirmation=TRUE であるため、timeout=1500 ミリ秒が使用されます。 x/y=-1 - 自動配置。
- 0 は、すでに送信されたリクエストがタイムアウトしたことを意味する可能性があります。やみくもに転送を繰り返さないでください。まずは商品の現状をご確認ください。

---

[ru](API-UO-MoveItem) · [en](API-UO-MoveItem-en) · [uk](API-UO-MoveItem-uk) · [de](API-UO-MoveItem-de) · [fr](API-UO-MoveItem-fr) · [it](API-UO-MoveItem-it) · [es](API-UO-MoveItem-es) · [zh-tw](API-UO-MoveItem-zh-tw) · [ja](API-UO-MoveItem-ja) · [ko](API-UO-MoveItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
