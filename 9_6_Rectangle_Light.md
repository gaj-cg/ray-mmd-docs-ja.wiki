# 9.ライト

## 9-6.Rectangle Light

Rectangle Lightは、ディスプレイ、スクリーン、携帯電話などをシミュレートするために、平面から一定の範囲に向かって照射されます。  

Rectangle Lightには割り当てるfxファイルにより、通常の平面ライト、APMGやGIFファイルでアニメーションを表示させるライト、スクリーンキャプチャを表示するライト(LED)があります。

| ライト           | 影<br>あり | 影<br>なし | スペキュラ<br>あり | スペキュラ<br>なし | GIF | LED | IBL | フォグ |
| :------------------- | :- | :- | :- | :- | :- | :- | :- | :- |
| RectangleLight / LED  | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ― | ― |

* サンプル画像
    | Rectangle Light | LED Light （スクリーンキャプチャを光源にしている） | アニメーションGifを光源にしたもの |
    | :- | :- | :- |
    | [![9_6_RectangleLight_v152](images/9_6_RectangleLight_v152.png)](images/9_6_RectangleLight_v152.png) | [![9_6_LEDLight_v152](images/9_6_LEDLight_v152.png)](images/9_6_LEDLight_v152.png) | [![9_6_GifLight_v152](images/9_6_GifLight_v152.png)](images/9_6_GifLight_v152.png) |

    ※画像はクリックで拡大表示できます。

### Rectangle Light ファイル一覧

* Lighting フォルダ
    名前違いの２種類のpmxファイルが用意されています。（モーフの内容は同じ）  
    名前が違うのは`LightMap`タブにデフォルトで割り当てるエフェクトファイルが異なるため。  
    LEDの方は`Extension`フォルダにある`DummyScreen`を経由してスクリーンキャプチャした画像を使用するfxを割り当てます。

    | ファイル名     |     |
    | :------------- | :-- |
    | RectangleLight.pmx | Rectangle Light のモデル兼コントローラー |
    | LED.pmx | Rectangle Light のモデル兼コントローラー |

* Lighting/RectangleLight フォルダ

    | ファイル名                | 設定先タブ | 説明 |
    | :------------------------ | :--------: | :--- |
    | rectangle_lighting.fxsub  | ――       | rectangle_lighting用のfxから読み込まれるfx |
    | rectangle_shadow.fx       | ShadowMap | シャドウ有りの`rectangle_lighting_with_shadow_*.fx`を`RectangleLight.pmx / LED.pmx`の`LightMap`タブに割り当てた時に追加される`ShadowMap`タブ用で、RectangleLightによって生成される影を作るためのパラメータが記載されている。<br>RectangleLight用の`ShadowMap`タブのDescription(説明)は「Shadow Rendering for RectangleLight」。<br>このfxはモデルやステージなどに自動的に割り当てられ、特にユーザーが割り当てる事は無い。 |
    | rectangle_shadow.fxsub    | ――       | rectangle_shadow.fxから読み込まれるfx |

* Lighting/RectangleLight/Default フォルダ

    ※RectangleLightには専用のフォグ用のfxファイルは有りません。

    | ファイル名                                  | 設定先タブ | 説明 |
    | :------------------------------------------ | :--------: | :--- |
    | rectangle_lighting.fx                       | LightMap  | 影なし（デフォルト） |
    | rectangle_lighting_with_shadow_low.fx       | LightMap  | 影あり・精度低 |
    | rectangle_lighting_with_shadow_medium.fx    | LightMap  | 影あり・精度中 |
    | rectangle_lighting_with_shadow_high.fx      | LightMap  | 影あり・精度高 |
    | rectangle_lighting_with_shadow_very_high.fx | LightMap  | 影あり・精度最高 |

* Lighting/RectangleLight/Default Ambient フォルダ

    スペキュラ無しのfxファイル。

    | ファイル名                                  | 設定先タブ | 説明 |
    | :------------------------------------------ | :--------: | :--- |
    | rectangle_lighting.fx                       | LightMap  | 影なし |
    | rectangle_lighting_with_shadow_low.fx       | LightMap  | 影あり・精度低 |
    | rectangle_lighting_with_shadow_medium.fx    | LightMap  | 影あり・精度中 |
    | rectangle_lighting_with_shadow_high.fx      | LightMap  | 影あり・精度高 |
    | rectangle_lighting_with_shadow_very_high.fx | LightMap  | 影あり・精度最高 |

