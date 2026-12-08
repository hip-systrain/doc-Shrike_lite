<!--
  手順書テンプレート(全ボード共通)
  - このファイルをコピーして、ボードごとのフォルダに保存してから書き始める。
  - 章の番号と名前は変えない。該当しない章は消さずに「本ボードでは作成しない(理由:〜)」と書く。
  - ボード独自の内容は、第9章以降に追加章として書く。
  - このコメントはプレビューには表示されない。消さずに残してよい。
-->

# 【ボード名】開発手順書

| 項目 | 内容 |
|---|---|
| 対象ボード | |
| 開発言語 | |
| IDE・ツール | (名称とバージョン) |
| SDK・ライブラリ | (名称とバージョン) |
| 開発PCのOS | (例:Windows 11 24H2) |
| 最終検証日 | (yyyy/mm/dd) |

## 改版履歴

| 版 | 日付 | 担当者 | 内容 |
|---|---|---|---|
| 0.1 | (yyyy/mm/dd) | | 新規作成 |

---

## 0. 概要

### 0.1 この手順書でできること
<!-- 読者がこの手順書を最後まで進めると何ができるようになるかを書く -->

### 0.2 必要な機材

| 品名 | 数量 | 備考 |
|---|---|---|
| | | |

### 0.3 前提知識・事前準備
<!-- 既存の Git/GitHub 運用・Redmine 運用を参考に、前提とする知識と準備を書く -->

---

## 1. 開発環境構築

### 1.1 ツールのインストール
### 1.2 ドライバのインストール
### 1.3 インストールできたことの確認

## 2. シリアルターミナルの使い方

### 2.1 使用するツールと接続方法
### 2.2 通信設定(ポート、ボーレートなど)
### 2.3 動作確認

## 3. プロジェクト作成

### 3.1 新規プロジェクトの作成
### 3.2 プロジェクトの構成(フォルダ・ファイルの役割)

## 4. コーディング・ビルド・書込み(RTOSなし)

<!-- 各題材の節は「作るもの → 配線 → プログラム → ビルドと書込み → 動作確認」の順で書く -->

### 4.1 題材1:LED点滅
### 4.2 題材2:ボタン入力
### 4.3 題材3:UART出力
### 4.4 題材4:タイマ割込み

## 5. コーディング・ビルド・書込み(FreeRTOS)

### 5.1 FreeRTOSの導入・設定
### 5.2 題材5:複数タスク
### 5.3 題材6:タスク間通信

## 6. デバッグ

### 6.1 デバッガの接続(配線図・写真)
### 6.2 デバッグの開始
### 6.3 ブレークポイント・ステップ実行
### 6.4 変数・メモリ・レジスタの確認

## 7. トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| | | |

## 8. 参考資料

- 

## 9. FPGAの開発環境とプロジェクト作成
本章では、 Shrike-lite に内蔵されている FPGA に関する基礎知識や FPGA の開発環境の構築手順、Shrike-lite のピン割り当てについて説明する。

### 9.1 FPGAの基礎
本節では、FPGA の基本的な仕組みや内部構造、Shrike-lite に搭載されている FPGA の仕様について説明する。
また、後述する回路設計やシミュレーションの手順を理解するために必要な LUT 、フリップフロップ、クロックなどの基本的な構成要素について説明する。
#### 9.1.1 概要
FPGA (Field Programmable Gate Array) はユーザーが目的に応じて内部の論理回路を自由に設計・変更できる半導体デバイスである。一般的な CPU やマイコンは製造時点で内部の回路構成や機能が決まっている。しかし FPGA はユーザーが設計した論理回路を書きこむことで、用途に合わせた専用のハードウェアを構成できる。  

#### 9.1.2 特徴
FPGA の主な特徴を次に示す。
- 用途に合わせて論理回路を構成できる
- 並列処理能力に長けており複数の回路を同時に動作させられる
- 回路構成を編集することで機能を変更できる
- Verilog や VHDL などのハードウェア記述言語を用いて開発する

