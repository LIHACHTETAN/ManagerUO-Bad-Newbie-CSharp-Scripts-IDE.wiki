# UO.GetY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ロードされたオブジェクトまたは現在のキャラクターの Y フィールドを読み取ります。

## 正確な構文

```text
UO.GetY() -> Integer
UO.GetY(ObjID:Any) -> Any
UO.GetY(id:Integer) -> Integer
UO.GetY(id:String) -> Integer
```

## パラメーター

- `id` — graphic/type ではなく、Serial/ID オブジェクト。番号、hex 文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。
- `ObjID` — graphic/type ではなく、Serial/ID オブジェクト。番号、hex 文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。

## 戻り値

Integer — Y を座標します。不明なオブジェクトの場合は、0 が返されます。ゼロも有効な座標です。ワールド オブジェクトのセルで測定されます。これらは画面のピクセルではありません。

## 動作

- クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。
- 不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。
- 地面上のキャラクターまたはオブジェクトの場合、これはワールド座標です。コンテナ X/Y 内のアイテムには、ガンプ内の位置が与えられます。このコマンドは、それらをオーナーのワールド座標に変換しません。
- オブジェクトの現在の座標が読み取られます。確認待ちのステップは、このコマンドではルート計算に変換されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. GetY

ロードされたオブジェクトまたは現在のキャラクターの Y フィールドを読み取ります。

登録フォーム:
```text
UO.GetY() -> Integer
UO.GetY(id:String) -> Integer
UO.GetY(id:Integer) -> Integer
UO.GetY(ObjID:Any) -> Any
```

クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。

テストされたフラグメント C#:
```csharp
public int GetY() => GetY("self");
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetY`.

#### 2. GetY

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Existsと特定のアクションの条件を確認してください。

テストされたフラグメント C#:
```csharp
public int GetY(string id) => GetY(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetY`.

#### 3. GetY

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

地面上のキャラクターまたはオブジェクトの場合、これはワールド座標です。コンテナ X/Y 内のアイテムには、ガンプ内の位置が与えられます。このコマンドは、それらをオーナーのワールド座標に変換しません。

テストされたフラグメント C#:
```csharp
public int GetY(int id) => bridge.GetY(id);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetY`.

#### 4. ExecuteClientApiCompatibility

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

オブジェクトの現在の座標が読み取られます。確認待ちのステップは、このコマンドではルート計算に変換されません。

テストされたフラグメント C#:
```csharp
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 5. GetY

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

オブジェクトの現在の座標が読み取られます。確認待ちのステップは、このコマンドではルート計算に変換されません。

テストされたフラグメント C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetY`.

Integer — Y を座標します。不明なオブジェクトの場合は、0 が返されます。ゼロも有効な座標です。ワールド オブジェクトのセルで測定されます。これらは画面のピクセルではありません。


## 使用例

### あなたの座標を読み取ります

```vb
# あなたの座標を読み取ります
#
# ロードされたオブジェクトまたは現在のキャラクターの Y フィールドを読み取ります。
#
# Integer — Y を座標します。不明なオブジェクトの場合は、0 が返されます。ゼロも
# 有効な座標。ワールド オブジェクトのセルで測定されます。これらは画面のピクセルではありません。

SUB Main()
    # 引数のない形式では、現在の文字である self が選択されます。
    # position には、serial ではなく、座標 Y が含まれます。

    VAR position = UO.GetY()
    UO.Print('Y: ' + STR(position))
END SUB
```

**パラメーターと実行の説明:**

- 引数のない形式では、現在の文字である self が選択されます。
- position には、serial ではなく、座標 Y が含まれます。

### 選択した文字と比較する

```vb
# 選択した文字と比較する
#
# ロードされたオブジェクトまたは現在のキャラクターの Y フィールドを読み取ります。
#
# Integer — Y を座標します。不明なオブジェクトの場合は、0 が返されます。ゼロも
# 有効な座標。ワールド オブジェクトのセルで測定されます。これらは画面のピクセルではありません。

SUB Main()
    # lasttarget は、地面にロードされたキャラクターまたはアイテムを指す必要があります。
    # delta - 1 つの軸に沿った差。ルートの長さではありません。値は次のとおりである可能性があります
    # ネガティブな。

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetY(other) - UO.GetY()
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
# ロードされたオブジェクトまたは現在のキャラクターの Y フィールドを読み取ります。
#
# Integer — Y を座標します。不明なオブジェクトの場合は、0 が返されます。ゼロも
# 有効な座標。ワールド オブジェクトのセルで測定されます。これらは画面のピクセルではありません。

SUB Main()
    # id="self" は、文字選択の明示的な形式です。 WAIT=500 ミリ秒。
    # 比較では、Y 軸の変化のみが示されています。別の軸を変更したり、ここを回転したりすることはできません
    # が考慮されます。

    VAR before = UO.GetY('self')
    WAIT(500)
    VAR after = UO.GetY('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- id="self" は、文字選択の明示的な形式です。 WAIT=500 ミリ秒。
- 比較では、Y 軸の変化のみが示されています。ここでは、別の軸の変更や回転は考慮されていません。

---

[ru](API-UO-GetY) · [en](API-UO-GetY-en) · [uk](API-UO-GetY-uk) · [de](API-UO-GetY-de) · [fr](API-UO-GetY-fr) · [it](API-UO-GetY-it) · [es](API-UO-GetY-es) · [zh-tw](API-UO-GetY-zh-tw) · [ja](API-UO-GetY-ja) · [ko](API-UO-GetY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
