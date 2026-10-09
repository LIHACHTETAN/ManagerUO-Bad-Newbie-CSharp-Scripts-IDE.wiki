# UO.ClickOnObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

GameActions.SingleClick 経由でオブジェクト上のシングルクリックを送信します。

## 正確な構文

```text
UO.ClickOnObject(ObjID:Any) -> Unit
```

## パラメーター

- `ObjID` — Serial オブジェクトまたはサポートされている名前 self/backpack/lasttarget/保存されたオブジェクト。 runtime では、数値文字列と 0x 文字列が許可されます。

## 戻り値

Unit - 戻り値はありません。

## 動作

- Click は、ObjectChecked を介してリンクを解決します。 ClickOnObject は、最初に serial に Arg を使用し、Click(int) を呼び出します。これはアイテムの署名/情報のリクエストであり、DoubleClick またはアイテムの使用ではありません。サーバーの応答は非同期で届きます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

GameActions.SingleClick 経由でオブジェクトに対するシングルクリックを送信します。 Click は、ObjectChecked を介してリンクを解決します。 ClickOnObject は、まず serial に対して Arg を使用し、Click(int) を呼び出します。これはアイテムの署名/情報のリクエストであり、DoubleClick またはアイテムの使用ではありません。サーバーの応答は非同期で届きます。

```csharp
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. Click

`Click` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Click`.

#### 3. Click

`Click` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Click` が呼び出されます。

```csharp
public void Click(int id) => bridge.Click(id);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Click`.

#### 4. Click

`Click` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void Click(int id) => Invoke(() => GameActions.SingleClick(_world, (uint)id));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Click`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 文字をクリックしてください

```vb
# 文字をクリックしてください
#
# GameActions.SingleClick 経由でオブジェクト上のシングルクリックを送信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # シングルクリックが self に送信されます。

    # シングルクリックが self に送信されます。
    UO.ClickOnObject('self')
END SUB
```

**パラメーターと実行の説明:**

- シングルクリックが self に送信されます。

### 最後のターゲットをクリックします

```vb
# 最後のターゲットをクリックします
#
# GameActions.SingleClick 経由でオブジェクト上のシングルクリックを送信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 送信する前に、ターゲットがローカルに存在するかどうかがチェックされます。

    # 送信する前に、ターゲットがローカルに存在するかどうかがチェックされます。
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClickOnObject(target)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 送信する前に、ターゲットがローカルに存在するかどうかがチェックされます。

### バックパックをクリックしてください

```vb
# バックパックをクリックしてください
#
# GameActions.SingleClick 経由でオブジェクト上のシングルクリックを送信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # バックパックをシングルクリックしても、ダブルクリックのように開きません。

    # バックパックをシングルクリックしても、ダブルクリックのように開きません。
    VAR bag = UO.Backpack()
    IF bag <> 0 THEN
        UO.ClickOnObject(bag)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- バックパックをシングルクリックしても、ダブルクリックのように開きません。

---

[ru](API-UO-ClickOnObject) · [en](API-UO-ClickOnObject-en) · [uk](API-UO-ClickOnObject-uk) · [de](API-UO-ClickOnObject-de) · [fr](API-UO-ClickOnObject-fr) · [it](API-UO-ClickOnObject-it) · [es](API-UO-ClickOnObject-es) · [zh-tw](API-UO-ClickOnObject-zh-tw) · [ja](API-UO-ClickOnObject-ja) · [ko](API-UO-ClickOnObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
