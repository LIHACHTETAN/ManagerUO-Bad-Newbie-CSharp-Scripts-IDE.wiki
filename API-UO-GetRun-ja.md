# UO.GetRun

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最後に知られた方向 mobile の実行フラグをチェックします。

## 正確な構文

```text
UO.GetRun() -> Integer
UO.GetRun(id:Any) -> Integer
```

## パラメーター

- `id` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。未指定の名前は 0 に解決されます。このコマンドは新しい target を開きません。 GetRun には、self の形式 GetRun() もあります。
- `ObjID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。未指定の名前は 0 に解決されます。このコマンドは新しい target を開きません。 GetRun には、self の形式 GetRun() もあります。
- `MobID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。未指定の名前は 0 に解決されます。このコマンドは新しい target を開きません。 GetRun には、self の形式 GetRun() もあります。

## 戻り値

Integer 1 - ロードされた mobile には Direction.Running 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile ではありません。不明または削除されています。前回の走行フラグは停止後も保持されてもよい。これはルートのアクティビティではなく、速度や残りの歩数でもありません。 self を移動するには、Moving() も使用します。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- 前回の走行フラグは停止後も保持されてもよい。これはルートのアクティビティではなく、速度や残りの歩数でもありません。 self を移動するには、Moving() も使用します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetRun

最後に知られた方向 mobile の実行フラグをチェックします。この段階で、`GetRun` が呼び出されます。ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。前回の走行フラグは停止後も保持されてもよい。これはルートのアクティビティではなく、速度や残りの歩数でもありません。 self を移動するには、Moving() も使用します。

```csharp
public int GetRun() => bridge.GetRun(bridge.Self);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetRun`.

#### 2. GetRun

`GetRun` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetRun` が呼び出されます。

```csharp
public int GetRun(InjectionValue id) => bridge.GetRun(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetRun`.

#### 3. GetRun

`GetRun` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetRun`.

外部コマンドの結果: Integer 1 - ロードされた mobile には Direction.Running 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile ではありません。不明または削除されています。前回の走行フラグは停止後も保持されてもよい。これはルートのアクティビティではなく、速度や残りの歩数でもありません。 self を移動するには、Moving() も使用します。


## 使用例

### 自分の状態をチェックする

```vb
# 自分の状態をチェックする
#
# 最後に知られた方向 mobile の実行フラグをチェックします。
#
# Integer 1 - ロードされた mobile には Direction.Running 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile
# ではありません。不明または削除されています。前回の走行フラグは停止後も保持されてもよい。これはルートのアクティビティではなく、速度や残りの歩数でもありません。 self
# を移動するには、Moving() も使用します。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # self 引数は明らかにその性格を選択します。 state - 1/0 のみ。
    # 前回の走行フラグは停止後も保持されてもよい。これはルートのアクティビティではなく、速度や残りの歩数でもありません。 self を移動するには、Moving() も使用します。

    # self 引数は明らかにその性格を選択します。 state - 1/0 のみ。
    VAR state = UO.GetRun('self')
    VAR moving = UO.Moving()
    UO.Print('Running flag: ' + STR(state))
    UO.Print('Self movement active: ' + STR(moving))
END SUB
```

**パラメーターと実行の説明:**

- self 引数は明らかにその性格を選択します。 state - 1/0 のみ。
- 前回の走行フラグは停止後も保持されてもよい。これはルートのアクティビティではなく、速度や残りの歩数でもありません。 self を移動するには、Moving() も使用します。

### 選択したmobileを確認してください

```vb
# 選択したmobileを確認してください
#
# 最後に知られた方向 mobile の実行フラグをチェックします。
#
# Integer 1 - ロードされた mobile には Direction.Running 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile
# ではありません。不明または削除されています。前回の走行フラグは停止後も保持されてもよい。これはルートのアクティビティではなく、速度や残りの歩数でもありません。 self
# を移動するには、Moving() も使用します。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # IsNpc はアイテムと不明なオブジェクトを除外します。 target は、変化する lasttarget へのライブ リンクではなく、1 つの serial を保存します。
    # 結果はフィールド Direction.Running を参照します。データは、クライアントが適切な状態を受け取った後にのみ更新されます。

    # IsNpc はアイテムと不明なオブジェクトを除外します。 target は、変化する lasttarget へのライブ リンクではなく、1 つの serial を保存します。
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetRun(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- IsNpc はアイテムと不明なオブジェクトを除外します。 target は、変化する lasttarget へのライブ リンクではなく、1 つの serial を保存します。
- 結果はフィールド Direction.Running を参照します。データは、クライアントが適切な状態を受け取った後にのみ更新されます。

### 一時停止前後の状態を比較する

```vb
# 一時停止前後の状態を比較する
#
# 最後に知られた方向 mobile の実行フラグをチェックします。
#
# Integer 1 - ロードされた mobile には Direction.Running 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile
# ではありません。不明または削除されています。前回の走行フラグは停止後も保持されてもよい。これはルートのアクティビティではなく、速度や残りの歩数でもありません。 self
# を移動するには、Moving() も使用します。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # WAIT(500) — ミリ秒単位で一時停止します。その後、mobile がまだ存在するかどうかが別途確認されます。
    # 2枚の写真を比較してみます。中間の変更は見逃される可能性があり、これはサーバー イベントへの継続的なサブスクリプションではありません。

    # WAIT(500) — ミリ秒単位で一時停止します。その後、mobile がまだ存在するかどうかが別途確認されます。
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.GetRun(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetRun(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- WAIT(500) — ミリ秒単位で一時停止します。その後、mobile がまだ存在するかどうかが別途確認されます。
- 2枚の写真を比較してみます。中間の変更は見逃される可能性があり、これはサーバー イベントへの継続的なサブスクリプションではありません。

---

[ru](API-UO-GetRun) · [en](API-UO-GetRun-en) · [uk](API-UO-GetRun-uk) · [de](API-UO-GetRun-de) · [fr](API-UO-GetRun-fr) · [it](API-UO-GetRun-it) · [es](API-UO-GetRun-es) · [zh-tw](API-UO-GetRun-zh-tw) · [ja](API-UO-GetRun-ja) · [ko](API-UO-GetRun-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