* Lighting/RectangleLight/Default GIF フォルダ

    アニメーションGif用のfxファイル。  
    デフォルトで`texture\rance.gif`が設定されています。

    | ファイル名                                  | 設定先タブ | 説明 |
    | :------------------------------------------ | :--------: | :--- |
    | rectangle_lighting.fx                       | LightMap  | 影なし |
    | rectangle_lighting_with_shadow_low.fx       | LightMap  | 影あり・精度低 |
    | rectangle_lighting_with_shadow_medium.fx    | LightMap  | 影あり・精度中 |
    | rectangle_lighting_with_shadow_high.fx      | LightMap  | 影あり・精度高 |
    | rectangle_lighting_with_shadow_very_high.fx | LightMap  | 影あり・精度最高 |

* Lighting/RectangleLight/Default GIF/texture フォルダ

    | ファイル名                                  | 設定先タブ | 説明 |
    | :------------------------------------------ | :--------: | :--- |
    | rance.gif                                   | ――        | アニメーションGifファイル |

* Lighting/RectangleLight/Default LED フォルダ

    `LED.pmx`を読み込んだときにデフォルトで使われるfxファイル。

    | ファイル名                                  | 設定先タブ | 説明 |
    | :------------------------------------------ | :--------: | :--- |
    | rectangle_lighting.fx                       | LightMap  | 影なし（デフォルト） |
    | rectangle_lighting_with_shadow_low.fx       | LightMap  | 影あり・精度低 |
    | rectangle_lighting_with_shadow_medium.fx    | LightMap  | 影あり・精度中 |
    | rectangle_lighting_with_shadow_high.fx      | LightMap  | 影あり・精度高 |
    | rectangle_lighting_with_shadow_very_high.fx | LightMap  | 影あり・精度最高 |

### Rectangle Light 使い方

Rectangle Light / LED Light / アニメーションGif Light それぞれを使い方を下記に示します。

* Rectangle Light

    長方形の平面ライト。

    1. ライトモデルの追加  
    `RectangleLight.pmx`をMMDに追加します。  
    「位置」ボーン、「位置2」ボーンでライトの位置、回転で向きを調整します。  
    「位置」ボーンは「DirectionIK」ボーンの位置に影響を与えますが、「位置2」ボーンは影響を与えません。  
    「DirectionIK」IKボーンはその位置でライトの方向を決めるIKボーンです。

    2. ライト用fxファイルの割当  
    スペキュラ有りと無しのfxファイルがあります。用途に合わせて選択してください。

        * スペキュラ有りの場合  
        `Lighting/RectangleLight/Default` フォルダ内の fxファイルを `LightMap` タブの`RectangleLight.pmx`に割り当てます。  

        * スペキュラ無しの場合
        `Lighting/RectangleLight/Default Ambient` フォルダ内の fxファイルを `LightMap` タブの`RectangleLight.pmx`に割り当てます。  

    3. モーフの設定  
    必要に応じて`RectangleLight.pmx`のモーフを設定します。  
    最低限R+,G+,B+を調整しないと効果を確認出来ないでしょう。

    ※ `RectangleLight.pmx`そのものを表示させたくない場合は、`LightMap`以外のタブで`RectangleLight.pmx`のチェックをオフにします。  

* LED Light

    MMDのスクリーンキャプチャやAVIをを光源にするライト。

    1. ダミースクリーンの追加  
    `Extension\DummyScreen\DummyScreen.x`をMMDに追加します。

    2. ライトモデルの追加  
    `LED.pmx`をMMDに追加します。  
    「位置」ボーン、「位置2」ボーンでライトの位置、回転で向きを調整します。  
    「位置」ボーンは「DirectionIK」ボーンの位置に影響を与えますが、「位置2」ボーンは影響を与えません。  
    「DirectionIK」IKボーンはその位置でライトの方向を決めるIKボーンです。

    3. ライト用fxファイルの割当  
    `Lighting/RectangleLight/Default LED` フォルダ内の fxファイルを `LightMap` タブの`RectangleLight.pmx`に割り当てます。  

    4. MMDの背景設定を行う  
    MMDの「背景」メニューで「スクリーンキャプチャON」のモード１～モード３のいずれかを選択する。  
    モード１、２はスクリーンキャプチャ。モード３はAVIの表示。  
    モード３を選択した場合、「背景AVIファイルの読み込み」が必要です。  

    5. main.fxの割当
    `main`タブで`LED.pmx`に`main\main.fx`を割り当てます。

    6. モーフの設定  
    必要に応じて`LED.pmx`のモーフを設定します。  
    最低限R+,G+,B+を調整しないと効果を確認出来ないでしょう。

    ※ `LED.pmx`そのものを表示させたくない場合は、`LightMap`以外のタブで`LED.pmx`のチェックをオフにします。  

