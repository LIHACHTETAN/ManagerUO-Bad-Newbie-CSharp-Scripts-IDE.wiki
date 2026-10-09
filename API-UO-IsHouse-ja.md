# UO.IsHouse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ロードされたオブジェクト (家、船、または別のマルチタイル構造) の multi 属性をチェックします。

## 正確な構文

```text
UO.IsHouse(ObjID:Any) -> Integer
```

## パラメーター

- `ObjID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。

## 戻り値

Integer 1 は、IsMulti の特性を持つアイテムです。 Integer 0 は通常のアイテム、mobile は不明またはリモート オブジェクトです。この名前は結果を住宅に限定しません。船でも 1 を与えることもできます。チームは家の所有者、地域、エリアを返しません。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

ロードされたオブジェクト (家、船、または別のマルチタイル構造) の multi 属性をチェックします。

登録フォーム:
```text
UO.IsHouse(ObjID:Any) -> Integer
```

ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。

テストされたフラグメント C#:
```csharp
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. IsHouse

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。

テストされたフラグメント C#:
```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsHouse`.

Integer 1 は、IsMulti の特性を持つアイテムです。 Integer 0 は通常のアイテム、mobile は不明またはリモート オブジェクトです。この名前は結果を住宅に限定しません。船でも 1 を与えることもできます。チームは家の所有者、地域、エリアを返しません。


## 使用例

### 選択したデザインを確認する

```vb
# 選択したデザインを確認する
#
# ロードされたオブジェクト (家、船、その他のマルチタイル) の multi 属性をチェックします。
# デザイン。
#
# Integer 1 は、IsMulti の特性を持つアイテムです。 Integer 0 - 共通項目、mobile、不明、または
# リモートオブジェクト。名前は結果を家に限定しません。船も 1 を与える可能性があります。
# チームは家の所有者、地域、エリアを返しません。

SUB Main()
    # target には、別の壁の graphic ではなく、オブジェクト multi の serial が含まれている必要があります。
    # 1 はクラス multi を意味します。これは、その構造物が住宅用建物であることを証明するものではありません。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsHouse(target) THEN
        UO.Print('Loaded multi structure')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- target には、別の壁の graphic ではなく、オブジェクト multi の serial が含まれている必要があります。
- 1 はクラス multi を意味します。これは、その構造物が住宅用建物であることを証明するものではありません。

### multiを通常商品から分離

```vb
# multiを通常商品から分離
#
# ロードされたオブジェクト (家、船、その他のマルチタイル) の multi 属性をチェックします。
# デザイン。
#
# Integer 1 は、IsMulti の特性を持つアイテムです。 Integer 0 - 共通項目、mobile、不明、または
# リモートオブジェクト。名前は結果を家に限定しません。船も 1 を与える可能性があります。
# チームは家の所有者、地域、エリアを返しません。

SUB Main()
    # まず存在がチェックされ、次に mobile が除外されます。
    # Exists のないゼロは、通常のオブジェクトではなく、オブジェクトがないことを意味する可能性があります。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        IF UO.IsNpc(target) = 0 THEN
            IF UO.IsHouse(target) THEN
                UO.Print('Multi')
            ELSE
                UO.Print('Ordinary item')
            END IF
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- まず存在がチェックされ、次に mobile が除外されます。
- Exists のないゼロは、通常のオブジェクトではなく、オブジェクトがないことを意味する可能性があります。

### キャラクターの位置と家のオブジェクトを混同しないでください

```vb
# キャラクターの位置と家のオブジェクトを混同しないでください
#
# ロードされたオブジェクト (家、船、その他のマルチタイル) の multi 属性をチェックします。
# デザイン。
#
# Integer 1 は、IsMulti の特性を持つアイテムです。 Integer 0 - 共通項目、mobile、不明、または
# リモートオブジェクト。名前は結果を家に限定しません。船も 1 を与える可能性があります。
# チームは家の所有者、地域、エリアを返しません。

SUB Main()
    # self - mobile なので、家の中でも最初の結果は 0 と等しくなります。
    # 設計をテストするには、独自の serial を渡します。チームは周りに家を探していません
    # キャラクター。

    VAR selfIsMulti = UO.IsHouse('self')
    VAR selectedIsMulti = UO.IsHouse('lasttarget')
    UO.Print('Self: ' + STR(selfIsMulti))
    UO.Print('Selected object: ' + STR(selectedIsMulti))
END SUB
```

**パラメーターと実行の説明:**

- self - mobile なので、家の中でも最初の結果は 0 と等しくなります。
- 設計をテストするには、独自の serial を渡します。チームはキャラクターの周りに家を探しているわけではありません。

---

[ru](API-UO-IsHouse) · [en](API-UO-IsHouse-en) · [uk](API-UO-IsHouse-uk) · [de](API-UO-IsHouse-de) · [fr](API-UO-IsHouse-fr) · [it](API-UO-IsHouse-it) · [es](API-UO-IsHouse-es) · [zh-tw](API-UO-IsHouse-zh-tw) · [ja](API-UO-IsHouse-ja) · [ko](API-UO-IsHouse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
