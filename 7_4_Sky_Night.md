# 7.スカイボックス

## 7-4.Sky Night

　Sky Hemisphereに星空が追加されたもの。  
デフォルト設定ではSky Hemisphereと異なり黒色になります。

[![7_3_SkyNight](images/7_3_SkyNight.png)](images/7_3_SkyNight.png)

※ 図は視野角45°、メインライトはオフにしています。

### Sky Nightフォルダ ファイル一覧

  「Main」タブは表示用、「EnvLightMap」タブはライティング用。

  | ファイル名           | 設定先タブ  | 説明 |
  | :------------------- | :---------: | :- |
  | README.jpg           | ――        | 使用例の画像
  | Sky with box.conf    | ――        | Sky Nightの初期設定ファイル<br>Sky with box.fxに取り込まれる<br>デフォルトではコントローラーを使う設定になっている<br>内容はSky Hemisphereのものと同じ
  | Sky with box.fx      | Main        | pmxを入れた時にデフォルトで設定される
  | Sky with box.pmx     | ――        | スカイボックスのモデル兼コントローラー
  | Sky with lighting.fx | EnvLightMap | ライティング用

### 使い方

  1. `Sky with box.pmx`をMMDに追加します。  
        「Main」タブには`Sky with box.fx`、「MaterialMap」には`Materials\material_skybox.fx`が割り当てられます。  
  2. MMDの「モデル描画順」で一番上に。  
            (これはスカイボックス共通の操作)
  3. `Sky with lighting.fx`を「EnvLightMap」に割り当てます。
  4. コントローラーで色等を調整します。

### コントローラの説明

#### 表情操作パネル 左上

  トップの色調整

  | 名称         | 機能 |
  | :----------- | :--- |
  | TopH+<br>TopS+<br>TopV+ | トップのH(色相)S(彩度)V(明度)の調整 |
  | TopExponent+<br>TopExponent-     | トップからミッドへの色のグラデーション幅を調整 |

#### 表情操作パネル 右上

  ミッドの色調整

  | 名称         | 機能 |
  | :----------- | :--- |
  | MediumH+<br>MediumS+<br>MediumV+ | ミッドのH(色相)S(彩度)V(明度)の調整 |

#### 表情操作パネル 左下  

  ボトムの色調整

  | 名称         | 機能 |
  | :----------- | :--- |
  | BottomH+<br>BottomS+<br>BottomV+ | ボトムのH(色相)S(彩度)V(明度)の調整 |
  | BottomExponent+<br>BottomExponent-           | ボトムからミッドへの色のグラデーション幅を調整 |

#### 表情操作パネル 右下  

  環境光

  | 名称         | 機能 |
  | :----------- | :--- |
  | EnvDiffLight+<br>EnvDiffLight-         | アルベドに対して影響を及ぼす光の強さ |
  | EnvSpecLight+<br>EnvSpecLight-         | スペキュラに対して影響を及ぼす光の強さ |
  | EnvSSSLight+<br>EnvSSSLight-           | サブサーフェスに対して影響を及ぼす光の強さ |
  | EnvRotateX<br>EnvRotateY<br>EnvRotateZ | スカイボックスの回転。 |

※ 効果は [7_2_Helipad_GoldenHour](7_2_Helipad_GoldenHour#表情操作パネル-右上) の同名モーフを参照のこと。

### Sky with box.confの説明

[Sky Hemisphere.conf](7_3_Sky_Hemisphere#sky-with-boxconfの説明)と同じ内容なので、そちらを参照してください。

-----

<small> Model : Hatsune Miku V4X Model by Digitrevx / 唄川町(うたがわまち) by シロ / モブ港ステージセット by Tansoku102cm </small>
