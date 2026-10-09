# UO.GetMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ID のプロパティのコンパクトなレコードを収集します。

## 正確な構文

```text
UO.GetMobile(ID:Any) -> Any
```

## パラメーター

- `ID` — 特定のオブジェクトの Serial/ID: Integer、10 進数/hex 文字列、または確立されたエイリアス self、backpack、lasttarget、lastobject、または名前 AddObject。これはgraphic/typeではありません。

## 戻り値

9 フィールドの Array: [0] Integer serial、[1] String 名、[2] Integer X、[3] Integer Y、[4] Integer Z、[5] Integer HP、[6] Integer MaxHP、[7] Integer notoriety、[8] Integer 方向0..7。不明な ID の場合、配列には 9 フィールドもあります。渡された ID は保存され、名前は空で、使用できない数値プロパティは 0 に等しくなります。これは完全な Pascal record TMobile ではありません。

## 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素が世界から消える場合があります。アクションを実行する前に、Exists(serial) を確認してください。
- フィールドが 9 つあるからといって、そのキャラクターの存在が確認されるわけではありません。 Existsを使用してください。コマンド自体は、ID が Mobile に属しているかどうかをチェックしません。アイテムの名前/座標およびゼロ文字プロパティが返される場合があります。
- 別の文字の HP/MaxHP はサーバーから送信されたスケールに依存します。 Z - 機器の層ではなく、高さです。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ID のプロパティのコンパクトなレコードを収集します。この段階では、`GetName`、`GetX`、`GetY`、`GetZ`、`GetHP`、`GetMaxHP`、`GetNotoriety`、`GetDir`と呼ばれます。クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。 Array は、0 のインデックスを持つ配列です。 VARに保存し、アクセスする前にGetArrayLengthを確認してください。スナップショットを作成した後、要素が世界から消える場合があります。アクションを実行する前に、Exists(serial) を確認してください。フィールドが 9 つあるからといって、そのキャラクターの存在が確認されるわけではありません。 Existsを使用します。チーム自体は、ID が Mobile に属していることを確認しません。アイテムの名前/座標およびゼロ文字プロパティが返される場合があります。別の文字の HP/MaxHP はサーバーから送信されたスケールに依存します。 Z - 高さ、機器の層ではありません。

```csharp
case "getmobile":
                {
                    int id = Arg(0);
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),
                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),
                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))
                    });
                }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetName

`GetName` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetName`.

#### 3. GetX

`GetX` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetX`.

#### 4. GetY

`GetY` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetY`.

#### 5. GetZ

`GetZ` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetZ`.

#### 6. GetHP

`GetHP` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetHP`.

#### 7. GetMaxHP

`GetMaxHP` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetMaxHP`.

#### 8. GetNotoriety

`GetNotoriety` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetNotoriety`.

#### 9. GetDir

`GetDir` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetDir`.

外部コマンドの結果: 9 フィールドからの Array: [0] Integer serial、[1] String 名、[2] Integer X、[3] Integer Y、 [4] Integer Z、[5] Integer HP、[6] Integer MaxHP、[7] Integer notoriety、[8] Integer方向 0..7。不明な ID の場合、配列には 9 フィールドもあります。渡された ID は保存され、名前は空で、使用できない数値プロパティは 0 に等しくなります。これは完全な Pascal record TMobile ではありません。


## 使用例

### キャラクターの名前と健康状態を読み上げます

```vb
# キャラクターの名前と健康状態を読み上げます
#
# ID のプロパティのコンパクトなレコードを収集します。
#
# 9 フィールドの Array: [0] Integer serial、[1] String 名、[2] Integer X、[3] Integer Y、[4] Integer Z、[5]
# Integer HP、[6] Integer MaxHP、[7] Integer notoriety、[8] Integer 方向0..7。不明な ID の場合、配列には 9
# フィールドもあります。渡された ID は保存され、名前は空で、使用できない数値プロパティは 0 に等しくなります。これは完全な Pascal record TMobile ではありません。

