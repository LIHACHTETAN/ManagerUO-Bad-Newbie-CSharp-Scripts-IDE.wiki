# UO.GetStaticArt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

インストールされているグラフィックス ファイル Ultima Online から 1 つの Graphic のイメージを取得し、それを BMP 形式でメモリに返します。ゲーム リソース、アイコン サイズの確認、ピクセル カラーの読み取り、アイテムのカラー バージョンの比較に役立ちます。コマンド自体は、ウィンドウを開いたり、ファイルを保存したり、ワールド内のアイテムを検索したりしません。

## 正確な構文

```text
UO.GetStaticArt(ObjType:Any, Hue:Any) -> Any
```

## パラメーター

- `ObjType` — セクション static art の必須 Graphic/type: 整数 0..65535、同じ番号または保存された名前 AddType を持つ文字列。たとえば、0x0EED は金の積み重ねのアートです。これはアイテムの serial ではなく、map/tile 座標でも、ボディのアニメーション番号でもありません。ロードされたアイテムのアートを取得するには、UO.GetType(item) を渡します。ここで、item はその serial です。数値 type が範囲外の場合、空の配列が取得されます。不明な文字列名は変換エラーを引き起こします。
- `Hue` — 必須の整数カラー値: 0 — アートの元の色。正の値はクライアント ファイルの hue です。結果 UO.GetColor(item) を含む数値文字列を使用できます。値は 0..65535 の範囲に制限されます。負の場合は 0 に、大きすぎる場合は 65535 になります。ここで、-1 は色を意味しません。 PartialHue のフラッグ アートでは部分的なカラーリングが使用されています。他の人にとっては - 完了です。特定の hue の結果は、ロードされたカラー テーブルによって異なります。

## 戻り値

Array は 1 次元配列 Integer で、各要素 0..255 は、ヘッダーから始まる完全な BMP ファイルの 1 バイトを表します。 0 によるインデックス作成。これは、Boolean、ID、パス、Bitmap オブジェクト、RGB カラー配列ではありません。空の配列は、type という数値が無効であるか、アートが欠落しているか、必要なゲーム ファイルがロードされていないことを意味します。タイトルを読む前に GetArrayLength を確認してください。空の配列は数値 0 と等しくありません。

## 動作

- 正確に 2 つの引数が必要です。読み取りは、サーバーへのリクエストを行わずに、クライアントのローカル リソースから実行されます。世界にオブジェクトが存在する必要はありません。 mobile の場合、GetType の数字は body を意味します。ここでは、同じ番号が別のリソース セクションに対応しており、キャラクター アニメーションのイメージは提供されません。
- 結果の形式: 非圧縮 24-bit BMP。バイト [0]=66 および [1]=77 - BM; [2..5] - ファイル全体のサイズ。 [10..13] - ピクセルの始まり、現在は 54。 [14..17] - DIB ヘッダーのサイズ (現在は 40)。 [18..21] - 幅; [22..25] - 正の高さ。 [26..27] - 1 飛行機; [28..29] - 24 ビット。マルチバイト数値は little ～ endian と書かれます。
- 各ピクセルは、B、G、R の順で 3 バイトを占めます。行は下から上に進み、4 の倍数までゼロ バイトが埋め込まれます。文字列の長さ = Int((width * 3 + 3) / 4) * 4。左上隅からの座標 x、y の場合、オフセット = 54 + (height - 1 - y) * stride + x * 3。アクセスする前に配列の境界とサイズを確認してください。
- 元のアートの透明度は保持されません。ここでは、BMP には alpha が含まれません。透明な背景が黒くなり、元の黒ピクセルと区別できなくなります。スクリーンショット、ゲーム ウィンドウのスケーリング、ライト、可視範囲、オブジェクトの座標は関係ありません。
- 呼び出しごとに、画像配列が生成されます。アートが何度も必要な場合は、結果を変数に保存し、再度処理します。ループ内のすべてのピクセルに対して読み込み/色付けを呼び出さないでください。同じパラメータと変更されていないファイルでは、同じ結果が得られます。特に PartialHue の場合、異なる hue はすべてのピクセルを変更する必要はありません。
- 実際の .bmp では、テキスト エンコードを行わずに正確なバイトのバイナリ出力が必要です。通常の File.WriteLine または JsonSave では、BMP は作成されません。以下の例では、メモリ内の配列を処理しますが、存在しない File.WriteBytes の存在を保証するものではありません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ObjType～ResolveType、Hueを数値変換します。 bridge.GetStaticArt を呼び出します。

各 byte の結果は、BASIC Array 内の Integer に変わります。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticArt

ゲーム ストリームでは、type とリソースの読み込みをチェックします。パーティション オフセット static art を追加し、ArtInfo を読み取ります。

ピクセルがない場合は、空の int[] を返します。 BMP ヘッダーには正の width/height が使用されます。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

#### 3. GetStaticArt

54 バイトのフォームヘッダー。 hue を制限し、PartialHue を考慮します。逆の順序で行を調べ、整列して BGR を書き込みます。

完全な 24-bit BMP を int[] として返します。ピクセルの透明度は出力形式に転送されません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

これは、リソースのバイト配列へのローカル変換です。ウィンドウの表示もディスクへの保存もコマンドの一部ではありません。


