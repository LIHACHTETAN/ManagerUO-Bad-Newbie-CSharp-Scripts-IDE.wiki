# UO.GetZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ロードされたオブジェクトまたは現在のキャラクターの Z フィールドを読み取ります。

## 正確な構文

```text
UO.GetZ() -> Integer
UO.GetZ(ObjID:Any) -> Any
UO.GetZ(id:Integer) -> Integer
UO.GetZ(id:String) -> Integer
```

## パラメーター

- `id` — graphic/type ではなく、Serial/ID オブジェクト。番号、hex 文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。
- `ObjID` — graphic/type ではなく、Serial/ID オブジェクト。番号、hex 文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。

## 戻り値

Integer — Z の高さ。不明なオブジェクトの場合は、0 が返されます。ゼロも有効な座標です。高さは負の値にすることもできます。これは機器レイヤーや静的インデックスではありません。

## 動作

- クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。
- 不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。
- 地面上のキャラクターまたはオブジェクトの場合、これはワールド座標です。コンテナ X/Y 内のアイテムには、ガンプ内の位置が与えられます。このコマンドは、それらをオーナーのワールド座標に変換しません。
- オブジェクトの現在の座標が読み取られます。確認待ちのステップは、このコマンドではルート計算に変換されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. GetZ

ロードされたオブジェクトまたは現在のキャラクターの Z フィールドを読み取ります。

登録フォーム:
```text
UO.GetZ() -> Integer
UO.GetZ(id:String) -> Integer
UO.GetZ(id:Integer) -> Integer
UO.GetZ(ObjID:Any) -> Any
```

クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。

テストされたフラグメント C#:
```csharp
public int GetZ() => GetZ("self");
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetZ`.

#### 2. GetZ

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Existsと特定のアクションの条件を確認してください。

テストされたフラグメント C#:
```csharp
public int GetZ(string id) => GetZ(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetZ`.

#### 3. GetZ

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

地面上のキャラクターまたはオブジェクトの場合、これはワールド座標です。コンテナ X/Y 内のアイテムには、ガンプ内の位置が与えられます。このコマンドは、それらをオーナーのワールド座標に変換しません。

テストされたフラグメント C#:
```csharp
public int GetZ(int id) => bridge.GetZ(id);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetZ`.

#### 4. ExecuteClientApiCompatibility

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

オブジェクトの現在の座標が読み取られます。確認待ちのステップは、このコマンドではルート計算に変換されません。

テストされたフラグメント C#:
```csharp
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 5. GetZ

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

オブジェクトの現在の座標が読み取られます。確認待ちのステップは、このコマンドではルート計算に変換されません。

テストされたフラグメント C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetZ`.

Integer — Z の高さ。不明なオブジェクトの場合は、0 が返されます。ゼロも有効な座標です。高さは負の値にすることもできます。これは機器レイヤーや静的インデックスではありません。


## 使用例

### あなたの座標を読み取ります

```vb
# あなたの座標を読み取ります
#
# ロードされたオブジェクトまたは現在のキャラクターの Z フィールドを読み取ります。
#
# Integer — Z の高さ。不明なオブジェクトの場合は、0 が返されます。ゼロでも可
# コーディネート。高さは負の値にすることもできます。これは機器レイヤーや静的インデックスではありません。

SUB Main()
    # 引数のない形式では、現在の文字である self が選択されます。
    # position には、serial ではなく、Z の高さが含まれます。

    VAR position = UO.GetZ()
    UO.Print('Z: ' + STR(position))
END SUB
```

**パラメーターと実行の説明:**

- 引数のない形式では、現在の文字である self が選択されます。
- position には、serial ではなく、Z の高さが含まれます。

### 選択した文字と比較する

```vb
# 選択した文字と比較する
#
# ロードされたオブジェクトまたは現在のキャラクターの Z フィールドを読み取ります。
#
# Integer — Z の高さ。不明なオブジェクトの場合は、0 が返されます。ゼロでも可
# コーディネート。高さは負の値にすることもできます。これは機器レイヤーや静的インデックスではありません。

SUB Main()
    # lasttarget は、地面にロードされたキャラクターまたはアイテムを指す必要があります。
    # delta - 1 つの軸に沿った差。ルートの長さではありません。値は次のとおりである可能性があります
    # ネガティブな。

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetZ(other) - UO.GetZ()
        UO.Print('Difference: ' + STR(delta))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- lasttarget は、地面にロードされたキャラクターまたはアイテムを指す必要があります。
- delta - 1 つの軸に沿った差。ルートの長さではありません。値は負の値になる可能性があります。

### ポイントを覚えて後で比較してください

```vb
# ポイントを覚えて後で比較してください
#
# ロードされたオブジェクトまたは現在のキャラクターの Z フィールドを読み取ります。
#
# Integer — Z の高さ。不明なオブジェクトの場合は、0 が返されます。ゼロでも可
# コーディネート。高さは負の値にすることもできます。これは機器レイヤーや静的インデックスではありません。

SUB Main()
    # id="self" は、文字選択の明示的な形式です。 WAIT=500 ミリ秒。
    # 比較では、Z 軸の変化のみが示されています。別の軸を変更したり、ここを回転したりすることはできません
    # が考慮されます。

    VAR before = UO.GetZ('self')
    WAIT(500)
    VAR after = UO.GetZ('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- id="self" は、文字選択の明示的な形式です。 WAIT=500 ミリ秒。
- 比較では、Z 軸の変化のみが示されています。ここでは、別の軸の変更や回転は考慮されていません。

---

[ru](API-UO-GetZ) · [en](API-UO-GetZ-en) · [uk](API-UO-GetZ-uk) · [de](API-UO-GetZ-de) · [fr](API-UO-GetZ-fr) · [it](API-UO-GetZ-it) · [es](API-UO-GetZ-es) · [zh-tw](API-UO-GetZ-zh-tw) · [ja](API-UO-GetZ-ja) · [ko](API-UO-GetZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
