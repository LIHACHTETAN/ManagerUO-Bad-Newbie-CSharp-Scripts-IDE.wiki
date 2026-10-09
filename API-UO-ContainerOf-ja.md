# UO.ContainerOf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

項目の直接の親を読み取ります。

## 正確な構文

```text
UO.ContainerOf(name:Any) -> String
```

## パラメーター

- `name` — 特定のオブジェクトの Serial/ID: Integer、10 進数/hex 文字列、または確立されたエイリアス self、backpack、lasttarget、lastobject、または名前 AddObject。これはgraphic/typeではありません。

## 戻り値

コンテナ/キャラクター所有者の "0x40001234" - serial 形式の String。地上のアイテムの場合は、"0x00000000" または "0xFFFFFFFF" です。不明な名前/オブジェクト、または Mobile ～ "0x00000000" の場合。これは、コンテナーの graphic ではなく、アイテム自体の ID でもなく、ネストされたバッグのルート所有者でもありません。

## 動作

- ローカル項目のフィールド Container は、再帰的な走査やサーバーへのアクセスを行わずに読み取られます。 null の結果を解釈する前に、Exists を確認してください。 Ground は 2 つの有効な表現を使用します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ContainerOf

項目の直接の親を読み取ります。この段階で、`ContainerOf` が呼び出されます。ローカル項目のフィールド Container は、再帰的な走査やサーバーへのアクセスを行わずに読み取られます。 null の結果を解釈する前に、Exists を確認してください。 Ground は 2 つの有効な表現を使用します。

```csharp
public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ContainerOf`.

#### 2. ContainerOf

`ContainerOf` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ContainerOf`.

外部コマンドの結果: "0x40001234" - serial という形式のコンテナ/オーナー キャラクターの String。地上のアイテムの場合は、"0x00000000" または "0xFFFFFFFF" です。不明な名前/オブジェクト、または Mobile ～ "0x00000000" の場合。これは、コンテナーの graphic ではなく、アイテム自体の ID でもなく、ネストされたバッグのルート所有者でもありません。


## 使用例

### アイテムのコンテナを調べる

```vb
# アイテムのコンテナを調べる
#
# 項目の直接の親を読み取ります。
#
# コンテナ/キャラクター所有者の "0x40001234" - serial 形式の String。地上のアイテムの場合は、"0x00000000" または "0xFFFFFFFF"
# です。不明な名前/オブジェクト、または Mobile ～ "0x00000000" の場合。これは、コンテナーの graphic ではなく、アイテム自体の ID
# でもなく、ネストされたバッグのルート所有者でもありません。

SUB Main()
    # item - 見つかったスタックの serial。 type=0x0EED は、FindType によってのみ送信されます。
    # parent は、バックパックを含むキャラクターではなく、バックパック自体を示します。

    # item - 見つかったスタックの serial。 type=0x0EED は、FindType によってのみ送信されます。
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR parent = UO.ContainerOf(item)
        UO.Print(CStr(parent))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- item - 見つかったスタックの serial。 type=0x0EED は、FindType によってのみ送信されます。
- parent は、バックパックを含むキャラクターではなく、バックパック自体を示します。

### バックパックの持ち主を調べよう

```vb
# バックパックの持ち主を調べよう
#
# 項目の直接の親を読み取ります。
#
# コンテナ/キャラクター所有者の "0x40001234" - serial 形式の String。地上のアイテムの場合は、"0x00000000" または "0xFFFFFFFF"
# です。不明な名前/オブジェクト、または Mobile ～ "0x00000000" の場合。これは、コンテナーの graphic ではなく、アイテム自体の ID
# でもなく、ネストされたバッグのルート所有者でもありません。

SUB Main()
    # 議論の対象はバックパックそのものです。
    # 装備したバックパックの親は serial キャラクターになります。

    # 議論の対象はバックパックそのものです。
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) THEN
        UO.Print(CStr(UO.ContainerOf(bag)))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 議論の対象はバックパックそのものです。
- 装備したバックパックの親は serial キャラクターになります。

### 地面に落ちているアイテムを確認する

```vb
# 地面に落ちているアイテムを確認する
#
# 項目の直接の親を読み取ります。
#
# コンテナ/キャラクター所有者の "0x40001234" - serial 形式の String。地上のアイテムの場合は、"0x00000000" または "0xFFFFFFFF"
# です。不明な名前/オブジェクト、または Mobile ～ "0x00000000" の場合。これは、コンテナーの graphic ではなく、アイテム自体の ID
# でもなく、ネストされたバッグのルート所有者でもありません。

SUB Main()
    # GetContent("ground") は、コンテナの外に ID アイテムを与えます。
    # 土地の表現は両方とも有効です。 Exists のない 1 つの null 親だけでは、オブジェクトの位置を推測するには十分ではありません。

    # GetContent("ground") は、コンテナの外に ID アイテムを与えます。
    VAR items = UO.GetContent('ground')
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print(CStr(UO.ContainerOf(item)))
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- GetContent("ground") は、コンテナの外に ID アイテムを与えます。
- 土地の表現は両方とも有効です。 Exists のない 1 つの null 親だけでは、オブジェクトの位置を推測するには十分ではありません。

---

[ru](API-UO-ContainerOf) · [en](API-UO-ContainerOf-en) · [uk](API-UO-ContainerOf-uk) · [de](API-UO-ContainerOf-de) · [fr](API-UO-ContainerOf-fr) · [it](API-UO-ContainerOf-it) · [es](API-UO-ContainerOf-es) · [zh-tw](API-UO-ContainerOf-zh-tw) · [ja](API-UO-ContainerOf-ja) · [ko](API-UO-ContainerOf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