* アニメーションGif Light

    アニメーションGIFやAPNGファイルを光源にするライト。

    1. ライトモデルの追加  
    `RectangleLight.pmx`をMMDに追加します。  
    「位置」ボーン、「位置2」ボーンでライトの位置、回転で向きを調整します。  
    「位置」ボーンは「DirectionIK」ボーンの位置に影響を与えますが、「位置2」ボーンは影響を与えません。  
    「DirectionIK」IKボーンはその位置でライトの方向を決めるIKボーンです。

    2. ライト用fxファイルの割当  
    `Lighting/RectangleLight/Default GIF` フォルダ内の fxファイルを `LightMap` タブの`RectangleLight.pmx`に割り当てます。  

    3. モーフの設定  
    必要に応じて`RectangleLight.pmx`のモーフを設定します。  
    最低限R+,G+,B+を調整しないと効果を確認出来ないでしょう。

        ※ `RectangleLight.pmx`そのものを表示させたくない場合は、`LightMap`以外のタブで`RectangleLight.pmx`のチェックをオフにします。  

    4. ライトのマテリアル設定  
    ライトそのものにアニメーションGifが表示されていないので、ライトに割り当てるマテリアルを作成する必要があります。  
    使われているアニメーションGifは`Lighting/RectangleLight/Default GIF/texture/rance.gif`なので、パスの指定が面倒な場合はマテリアルファイルと同じフォルダにコピーするのが良いでしょう。

        1. `Materials\Emissive\material_lighting.fx`をコピーして名前を変更します。  

        2. EMISSIVEの設定で以下の部分を書き換えます。  

            ```HLSL
                #define EMISSIVE_MAP_FROM 2
                #define EMISSIVE_MAP_FILE "rance.gif"
            ```

        3. 作成したマテリアルを`Material`タブの`RectangleLight.pmx`に割り当てます。

    5. main.fxの割当
    `main`タブで`RectangleLight.pmx`に`main\main.fx`を割り当てます。

    6. モーフの設定  
    必要に応じて`RectangleLight.pmx`のモーフを設定します。  
    最低限R+,G+,B+を調整しないと効果を確認出来ないでしょう。

    ※ `RectangleLight.pmx`そのものを表示させたくない場合は、`LightMap`以外のタブで`RectangleLight.pmx`のチェックをオフにします。  

### Rectangle Light コントローラの説明  

* 表情操作パネル 左上

    | 表示名 | 機能 |
    | :- | :- |
    | R+ | ライトの明るさ（Red）を調整します。 |

* 表情操作パネル 右上

    | 表示名 | 機能 |
    | :- | :- |
    | G+ | ライトの明るさ（Green）を調整します。 |

* 表情操作パネル 左下

    | 表示名 | 機能 |
    | :- | :- |
    | B+ | ライトの明るさ（Blue）を調整します。 |

* 表情操作パネル 右下

    | 表示名 | 機能 |
    | :- | :- |
    | Width+ / Height+ | 光源の大きさ。 |
    | Range+ / Range- | 「光源位置」から光の届く範囲 |
    | Intensity+ /Intensity- | ライトの強度を調整します。 |
    | AttenuationBulb+ / AttenuationBulb- | 光の減衰量を調整します。(動作してない気がする) |
    | Blink | ライトの点滅を調整します。0で点滅無し、大きくなるほど早く点滅します。 |
    | Hardness | 光があたっている所とあたっていない所の境界部分のぼかし具合の調整。値を大きくすると境界がくっきりします。<br>影ありのfxを`LightMap`タブに設定した場合に有効。 |

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / pose : 初音ミクホームポジション by Rick </small>
