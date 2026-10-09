# UO.IsYellowHits

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

黄色のヘルスバーフラグ mobile をチェックします。

## 正確な構文

```text
UO.IsYellowHits(ObjID:Any) -> Integer
```

## パラメーター

- `id` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。引数は必須です。あなた自身のために、self を渡してください。
- `ObjID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。引数は必須です。あなた自身のために、self を渡してください。
- `MobID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。引数は必須です。あなた自身のために、self を渡してください。

## 戻り値

Integer 1 - ロードされた mobile には IsYellowHits 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile ではありません。不明または削除されています。これはサーバー/互換性フラグであり、IDE テーマの色や HP 数量ではありません。フラグがないことは脆弱性を証明するものではありません。サーバーは保護を異なる方法で示す可能性があります。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- これはサーバー/互換性フラグであり、IDE テーマの色や HP 数量ではありません。フラグがないことは脆弱性を証明するものではありません。サーバーは保護を異なる方法で示す可能性があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

黄色のヘルスバーフラグ mobile をチェックします。

登録フォーム:
```text
UO.IsYellowHits(ObjID:Any) -> Integer
```

ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。

テストされたフラグメント C#:
```csharp
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetYellowBar

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。

テストされたフラグメント C#:
```csharp
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetYellowBar`.

Integer 1 - ロードされた mobile には IsYellowHits 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile ではありません。不明または削除されています。これはサーバー/互換性フラグであり、IDE テーマの色や HP 数量ではありません。フラグがないことは脆弱性を証明するものではありません。サーバーは保護を異なる方法で示す可能性があります。


## 使用例

### 自分の状態をチェックする

```vb
# 自分の状態をチェックする
#
# 黄色のヘルスバーフラグ mobile をチェックします。
#
# Integer 1 - ロードされた mobile には IsYellowHits 属性があります。 Integer 0 - 標識なし、
# オブジェクトは mobile ではなく、不明または削除されています。これはサーバー/互換性フラグであり、色ではありません
# 数量 HP ではなく、トピック IDE。フラグがないことは脆弱性を証明するものではありません。サーバーは次の可能性があります。
# 保護を別の方法で指定します。

SUB Main()
    # self 引数は明らかにその性格を選択します。 state - 1/0 のみ。
    # これはサーバー/互換性フラグであり、IDE テーマの色や HP 数量ではありません。フラグなし
    # 脆弱性を証明します。サーバーは保護を異なる方法で示す場合があります。

    VAR state = UO.IsYellowHits('self')
    VAR hp = UO.GetHP('self')
    UO.Print('Yellow flag: ' + STR(state))
    UO.Print('Known HP: ' + STR(hp))
END SUB
```

**パラメーターと実行の説明:**

- self 引数は明らかにその性格を選択します。 state - 1/0 のみ。
- これはサーバー/互換性フラグであり、IDE テーマの色や HP 数量ではありません。フラグがないことは脆弱性を証明するものではありません。サーバーは保護を異なる方法で示す可能性があります。

### 選択したmobileを確認してください

```vb
# 選択したmobileを確認してください
#
# 黄色のヘルスバーフラグ mobile をチェックします。
#
# Integer 1 - ロードされた mobile には IsYellowHits 属性があります。 Integer 0 - 標識なし、
# オブジェクトは mobile ではなく、不明または削除されています。これはサーバー/互換性フラグであり、色ではありません
# 数量 HP ではなく、トピック IDE。フラグがないことは脆弱性を証明するものではありません。サーバーは次の可能性があります。
# 保護を別の方法で指定します。

SUB Main()
    # IsNpc はアイテムと不明なオブジェクトを除外します。 target はライブ リンクではなく 1 つの serial を保存します
    # 変化するlasttargetへ。
    # 結果はフィールド IsYellowHits を参照します。データは受信後にのみ更新されます
    # クライアントによる対応する状態。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsYellowHits(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- IsNpc はアイテムと不明なオブジェクトを除外します。 target は、変化する lasttarget へのライブ リンクではなく、1 つの serial を保存します。
- 結果はフィールド IsYellowHits を参照します。データは、クライアントが適切な状態を受け取った後にのみ更新されます。

### 一時停止前後の状態を比較する

```vb
# 一時停止前後の状態を比較する
#
# 黄色のヘルスバーフラグ mobile をチェックします。
#
# Integer 1 - ロードされた mobile には IsYellowHits 属性があります。 Integer 0 - 標識なし、
# オブジェクトは mobile ではなく、不明または削除されています。これはサーバー/互換性フラグであり、色ではありません
# 数量 HP ではなく、トピック IDE。フラグがないことは脆弱性を証明するものではありません。サーバーは次の可能性があります。
# 保護を別の方法で指定します。

SUB Main()
    # WAIT(500) — ミリ秒単位で一時停止します。その後、mobile がまだ存在するかどうかが別途確認されます。
    # 2枚の写真を比較してみます。中間の変化が見逃される可能性があり、連続的ではありません
    # サーバーイベントへのサブスクリプション。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsYellowHits(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsYellowHits(target)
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

[ru](API-UO-IsYellowHits) · [en](API-UO-IsYellowHits-en) · [uk](API-UO-IsYellowHits-uk) · [de](API-UO-IsYellowHits-de) · [fr](API-UO-IsYellowHits-fr) · [it](API-UO-IsYellowHits-it) · [es](API-UO-IsYellowHits-es) · [zh-tw](API-UO-IsYellowHits-zh-tw) · [ja](API-UO-IsYellowHits-ja) · [ko](API-UO-IsYellowHits-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