SUB Main()
    # ID=self。 [1] は名前です。[5]/[6] は、Mana ではなく、現在および最大の HP です。
    # 配列には 9 つの固定フィールドがあります。ワールドに入る前に、空の名前と 0/0 が可能です。

    # ID=self。 [1] は名前です。[5]/[6] は、Mana ではなく、現在および最大の HP です。
    VAR mobile = UO.GetMobile('self')
    UO.Print(mobile[1] + ': ' + STR(mobile[5]) + '/' + STR(mobile[6]))
END SUB
```

**パラメーターと実行の説明:**

- ID=self。 [1] は名前です。[5]/[6] は、Mana ではなく、現在および最大の HP です。
- 配列には 9 つの固定フィールドがあります。ワールドに入る前に、空の名前と 0/0 が可能です。

### 選択した文字の座標を読み取ります

```vb
# 選択した文字の座標を読み取ります
#
# ID のプロパティのコンパクトなレコードを収集します。
#
# 9 フィールドの Array: [0] Integer serial、[1] String 名、[2] Integer X、[3] Integer Y、[4] Integer Z、[5]
# Integer HP、[6] Integer MaxHP、[7] Integer notoriety、[8] Integer 方向0..7。不明な ID の場合、配列には 9
# フィールドもあります。渡された ID は保存され、名前は空で、使用できない数値プロパティは 0 に等しくなります。これは完全な Pascal record TMobile ではありません。

SUB Main()
    # lasttarget は文字を指す必要があります。 [2]/[3]/[4] - 世界の X/Y/Z。
    # まず、オブジェクトの存在がチェックされます。 target がバッグ内のアイテムの場合、座標はそのガンプを参照します。

    # lasttarget は文字を指す必要があります。 [2]/[3]/[4] - 世界の X/Y/Z。
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print(STR(mobile[2]) + ',' + STR(mobile[3]) + ',' + STR(mobile[4]))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- lasttarget は文字を指す必要があります。 [2]/[3]/[4] - 世界の X/Y/Z。
- まず、オブジェクトの存在がチェックされます。 target がバッグ内のアイテムの場合、座標はそのガンプを参照します。

### 選択したMobileのステータスを確認します

```vb
# 選択したMobileのステータスを確認します
#
# ID のプロパティのコンパクトなレコードを収集します。
#
# 9 フィールドの Array: [0] Integer serial、[1] String 名、[2] Integer X、[3] Integer Y、[4] Integer Z、[5]
# Integer HP、[6] Integer MaxHP、[7] Integer notoriety、[8] Integer 方向0..7。不明な ID の場合、配列には 9
# フィールドもあります。渡された ID は保存され、名前は空で、使用できない数値プロパティは 0 に等しくなります。これは完全な Pascal record TMobile ではありません。

SUB Main()
    # [7] は notoriety の値、[8] は 0..7 の方向です。 type のフィールドはありません。
    # このコマンドは既知のデータを読み取りますが、キャラクターに指示を出したり、戦闘モードを切り替えたりするものではありません。

    # [7] は notoriety の値、[8] は 0..7 の方向です。 type のフィールドはありません。
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print('Notoriety: ' + STR(mobile[7]))
        UO.Print('Direction: ' + STR(mobile[8]))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- [7] は notoriety の値、[8] は 0..7 の方向です。 type のフィールドはありません。
- このコマンドは既知のデータを読み取りますが、キャラクターに指示を出したり、戦闘モードを切り替えたりするものではありません。

---

[ru](API-UO-GetMobile) · [en](API-UO-GetMobile-en) · [uk](API-UO-GetMobile-uk) · [de](API-UO-GetMobile-de) · [fr](API-UO-GetMobile-fr) · [it](API-UO-GetMobile-it) · [es](API-UO-GetMobile-es) · [zh-tw](API-UO-GetMobile-zh-tw) · [ja](API-UO-GetMobile-ja) · [ko](API-UO-GetMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