## 使用例

### 自分で加工する前にアイコンのサイズを確認してください

```vb
FUNCTION ArtSizeField(bytes, offset)
    # Little-endian DWORD;チェックされたヘッダーに対してのみ呼び出します。
    RETURN bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216
END FUNCTION

SUB Main()
    # 0x0EED - Graphic ゴールド; 0 - オリジナルカラー。
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    IF GetArrayLength(bmp) < 54 THEN
        UO.Print("Gold art is unavailable")
        RETURN
    END IF
    VAR width = ArtSizeField(bmp, 18)
    VAR height = ArtSizeField(bmp, 22)
    # たとえば、グリッドは最大 64x64 の画像を収容できるように設計されています。
    IF width > 64 OR height > 64 THEN
        UO.Print("Use a larger cell for this icon")
        RETURN
    END IF
    UO.Print("Icon fits: " + CStr(width) + " x " + CStr(height))
END SUB
```

**パラメーターと実行の説明:**

- ObjType=0x0EED はリソースを選択し、Hue=0 は元の色を残します。配列は、オフセット 18 および 22 を読み取る前にチェックされます。 64 は、コマンドの制限ではなく、例自体の制限です。
- ArtSizeField はユーザー関数 BASIC であり、コマンド UO ではありません。重み 1、256、65536、16777216 を持つ 4 バイトを追加します。このスクリプトは、セルのサイズを選択するのに役立ちます。ガンプは自動的に作成されません。

### 反転された行 BMP を考慮して RGB ピクセルを計算します

```vb
FUNCTION ArtPixelRGB(bmp, x, y)
    IF GetArrayLength(bmp) < 54 THEN
        RETURN -1
    END IF
    VAR width = bmp[18] + bmp[19]*256 + bmp[20]*65536 + bmp[21]*16777216
    VAR height = bmp[22] + bmp[23]*256 + bmp[24]*65536 + bmp[25]*16777216
    IF x < 0 OR y < 0 OR x >= width OR y >= height THEN
        RETURN -1
    END IF
    # Int は切り捨てます。行は 4 バイトの倍数に埋め込まれます。
    VAR stride = Int((width * 3 + 3) / 4) * 4
    VAR offset = 54 + (height - 1 - y) * stride + x * 3
    IF offset + 2 >= GetArrayLength(bmp) THEN
        RETURN -1
    END IF
    # BMP では、順序は BGR で、関数の結果は数値 0xRRGGBB になります。
    RETURN bmp[offset+2]*65536 + bmp[offset+1]*256 + bmp[offset]
END FUNCTION

SUB Main()
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    VAR rgb = ArtPixelRGB(bmp, 0, 0)
    IF rgb < 0 THEN
        UO.Print("No pixel at this position")
        RETURN
    END IF
    IF rgb = 0 THEN
        UO.Print("Black pixel: may also be the original transparent background")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- GetStaticArt 返品 BMP; ArtPixelRGB は、この形式の別の関数例です。 x=0,y=0 世界座標ではなく、画像の左上のピクセルを意味します。交換 height-1-y 下から上への行順序のため必須です。
- この関数は、RGB Integer 0..16777215 を返し、-1 をピクセルの不在のインジケーターとしてのみ使用します。黒の 0 は有効な色ですが、False ではなく、エラーではありません。したがって、IF rgb < 0 のチェックは、IF rgb = 0 から分離されます。

### 同じアートのオリジナルとペイントされたバージョンを比較します

```vb
SUB Main()
    # ループ内ではなく、2 つの配列を 1 回ロードします。
    VAR original = UO.GetStaticArt(0x1F03, 0)
    VAR colored = UO.GetStaticArt(0x1F03, 0x0044)
    VAR size = GetArrayLength(original)
    IF size < 54 OR size <> GetArrayLength(colored) THEN
        UO.Print("Cannot compare these art resources")
        RETURN
    END IF
    VAR changed = 0
    # タイトルは省略します。画像データを比較します。
    FOR offset = 54 TO size - 1
        IF original[offset] <> colored[offset] THEN
            changed = changed + 1
        END IF
    NEXT
    IF changed = 0 THEN
        UO.Print("This hue did not change the exported bytes")
    ELSE
        UO.Print("Changed color bytes: " + CStr(changed))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0x1F03 - Graphic ローブ; 0 および 0x0044 - オリジナルおよび選択された hue。同じGraphicであれば同じ寸法になります。結果が空の場合、比較は開始されません。
- changed は、オブジェクトやピクセル数ではなく、カラー チャネルのさまざまなバイトをカウントします。 1 つのピクセルは最大 3 バイトまで変更できます。 PartialHue、カラーテーブルと元の色は、画像の一部または全体が同じままになる場合があります。これはチームのミスの証拠ではありません。

---

[ru](API-UO-GetStaticArt) · [en](API-UO-GetStaticArt-en) · [uk](API-UO-GetStaticArt-uk) · [de](API-UO-GetStaticArt-de) · [fr](API-UO-GetStaticArt-fr) · [it](API-UO-GetStaticArt-it) · [es](API-UO-GetStaticArt-es) · [zh-tw](API-UO-GetStaticArt-zh-tw) · [ja](API-UO-GetStaticArt-ja) · [ko](API-UO-GetStaticArt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
