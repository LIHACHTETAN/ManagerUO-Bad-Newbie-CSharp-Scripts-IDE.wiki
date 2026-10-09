# UO.GetLocked

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

mobileの麻痺をチェックする。

## 正確な構文

```text
UO.GetLocked(id:Any) -> Integer
```

## パラメーター

- `id` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。引数は必須です。あなた自身のために、self を渡してください。
- `ObjID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。引数は必須です。あなた自身のために、self を渡してください。
- `MobID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。引数は必須です。あなた自身のために、self を渡してください。

## 戻り値

Integer 1 - ロードされた mobile には IsParalyzed 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile ではありません。不明または削除されています。 Locked という名前にもかかわらず、これはチェストロックでも、固定されている物体でも、動けない理由でもありません。 Paralyzed と同じフラグが読み取られます。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- Locked という名前にもかかわらず、これはチェストロックでも、固定されている物体でも、動けない理由でもありません。 Paralyzed と同じフラグが読み込まれます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetLocked

mobile麻痺をチェック。この段階で、`GetLocked` が呼び出されます。ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。 Locked という名前にもかかわらず、これはチェストロックでも、固定されている物体でも、動けない理由でもありません。 Paralyzed と同じフラグが読み込まれます。

```csharp
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetLocked`.

#### 2. GetLocked

`GetLocked` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetLocked`.

外部コマンドの結果: Integer 1 - ロードされた mobile には IsParalyzed 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile ではありません。不明または削除されています。 Locked という名前にもかかわらず、これはチェストロックでも、固定されている物体でも、動けない理由でもありません。 Paralyzed と同じフラグが読み取られます。


## 使用例

### 自分の状態をチェックする

```vb
# 自分の状態をチェックする
#
# mobileの麻痺をチェックする。
#
# Integer 1 - ロードされた mobile には IsParalyzed 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile
# ではありません。不明または削除されています。 Locked という名前にもかかわらず、これはチェストロックでも、固定されている物体でも、動けない理由でもありません。 Paralyzed
# と同じフラグが読み取られます。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # self 引数は明らかにその性格を選択します。 state - 1/0 のみ。
    # Locked という名前にもかかわらず、これはチェストロックでも、固定されている物体でも、動けない理由でもありません。 Paralyzed と同じフラグが読み込まれます。

    # self 引数は明らかにその性格を選択します。 state - 1/0 のみ。
    VAR state = UO.GetLocked('self')
    VAR paralyzed = UO.Paralyzed()
    UO.Print('GetLocked: ' + STR(state))
    UO.Print('Paralyzed: ' + STR(paralyzed))
END SUB
```

**パラメーターと実行の説明:**

- self 引数は明らかにその性格を選択します。 state - 1/0 のみ。
- Locked という名前にもかかわらず、これはチェストロックでも、固定されている物体でも、動けない理由でもありません。 Paralyzed と同じフラグが読み込まれます。

### 選択したmobileを確認してください

```vb
# 選択したmobileを確認してください
#
# mobileの麻痺をチェックする。
#
# Integer 1 - ロードされた mobile には IsParalyzed 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile
# ではありません。不明または削除されています。 Locked という名前にもかかわらず、これはチェストロックでも、固定されている物体でも、動けない理由でもありません。 Paralyzed
# と同じフラグが読み取られます。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # IsNpc はアイテムと不明なオブジェクトを除外します。 target は、変化する lasttarget へのライブ リンクではなく、1 つの serial を保存します。
    # 結果はフィールド IsParalyzed を参照します。データは、クライアントが適切な状態を受け取った後にのみ更新されます。

    # IsNpc はアイテムと不明なオブジェクトを除外します。 target は、変化する lasttarget へのライブ リンクではなく、1 つの serial を保存します。
    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetLocked(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- IsNpc はアイテムと不明なオブジェクトを除外します。 target は、変化する lasttarget へのライブ リンクではなく、1 つの serial を保存します。
- 結果はフィールド IsParalyzed を参照します。データは、クライアントが適切な状態を受け取った後にのみ更新されます。

### 一時停止前後の状態を比較する

```vb
# 一時停止前後の状態を比較する
#
# mobileの麻痺をチェックする。
#
# Integer 1 - ロードされた mobile には IsParalyzed 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile
# ではありません。不明または削除されています。 Locked という名前にもかかわらず、これはチェストロックでも、固定されている物体でも、動けない理由でもありません。 Paralyzed
# と同じフラグが読み取られます。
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
        VAR before = UO.GetLocked(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetLocked(target)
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

[ru](API-UO-GetLocked) · [en](API-UO-GetLocked-en) · [uk](API-UO-GetLocked-uk) · [de](API-UO-GetLocked-de) · [fr](API-UO-GetLocked-fr) · [it](API-UO-GetLocked-it) · [es](API-UO-GetLocked-es) · [zh-tw](API-UO-GetLocked-zh-tw) · [ja](API-UO-GetLocked-ja) · [ko](API-UO-GetLocked-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