#### 9.1.3 内部構造  
FPGA の内部には、論理回路を構成するためのロジックブロックや、それらを接続する配線、外部との信号のやり取りを行う入出力ブロックなどが配置されている。  
下図は FPGA の基本的な内部構造を簡略化したものである。外部から入力された信号をロジックブロックで処理し、その結果を出力するまでの流れを示している。  
![FPGA内部構造](../images/S2_FPGA内部構造.png)  
- 配線  
ロジックブロックやその他の回路を接続して必要な信号をやり取りできるようにする。FPGA 内部の配線を変更することで、目的に応じた回路を構成できる。  
- 入出力ブロック( I/O Block )  
外部のセンサーや LED などと信号をやり取りする窓口。
- ロジックブロック  
FPGA 内部で回路を構成するための基本単位。ロジックブロックの内部には LUT やフリップフロップが含まれており、これらを組み合わせることで多様な論理回路を実現できる。  
    - LUT (ルックアップテーブル)  
    **入力された信号の組み合わせに応じて、予め設定された 1 ビットの値を出力する「真理値表」のような小さな回路。**  
    例えば２つの入力信号 A , B がある場合、それぞれの値が 0 か 1 かで 4 通りの組み合わせ (00, 01, 10, 11) になる。LUT は計 4 通りの入力の組み合わせに対してそれぞれの出力を設定することができる。その真理値表が下記の表だった場合、 LUT は「 A と B の値が異なる時に出力する値が 1 になる」排他的論理和 (XOR) を出力する関数を実現する。  

        | 入力A | 入力B | 出力 |
        |---|---|---|
        | 0 | 0 | 0 |
        | 0 | 1 | 1 |
        | 1 | 0 | 1 |
        | 1 | 1 | 0 |

        このような組み合わせを予め設定することで、LUT は FPGA の柔軟かつ高速な並列処理を支えている。  
    - フリップフロップ  
    1ビットのデジタル信号を記憶できる回路。これにより、回路の中で「状態」の保存が可能になり、一定周期で送られる信号(クロック信号)に同期してデータを保持したり更新することができる。  
    Shrike-lite の FPGA には 1120 個の D フリップフロップが搭載されている。  
        - D フリップフロップ  
        1つの入力信号「 D 」を持つ。クロック信号が0から1に変化したタイミングで「 D 」を出力に反映する。  
            - D = 1：クロックの立ち上がり（または立ち下がり）で出力が「1」になる  
            - D = 0：クロックの立ち上がり（または立ち下がり）で出力が「0」になる  

        Dフリップフロップのタイミングチャートの例を以下に記載する。  
        ![フリップフロップ＆クロック](../images/S2_フリップフロップとクロック.png)

- クロック(クロック信号)  
**回路全体のタイミングを揃えるための周期的な信号。** 一般的には「0」と「1」を繰り返す矩形波として表現される。  
Shrike-lite の FPGA(SLG47910) には 50MHz の発振器が内蔵されている。  
フリップフロップはクロックの立ち上がりエッジでのみ動作し、そのタイミングで入力値を取り込んで出力に反映する。一方、立ち上がりエッジ以外のタイミングでは、入力値が変化しても出力値は変化しない。  
このように、クロックを基準とすることで、 FPGA 内部の回路を一定のタイミングに合わせて動作させることができる。  

