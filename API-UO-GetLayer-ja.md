# UO.GetLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

アイテムの実機レイヤーを読み込み、レイヤー名Basicに変換します。

## 正確な構文

```text
UO.GetLayer() -> String
UO.GetLayer(id:Any) -> String
```

## パラメーター

- `id` — 特定のオブジェクトの Serial、または解決可能なエイリアス ("self"、"backpack"、"lasttarget"、または保存された名前 AddObject など)。 Graphic/typeはここでは送信されません。引数のない形式では self を使用します。

## 戻り値

String は、"Rhand"、"Lhand"、"Hat"、"Bpack"、"Mount" などのレイヤーの名前です。レイヤー番号の最初の正規名が返されるため、Helmet は "Hat" として出力され、Backpack は "Bpack" として出力されます。ゼロレイヤー、不明なアイテム、または self は "Invalid" になります。不明なゼロ以外の数値は、"0xNN" としてフォーマットされます。これは、serial、graphic、Zの高さではありません。

## 動作

- このコマンドはクライアントのローカル データを読み取ります。 target は送信されず、サーバー上のオブジェクトも変更されません。
- 数値 0 は有効なデータ値である可能性があります。オブジェクトの存在をプロパティの値だけでなく、Exists(serial) によってチェックします。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetLayer

アイテムの実機レイヤーを読み込み、レイヤー名Basicに変換します。このコマンドはクライアントのローカル データを読み取ります。 target は送信されず、サーバー上のオブジェクトも変更されません。数値 0 は有効なデータ値である可能性があります。プロパティの値だけでなく、Exists(serial) によってオブジェクトが存在しないことを確認します。

```csharp
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetLayer`.

#### 2. GetLayer

`GetLayer` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetLayer` が呼び出されます。

```csharp
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetLayer`.

#### 3. GetLayer

`GetLayer` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetLayer`.

外部コマンドの概要: String は、"Rhand"、"Lhand"、"Hat"、"Bpack"、"Mount" などのレイヤーの名前です。レイヤー番号の最初の正規名が返されるため、Helmet は "Hat" として出力され、Backpack は "Bpack" として出力されます。ゼロレイヤー、不明なアイテム、または self は "Invalid" になります。不明なゼロ以外の数値は、"0xNN" としてフォーマットされます。これは、serial、graphic、Zの高さではありません。


## 使用例

### 右手のオブジェクトのレイヤーを決定する

```vb
# 右手のオブジェクトのレイヤーを決定する
#
# アイテムの実機レイヤーを読み込み、レイヤー名Basicに変換します。
#
# String は、"Rhand"、"Lhand"、"Hat"、"Bpack"、"Mount" などのレイヤーの名前です。レイヤー番号の最初の正規名が返されるため、Helmet は
# "Hat" として出力され、Backpack は "Bpack" として出力されます。ゼロレイヤー、不明なアイテム、または self は "Invalid"
# になります。不明なゼロ以外の数値は、"0xNN" としてフォーマットされます。これは、serial、graphic、Zの高さではありません。

SUB Main()
    # ObjAtLayer("Rhand") は右側の項目を選択します。 0 は空のスロットを意味します。
    # GetLayer は、見つかったアイテムの serial を受け取り、文字列 "Rhand" を返します。

    # ObjAtLayer("Rhand") は右側の項目を選択します。 0 は空のスロットを意味します。
    VAR item = UO.ObjAtLayer('Rhand')
    IF item <> 0 THEN
        VAR layer = UO.GetLayer(item)
        UO.Print(layer)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ObjAtLayer("Rhand") は右側の項目を選択します。 0 は空のスロットを意味します。
- GetLayer は、見つかったアイテムの serial を受け取り、文字列 "Rhand" を返します。

### バックパックのレイヤー名を確認する

```vb
# バックパックのレイヤー名を確認する
#
# アイテムの実機レイヤーを読み込み、レイヤー名Basicに変換します。
#
# String は、"Rhand"、"Lhand"、"Hat"、"Bpack"、"Mount" などのレイヤーの名前です。レイヤー番号の最初の正規名が返されるため、Helmet は
# "Hat" として出力され、Backpack は "Bpack" として出力されます。ゼロレイヤー、不明なアイテム、または self は "Invalid"
# になります。不明なゼロ以外の数値は、"0xNN" としてフォーマットされます。これは、serial、graphic、Zの高さではありません。

SUB Main()
    # id="backpack" — 現在のキャラクターのバックパックの serial。
    # エイリアス Backpack ではなく、正規名 Bpack がチェックされます。

    # id="backpack" — 現在のキャラクターのバックパックの serial。
    VAR layer = UO.GetLayer('backpack')
    IF layer = 'Bpack' THEN
        UO.Print('Player backpack layer')
    ELSE
        UO.Print('Layer: ' + layer)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- id="backpack" — 現在のキャラクターのバックパックの serial。
- エイリアス Backpack ではなく、正規名 Bpack がチェックされます。

### 装備不足に対処する

```vb
# 装備不足に対処する
#
# アイテムの実機レイヤーを読み込み、レイヤー名Basicに変換します。
#
# String は、"Rhand"、"Lhand"、"Hat"、"Bpack"、"Mount" などのレイヤーの名前です。レイヤー番号の最初の正規名が返されるため、Helmet は
# "Hat" として出力され、Backpack は "Bpack" として出力されます。ゼロレイヤー、不明なアイテム、または self は "Invalid"
# になります。不明なゼロ以外の数値は、"0xNN" としてフォーマットされます。これは、serial、graphic、Zの高さではありません。

SUB Main()
    # lastobject は有効な項目エイリアスである必要があります。
    # Invalid はゼロ層を意味します。これ自体は、アイテムが不足していることを証明するものではありません。バッグの中のアイテムも装備されていません。

    # lastobject は有効な項目エイリアスである必要があります。
    VAR layer = UO.GetLayer('lastobject')
    IF layer = 'Invalid' THEN
        UO.Print('No equipment layer')
    ELSE
        UO.Print('Equipment layer: ' + layer)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- lastobject は有効な項目エイリアスである必要があります。
- Invalid はゼロ層を意味します。これ自体は、アイテムが不足していることを証明するものではありません。バッグの中のアイテムも装備されていません。

---

[ru](API-UO-GetLayer) · [en](API-UO-GetLayer-en) · [uk](API-UO-GetLayer-uk) · [de](API-UO-GetLayer-de) · [fr](API-UO-GetLayer-fr) · [it](API-UO-GetLayer-it) · [es](API-UO-GetLayer-es) · [zh-tw](API-UO-GetLayer-zh-tw) · [ja](API-UO-GetLayer-ja) · [ko](API-UO-GetLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
