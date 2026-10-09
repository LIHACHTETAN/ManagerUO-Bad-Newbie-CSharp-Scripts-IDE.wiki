# UO.IsMovable

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択ルール Classic UO に従って、既知の項目の移植性のローカルな兆候をチェックします。

## 正確な構文

```text
UO.IsMovable(ObjID:Any) -> Integer
```

## パラメーター

- `ObjID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。

## 戻り値

Integer 1 - アイテムは削除されておらず、multi ではなく、地上のアイテムのローカル重量/Movable ルールによってブロックされていません。 Integer 0 - mobile、multi、不明/削除されたアイテム、または地面にブロックされたアイテム。 1 は、Drag/MoveItem の成功を保証しません。範囲、アクセス、カーソル状態、および最終的なサーバーの決定は個別にチェックされます。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- 地上では、レコードの重み tiledata が 90 より大きく、サーバー フラグ Movable が欠落している場合、アイテムはロックされているとみなされます。重量 90 以下の場合、このフラグは必要ありません。
- コンテナ内では、地面にあるアイテムをブロックするというルールは適用されません。ここでの tiledata のウェイトはサービス属性であり、GetQuantity やキャラクターの現在のウェイトではありません。
- 他の顧客向けドキュメントには、異なる重量の説明が記載されている場合があります。このクライアントの実際のルール GameActions.PickUp はここで説明されています。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

選択ルール Classic UO に従って、既知のアイテムの移植性のローカルな兆候をチェックします。

登録フォーム:
```text
UO.IsMovable(ObjID:Any) -> Integer
```

ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。

テストされたフラグメント C#:
```csharp
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. IsMovable

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。

テストされたフラグメント C#:
```csharp
public int IsMovable(int id) => Invoke(() =>
            _world.Items.Get(unchecked((uint)id)) is Item item
            && !item.IsDestroyed && !item.IsMulti
            && (!item.OnGround || !item.IsLocked) ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsMovable`.

Integer 1 - アイテムは削除されておらず、multi ではなく、地上のアイテムのローカル重量/Movable ルールによってブロックされていません。 Integer 0 - mobile、multi、不明/削除されたアイテム、または地面にブロックされたアイテム。 1 は、Drag/MoveItem の成功を保証しません。範囲、アクセス、カーソル状態、および最終的なサーバーの決定は個別にチェックされます。


## 使用例

### 最後の項目を移動せずに確認します

```vb
# 最後の項目を移動せずに確認します
#
# 選択ルール Classic UO に従って、既知の項目の移植性のローカルな兆候をチェックします。
#
# Integer 1 - 項目は削除されず、multi も削除されず、ローカルの重み付けルール/Movable によってブロックされません。
# 地面にある物体。 Integer 0 - mobile、multi、不明/削除されたアイテム、または
# 地面にブロックされた物体。 1 は、Drag/MoveItem の成功を保証しません: 範囲、アクセス、
# カーソルの状態とサーバーの最終決定は個別にチェックされます。

SUB Main()
    # item - 最後に使用したアイテムの serial。 movableという数字は数量ではありません。
    # この例では、何も取得せず、サーバーに何も送信しません。

    VAR item = UO.GetSerial('lastobject')
    VAR movable = UO.IsMovable(item)
    UO.Print('Locally movable 1/0: ' + STR(movable))
END SUB
```

**パラメーターと実行の説明:**

- item - 最後に使用したアイテムの serial。 movableという数字は数量ではありません。
- この例では、何も取得せず、サーバーに何も送信しません。

### 符号と距離を別途推定

```vb
# 符号と距離を別途推定
#
# 選択ルール Classic UO に従って、既知の項目の移植性のローカルな兆候をチェックします。
#
# Integer 1 - 項目は削除されず、multi も削除されず、ローカルの重み付けルール/Movable によってブロックされません。
# 地面にある物体。 Integer 0 - mobile、multi、不明/削除されたアイテム、または
# 地面にブロックされた物体。 1 は、Drag/MoveItem の成功を保証しません: 範囲、アクセス、
# カーソルの状態とサーバーの最終決定は個別にチェックされます。

SUB Main()
    # 地上のアイテムの場合、GetDistance はクライアントの既知の範囲を示します。
    # movable=1 であっても、オブジェクトが遠すぎる可能性があります。肯定的な結果はそうではありません
    # サーバーへの転送許可。

    VAR item = UO.GetSerial('lasttarget')
    IF UO.Exists(item) THEN
        VAR movable = UO.IsMovable(item)
        VAR distance = UO.GetDistance(item)
        UO.Print('Movable: ' + STR(movable))
        UO.Print('Distance: ' + STR(distance))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 地上のアイテムの場合、GetDistance はクライアントの既知の範囲を示します。
- movable=1 であっても、オブジェクトが遠すぎる可能性があります。肯定的な結果は、サーバーからの転送の許可を示しているわけではありません。

### 見つかったスタック全体を確認する

```vb
# 見つかったスタック全体を確認する
#
# 選択ルール Classic UO に従って、既知の項目の移植性のローカルな兆候をチェックします。
#
# Integer 1 - 項目は削除されず、multi も削除されず、ローカルの重み付けルール/Movable によってブロックされません。
# 地面にある物体。 Integer 0 - mobile、multi、不明/削除されたアイテム、または
# 地面にブロックされた物体。 1 は、Drag/MoveItem の成功を保証しません: 範囲、アクセス、
# カーソルの状態とサーバーの最終決定は個別にチェックされます。

SUB Main()
    # FindType は、バックパック内の任意の色の serial ゴールドを 1 つ選択します。
    # IsMovable はアイテム全体をチェックします。 GetQuantity は 1 の数を個別に読み取ります。結果
    # IsMovable はこのカウンターを置き換えません。

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.IsMovable(item) THEN
            VAR units = UO.GetQuantity(item)
            UO.Print('Selected stack units: ' + STR(units))
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- FindType は、バックパック内の任意の色の serial ゴールドを 1 つ選択します。
- IsMovable はアイテム全体をチェックします。 GetQuantity は 1 の数を個別に読み取ります。結果 IsMovable はこのカウンターを置き換えません。

---

[ru](API-UO-IsMovable) · [en](API-UO-IsMovable-en) · [uk](API-UO-IsMovable-uk) · [de](API-UO-IsMovable-de) · [fr](API-UO-IsMovable-fr) · [it](API-UO-IsMovable-it) · [es](API-UO-IsMovable-es) · [zh-tw](API-UO-IsMovable-zh-tw) · [ja](API-UO-IsMovable-ja) · [ko](API-UO-IsMovable-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
