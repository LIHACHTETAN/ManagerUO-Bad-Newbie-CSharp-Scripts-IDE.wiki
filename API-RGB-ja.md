# RGB

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

3 つのカラー コンポーネントを互換性のある全体の TColor にパッケージ化します。

## 正確な構文

```text
RGB(red:Integer, green:Integer, blue:Integer) -> Integer
```

## パラメーター

- `red` — 赤色のコンポーネント 0..255;範囲外に出ることは制限されています。
- `green` — 緑色のコンポーネント 0..255;範囲外に出ることは制限されています。
- `blue` — 青色のコンポーネント 0..255;範囲外に出ることは制限されています。

## 戻り値

Integer — red | green<<8 | blue<<16、つまり 0x00BBGGRR。これはパレット インデックス UO hue ではありません。パレットを待機しているコマンドには、hue の代わりにこれを渡さないでください。

## 動作

- ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。
- 線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. BasicRgb

3 つのカラーコンポーネントを互換性のある全体にパッケージ化します。 TColor。ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

```csharp
private static int BasicRgb(int red, int green, int blue)
            => Math.Max(0, Math.Min(255, red))
                | (Math.Max(0, Math.Min(255, green)) << 8)
                | (Math.Max(0, Math.Min(255, blue)) << 16);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `BasicRgb`.

外部コマンドの結果: Integer - red | green<<8 | blue<<16、つまり 0x00BBGGRR。これはパレット インデックス UO hue ではありません。パレットを待機しているコマンドには、hue の代わりにこれを渡さないでください。


## 使用例

### レッドカードの人物

```vb
# レッドカードの人物
#
# 3 つのカラー コンポーネントを互換性のある全体の TColor にパッケージ化します。
#
# Integer — red | green<<8 | blue<<16、つまり 0x00BBGGRR。これはパレット インデックス UO hue
# ではありません。パレットを待機しているコマンドには、hue の代わりにこれを渡さないでください。

SUB Main()
    # red=255、green=0、blue=0。赤は下位バイトに格納されます。
    # 期待される結果: 255。 result は式の結果を保存します。 Print のみ表示されます。

    # red=255、green=0、blue=0。赤は下位バイトに格納されます。
    VAR result = RGB(255,0,0)
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- red=255、green=0、blue=0。赤は下位バイトに格納されます。
- 期待される結果: 255。 result は式の結果を保存します。 Print のみ表示されます。

### hexの青

```vb
# hexの青
#
# 3 つのカラー コンポーネントを互換性のある全体の TColor にパッケージ化します。
#
# Integer — red | green<<8 | blue<<16、つまり 0x00BBGGRR。これはパレット インデックス UO hue
# ではありません。パレットを待機しているコマンドには、hue の代わりにこれを渡さないでください。

SUB Main()
    # 青は 3 つの色のバイトのうちの最上位にあります。
    # 予期される結果: 文字列 FF0000。 result は式の結果を保存します。 Print のみ表示されます。

    # 青は 3 つの色のバイトのうちの最上位にあります。
    VAR result = Hex(RGB(0,0,255))
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- 青は 3 つの色のバイトのうちの最上位にあります。
- 予期される結果: 文字列 FF0000。 result は式の結果を保存します。 Print のみ表示されます。

### 無効なコンポーネントを制限する

```vb
# 無効なコンポーネントを制限する
#
# 3 つのカラー コンポーネントを互換性のある全体の TColor にパッケージ化します。
#
# Integer — red | green<<8 | blue<<16、つまり 0x00BBGGRR。これはパレット インデックス UO hue
# ではありません。パレットを待機しているコマンドには、hue の代わりにこれを渡さないでください。

SUB Main()
    # 赤は255、緑は0、青は0のままです。
    # 期待される結果: 255。 result は式の結果を保存します。 Print のみ表示されます。

    # 赤は255、緑は0、青は0のままです。
    VAR result = RGB(300,-10,0)
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- 赤は255、緑は0、青は0のままです。
- 期待される結果: 255。 result は式の結果を保存します。 Print のみ表示されます。

---

[ru](API-RGB) · [en](API-RGB-en) · [uk](API-RGB-uk) · [de](API-RGB-de) · [fr](API-RGB-fr) · [it](API-RGB-it) · [es](API-RGB-es) · [zh-tw](API-RGB-zh-tw) · [ja](API-RGB-ja) · [ko](API-RGB-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