### 9.2 Go Configure Software Hub のインストール
本節では、Shrike-lite に搭載されている FPGA の回路データの作成やシミュレーションに使用する、Go Configure Software Hub のインストール手順について説明する。なお、ソフトウェアのダウンロードには Renesas アカウントが必要となるため、アカウントの登録手順についても記載する。  
#### 9.2.1 Renesas アカウント登録手順
本項では、 Go Configure Software Hub のダウンロードに必要となる Renesas アカウントの登録手順について説明する。
1. 下記リンクより、Renesas 公式サイトにアクセスする。  
[Renesas 公式サイト](https://www.renesas.com/ja)  
1. 画面右上「ログイン」を押下する。  
![Renesas01](../images/S2_renesas_01.PNG)  
1. 画面右側にある「今すぐご登録ください。」を押下する。  
![Renesas02](../images/S2_renesas_02.PNG)
1. アカウントの登録画面が開かれ、言語の設定項目で**日本語**を選択する。  
![RenesasLanguage](../images/S2_renesasJapaneseSetting.png)  
1. メールアドレスに**研修用の Gmail** を入力する。  
![RenesasMailAddress](../images/S2_renesasMailAddress.png)  
1. メールアドレス(確認)は先ほど入力したものと同じ**研修用の Gmail**を入力する。  
![RenesasMailAddress2](../images/S2_renesasMailAddress2.png)  
1. パスワード要件を満たす**任意のパスワード**を入力する。  
![RenesasPassWord](../images/S2_renesasPassWord.png)  
1. パスワードの確認欄に、先ほど入力したものと同じパスワードを入力する。  
![RenesasPassWord2](../images/S2_renesasPassWord2.png)  
1. 姓に**自身の苗字**を日本語で入力する。  
![RenesasLastName](../images/S2_renesasLastName.png)  
1. 名に**自身の名前**を日本語で入力する。  
![RenesasFirstName](../images/S2_renesasFirstName.png)    
1. 会社名に**株式会社ヒップ**を入力する。  
![RenesasCompanyName](../images/S2_renesasCompanyName.png)    
1. 職種の項目で**該当なし**を選択する。  
![RenesasJobName](../images/S2_renesasJobName.png)  
1. Distributor Preference で**その他**を選択する。  
![renesasDistributorPreference](../images/S2_renesasDistributorPreference.png)  
1. 国/地域の項目で**日本**を選択する。  
![RenesasCountry](../images/S2_renesasCountry.png)  
1. 郵便番号に **2200003** を入力する
![RenesasPostalCode](../images/S2_renesasPostalCode.png)  
1. 都道府県の項目で**神奈川県**を選択する。  
![RenesasPrefecture](../images/S2_renesasPrefecture.png)  
1. 市区に**横浜市西区**を入力する。
![RenesasCity](../images/S2_renesasCity.png)  
1. 「サイトポリシー、プライバシーポリシー、及び輸出管理法や関連規則に同意いたします。」に**チェック**を入れる。
![RenesasPolicy](../images/S2_renesasPolicy.png)  
1. アカウントの新規作成をクリックする。  
![RenesasAccount](../images/S2_renesasAccount.png)  
    > 確認：アカウント情報を登録すると以下の画面が表示されると成功。
    ![Renesas03確認](../images/S2_renesas_03_確認.png)
1. アカウント作成後、Gmail に**ルネサス**から届いたメールをクリックする。  
![Gmail](../images/S2_renesasGmail.png)  
1. メール内のリンクをクリックする。  
![Renesas04](../images/S2_renesas_04.png)  
1. アカウント認証が開かれ、登録時に入力した**メールアドレス**を入力する。
![RenesasLoginMailAddress](../images/S2_renesasLoginMailAddress.png)  
1. 登録時に入力した**パスワード**を入力する。  
![RenesasLoginPass](../images/S2_renesasLoginPass.png)  
1. ログインをクリックする。    
![Renesas05](../images/S2_renesas_05.PNG)  
    > 確認：ログイン後の画面右上の "MyRenesas" をクリックして自分の氏名が表示されれば成功。
    ![Renesas06](../images/S2_renesas_final.PNG)  

#### 9.2.2 Go Configure Software Hub のインストール手順  
本項では、Renesas 公式サイトから Go Configure Software Hub のインストーラーをダウンロードし、PC にインストールする手順について説明する。  
なお、本手順で記載するツールは 2026/12/04 のバージョン v6.56.002 のものを記載する。  
1. 下記リンクから Renesas 公式の Go Configure Software Hub のダウンロード用ページを開く。  
[Renesas 公式 Go Configure Software Hub ダウンロードページ](https://www.renesas.com/ja/software-tool/go-configure-software-hub)  
1. ダウンロードから Go Configure Software Hub v6.56.002 for Windows (64-bit) をクリックする。  
![ConfigureDownload](../images/S2_ConfigureDownload.png)  
1. クリックすると、プロフィールの入力が求められるため、電話番号の項目に **0453281000** を入力する。  
![PhoneNum](../images/S2_PhoneNum.png)  
1. 住所の項目に**楠町8-8** を入力する。  
![Address](../images/S2_Address.png)  
1. 継続をクリックする。  
![Continue](../images/S2_Continue.png)  
    >確認：go-configure-sw-hub-v6.56.002-win64.zip がダウンロードされると成功。  
    ![Download](../images/S2_InstallerDownload.png)  
1. ダウンロードした zip ファイルを右クリックする。  
![zipRightClick](../images/S2_ZipRightClick.png)  
1. すべて展開をクリックする。
![zipfileOpen](../images/S2_ZipOpen.png)  
1. 任意の展開先を選択する。  
![FileLocate](../images/S2_FileLocate.png)  
1. 展開をクリックする。  
![FileOpen](../images/S2_FileOpen.png)  
1. 展開したフォルダ内にあるインストーラーパッケージ "gpd_64.msi" をダブルクリックする。  
![gpd](../images/S2_gpd.png)  
1. Go Configure Software Hub が開かれ、 Next をクリックする。  
![GCSH07](../images/S2_GCSH_07.png)
1. "I accept the terms in the License Agreement" をクリックする。  
![License](../images/S2_License.png)  
1. Next をクリックする。  
![GCSH08](../images/S2_GCSH_08.png)  
1. Install for the current user only(...)" を選択する。  
![InstallUser](../images/S2_InstallUser.png)  
1. Next をクリックする。  
![GCSH09](../images/S2_GCSH_09.png)  
1. Nextをクリックする。  
![GCSH10](../images/S2_GCSH_10.PNG)  
1. Install をクリックしてインストールを開始する。  
![GSCH11](../images/S2_GCSH_11.png)  
1. 正常にインストール終了した後は "Finish" を押下して Window を閉じる。  
![GSCH12](../images/S2_GCSH_11_Finish.png)  
    >確認：デスクトップに Go Configure Software Hub のアイコンをダブルクリックする。  
    ![GCSHアイコン](../images/S2_icon_GCSH.png)  
    アプリを起動し、以下の画面が表示されればインストール成功です。  
    ![GCSHデスクトップ](../images/S2_GCSH_Final.png)  

### 9.3 SLG47910のプロジェクトの作り方
本節では、Go Configure Software Hub 内で FPGA 用の回路データの開発環境を作成する手順について説明する。SLG47910 は、Renesas が開発・提供する ForgeFPGA シリーズに属する FPGA の１つであり、ユーザーが設計したデジタル回路をハードウェアとして実装・動作させることができる。  

1. Go Configure Software Hub を起動する。  
1. 画面左側の **Products** をクリックする。
![SLG02](../images/S2_SLG_02.PNG)  
1. 画面右上のメニュー **All families** をクリックする。  
![ALLfamilies](../images/S2_ALLfamilies.png)  
1. **ForgeFPGA** をクリックする。  
![SLG03_1](../images/S2_SLG_03_1.PNG)  
1. 一覧にある **SLG47910V(Rev BB)** を押下する。
![SLG03_2](../images/S2_SLG_03_2.PNG)  
1. **Start new design** を押下する。  
![SLG04](../images/S2_SLG_04.PNG)  
1. 任意のプロジェクト名( Name )を入力する。  
![projectname](../images/S2_SLGProjectName.png)  
1. 任意の保存場所( Location )を選択する。  
![location](../images/S2_SLGLocation.png)  
1. Create を押下する。  
![crete](../images/S2_SLGCreate.png)  
1. Project Setting が開かれたら、設定を変更せずに OK をクリックする。  
![ProjectSetting](../images/S2_ProjectSetting.png)  
>確認：以下の GUI 開発画面 (ForgeFPGA Workshop) が表示されれば、SLG47910のプロジェクトの作成は成功。  
![SLG_final](../images/S2_SLG_final.png)  

### 9.4 ピン割り当て
本節では、 Shrike-lite ではマイコンと FPGA が互いに信号をやり取りできるようにするため、特定のピン (GPIO) が基板上の配線を介して接続されている。  
以下の表に、マイコンと FPGA が接続しているピンの組合せと主な役割を記載する。  
| マイコン | FPGA | 主な役割 |
|---|---|---|
| GPIO2 | GPIO3 | SPIクロック |
| GPIO1 | GPIO4 | SPIチップセレクト |
| GPIO3 | GPIO5 | SPIデータ送信 |
| GPIO0 | GPIO6 | SPIデータ受信 |
| GPIO15 | GPIO17 | 汎用信号の送受信 |
| GPIO14 | GPIO18 | 汎用信号の送受信 |

## 10. FPGAの設計とシミュレーション


<!-- ボード独自の追加章がある場合は、ここから「## 9. 〜」として追加する -->

<!--
  記述ルール(書きぶりを全章でそろえる)
  1. 見出し:章は「## 1. 開発環境構築」、節は「### 1.1 ツールのインストール」の形にする。
  2. 手順:番号付きリストで書き、1つの番号に1つの操作。文末は「〜する。」にそろえる。
  3. 確認:手順のあとに「> 確認:〜れば成功」と、成功したかどうかの判断方法を書く。
  4. 注意:まちがえやすい所は「> 注意:〜」と書く。
  5. 画像:画面操作にはスクリーンショットを付ける。images/ に置き、名前は担当番号から始める(例:p1_ext.png)。
  6. 図:処理の流れやタスクの関係は Mermaid で書く。配線は図か写真で、ピン番号と信号名を書く。
  7. プログラム:手順書の中にコードブロックで書き、日本語のコメントを付ける。
  8. バージョン:ツールと SDK のバージョンを書く。
  9. 用語:同じものは同じことばで書く。英数字は半角で、日本語との間に半角スペースを入れる。
  10. つまずいた点:第7章に必ず記録する。
-->
