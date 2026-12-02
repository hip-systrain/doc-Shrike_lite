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
　本章では Shrike-lite に内蔵されている FPGA に関する基礎知識や FPGA の開発環境の構築手順、Shrike-lite のピン割り当てについて説明する。

### 9.1 FPGAの基礎
- 概要<br>
　FPGA (Field Programmable Gate Array) はユーザーが目的に応じて内部の論理回路を自由に設計・変更できる半導体デバイスである。一般的なCPUやマイコンは製造時点で内部の回路構成や機能が決まっている。しかし FPGA はユーザーが設計した論理回路を書きこむことで、用途に合わせた専用のハードウェアを構成できる。
<br><br>
- 特徴
  - 用途に合わせて論理回路を構成できる
  - 並列処理能力に長けており複数の回路を同時に動作させられる
  - 回路構成を編集することで機能を変更できる
  - Verilog や VHDL などのハードウェア記述言語を用いて開発する
<br><br>
- 内部構造<br>
　FPGA の内部には多数の「ロジックブロック」という小さなブロックや配線が並んでいる。下図は FPGA の基本的な内部構造を簡略化したものであり、センサーやスイッチなどの外部入力を受けてから制御信号や LED として外部出力するまでの流れを付け加えている。<br><br>
  ![FPGA内部構造](../images/S2_FPGA内部構造.png)
  - ロジックブロック<br>
  FPGA内部で回路を構成するための基本単位。ロジックブロックの内部には LUT やフリップフロップが含まれており、これらを組み合わせることで多様な論理回路を実現できる。
  - 配線<br>
  ロジックブロックやその他の回路を接続して必要な信号をやり取りできるようにする。FPGA 内部の配線を変更することで、目的に応じた回路を構成できる。
  - 入出力ブロック（I/O Block）<br>
  外部のセンサーや LED などと信号をやり取りする窓口。
<br><br>
- LUT（ルックアップテーブル）<br>
　**入力された信号の組み合わせに応じて、予め設定された1ビットの値を出力する「真理値表」のような小さな回路。**<br>
　例えば２つの入力信号 A,B がある場合、それぞれの値が0か1かで4通りの組み合わせ（00, 01, 10, 11）になる。LUT は計4通りの入力の組み合わせに対してそれぞれの出力を設定することができる。その真理値表が下記の表だった場合、LUT は「A と B の値が異なる時に出力する値が1になる」排他的論理和（XOR）を出力する関数を実現する。
<br>
  | 入力A | 入力B | 出力 |
  |---|---|---|
  | 0 | 0 | 0 |
  | 0 | 1 | 1 |
  | 1 | 0 | 1 |
  | 1 | 1 | 0 |
<br>　　　このような組み合わせを予め設定することで、LUT は FPGA の柔軟かつ高速な並列処理を支えている。
<br>
- フリップフロップ<br>
　1ビットのデジタル信号を記憶できる回路。これにより、回路の中で「状態」の保存が可能になり、一定周期で送られる信号（クロック信号）に同期してデータを保持したり更新することができる。<br>
　Shrike-lite の FPGA には1120個の D フリップフロップが搭載されている。<br>
  - D フリップフロップ<br>
  1つの入力信号「D」を持つ。クロック信号が0から1に変化したタイミングで「D」を出力に反映する。<br>
    - D = 1：クロックの立ち上がり（または立ち下がり）で出力が「1」になる<br>
    - D = 0：クロックの立ち上がり（または立ち下がり）で出力が「0」になる<br>
  <br>
  Dフリップフロップのタイミングチャートの例を以下に記載する。<br>
  ![フリップフロップ＆クロック](../images/S2_フリップフロップとクロック.png)
  <br><br>
- クロック（クロック信号）<br>
　**回路全体のタイミングを揃えるための周期的な信号。** 一般的には「0」と「1」を繰り返す矩形波として表現される。<br>
　Shrike-lite の FPGA(SLG47910) には 50MHz の発振器が内蔵されている。先述のタイミングチャートでは、フリップフロップはクロックの立ち上がりでのみ動作し、クロックが立ち下がる間は入力値が変わっても出力値は変わらない。そのため、このクロックにより FPGA 内の回路を一定のタイミングで動作させることができる。

### 9.2 Go Configure Software Hubのインストール
　Go Configure Software Hub は、FPGA に搭載する回路データを開発・構成・シミュレーションするための GUI 開発環境である。本章では、本ソフトウェアの提供元である Renesas（ルネサス エレクトロニクス株式会社）公式サイトへのアカウント登録手順と、本ソフトウェアのインストール手順について記載する。<br>
- Renesas アカウント登録手順
  1.  [Renesas 公式サイト](https://www.renesas.com/ja)の画面右上「ログイン」を押下<br>![Renesas01](../images/S2_renesas_01.PNG)<br><br>
  2.  画面右側にある「今すぐご登録ください。」を押下<br>![Renesas02](../images/S2_renesas_02.PNG)<br><br>
  3.  アカウント情報の入力<br>![Renesas03](../images/S2_renesas_03.png)<br>各種入力項目については以下の通り設定すること<br>
      * 言語：日本語
      * メールアドレス：（Gmail のアドレス）
      * パスワード：（任意）
      * 会社名：株式会社ヒップ
      * 職種：該当なし
      * Distributor Preference：その他
      * 国 / 地域：日本
      * 郵便番号：2200003
      * 都道府県：神奈川県
      * 市区：横浜市西区
      <br>
      > 確認：アカウント情報を登録すると以下の画面が表示される。<br>![Renesas03確認](../images/S2_renesas_03_確認.png)<br>
  4.  Gmail に「ルネサス」からメールが届く<br>メール内のリンクをクリックすると Renesas のログイン画面が表示される<br>![Renesas04](../images/S2_renesas_04.png)<br><br>
  5.  メールアドレスとパスワードを入力し「ログイン」を押下<br>![Renesas05](../images/S2_renesas_05.PNG)<br>
      > 確認：ログイン後の画面右上に "MyRenesas" が表示される。<br>"MyRenesas" を押下して自分の名前が表示されれば完了。<br>![Renesas06](../images/S2_renesas_final.PNG)
- Go Configure Software Hub のインストール手順<br>
  　Renesas 公式サイトから本ソフトウェアのインストールを行う。ただしインストール時にアカウント情報の追加記入を求められるので、本章では事前にアカウント情報を追加記入してから本ソフトウェアをインストールするまでの手順を記載する。<br>
  1.  Renesas 公式サイトでログインした後に画面右上の "MyRenesas"->"MyRenesas" を選択
  2.  「プロフィールを修正」を押下<br>![GCSH02](../images/S2_GCSH_02.PNG)<br><br>
  3.  下記の通りにプロフィールを追加して「保存」を押下<br>
      * 電話番号：0453281000
      * 住所：楠町8-8
      <br>
  4.  [Renesas 公式の Go Configure Software Hub のダウンロード用ページ](https://www.renesas.com/ja/software-tool/go-configure-software-hub)を開いて Windows 版のパッケージをダウンロード<br>![GCSH04](../images/S2_GCSH_04.PNG)<br><br>
  5.  ダウンロードした zip ファイルを展開
      > 注意：展開時に以下のセキュリティ関連の通知が表示される可能性があるが、展開は正常に完了する。<br>![GCSH05](../images/S2_GCSH_05.png)
  6.  展開したフォルダ内にあるインストーラーパッケージ "gpd_64" を起動
  7.  "Next"<br>![GCSH07](../images/S2_GCSH_07.png)<br><br>
  8.  "I accept the terms in the License Agreement" にチェックを付けて"Next"<br>![GCSH08](../images/S2_GCSH_08.png)<br><br>
  9.  "Install for the current user only(...)" を選択し "Next"<br>![GCSH09](../images/S2_GCSH_09.png)<br><br>
  10. "Next"（本ソフトウェアのインストール先のフォルダは編集しなくてもよい）<br>![GCSH10](../images/S2_GCSH_10.PNG)<br><br>
  11. "Install" を押下してインストールを開始<br>![GSCH11](../images/S2_GCSH_11.png)<br>正常にインストール終了した後は "Finish" を押下<br>![GSCH12](../images/S2_GCSH_11_Finish.png)<br>
  > 確認：デスクトップに Go Configure Software Hub のアイコンが追加される<br>![GCSHアイコン](../images/S2_icon_GCSH.png)<br>アプリを起動すると以下の画面が表示されれば完了<br>![GCSHデスクトップ](../images/S2_GCSH_Final.png)<br>

### 9.3 SLG47910のプロジェクトの作り方
　本章では、Go Configure Software Hub 内で FPGA 用の回路データの開発環境を作成する手順について説明する。SLG47910は、Renesas が開発・提供する ForgeFPGA シリーズに属する FPGA の１つであり、ユーザーが設計したデジタル回路をハードウェアとして実装・動作させることができる。<br>

  1.  Go Configure Software Hub を起動
  2.  画面左側の "Products" を押下<br>![SLG02](../images/S2_SLG_02.PNG)<br><br>
  3.  画面右上のメニュー "All families" から "ForgeFPGA" を選択<br>![SLG03_1](../images/S2_SLG_03_1.PNG)<br>一覧にある "SLG47910V(Rev BB)" を押下<br>![SLG03_2](../images/S2_SLG_03_2.PNG)<br><br>
  4.  "Start new design" を押下<br>![SLG04](../images/S2_SLG_04.PNG)<br><br>
  5.  任意のプロジェクト名（Name）と保存場所（Location）を設定し "Create" を押下<br>![SLG05](../images/S2_SLG_05.png)<br><br>
  6.  電源設定（VDDC、VDDIO、温度）を入力して開始<br>※各項目の「▲」を１回ずつ押して「OK」<br>![SLG06](../images/S2_SLG_06.png)<br><br>
  > 確認：以下の GUI 開発画面(ForgeFPGA Workshop)が表示されれば、回路データの開発環境は作成完了となる。<br>![SLG_final](../images/S2_SLG_final.png)<br>この環境にて Verilog のコードから回路データを生成する方法については第10章で説明する。

### 9.4 ピン割り当て
　Shrike-lite ではマイコンと FPGA が互いに信号をやり取りできるようにするため、特定のピンが基板上の配線を介して接続されている。ただし、マイコンと FPGA の GPIO 番号は別々の番号体系である。以下の表に、接続しているピンの組合せと主な役割を記載する。<br>
| マイコン | FPGA | 主な役割 |
|---|---|---|
| GPIO2 | GPIO3 | SPIクロック |
| GPIO1 | GPIO4 | SPIチップセレクト |
| GPIO3 | GPIO5 | SPIデータ送信 |
| GPIO0 | GPIO6 | SPIデータ受信 |
| GPIO15 | GPIO17 | 汎用信号の送受信 |
| GPIO14 | GPIO18 | 汎用信号の送受信 |

　Shrike-lite におけるピン割り当ての詳細については [Shrike-lite 公式の回路図](https://github.com/vicharak-in/shrike/blob/main/hardware/shrike-lite/kicad/v1_r0.5/Shrike-lite_Schematics.pdf)に記載している。<br>

## 10. FPGAの設計とシミュレーション
　前章にて Go Configure Software Hub をインストールし、FPGA 用の回路データの開発環境を作成した。次はこの開発環境内でVerilogを用いて回路データを作成し、シミュレーションや bin ファイルの生成を行う。なお本章では、「FPGA に内蔵された LED を1秒間隔で点滅させる回路の作成」を目標に進めながら手順を説明する。<br>

### 10.1 Verilog
　本章では Verilog コード用のコンパイラ＆シミュレータである Icarus Verilog のインストール手順と、SLG47910 のプロジェクト内に v ファイルを作成する手順、 v ファイル上のピン名と FPGA のピンを対応させる手順について記載する。<br>
　v ファイルは主に Verilog HDL（Verilog 用のハードウェア記述言語）のソースコードを保存するファイル形式で、FPGA などのデジタル回路設計に使用される。<br>

- Icarus Verilog のインストール手順
  1.  [Icarus Verilog の公式サイト](https://bleyer.org/icarus/)よりインストーラをダウンロードする。<br>![icarus01](../images/S2_verilog_01.png)<br>
  > 注意：最新版をインストールしようとするとセキュリティ上の問題によりブロックされる可能性があるので、"iverilog-v12-20220611-x64_setup.exe" のインストールを推奨する。<br>

  2.  ダウンロードしたインストーラを起動する。<br>
  
  3.  利用規約 "License Agreement" が表示される。<br>"I accept the agreement" を選択し "Next" を押下する。<br>![icarus03](../images/S2_verilog_03.png)<br>
  
  4.  注意事項 "Information" が表示される。<br>
    「Icarus Verilog はスペースを含むパスにインストールすると正しく動作しないので、次の画面ではスペースを含まないパスを選択して下さい」と記載されている。<br>"Next" を押下する。<br>![icarus04](../images/S2_verilog_04.png)<br>

  5.  インストール先のパスを設定し "Next" を押下する。<br>![icarus05](../images/S2_verilog_05.png)<br>
  > 注意：前述の通りスペースを含まないパスを選択する。また、パスに日本語が含まれていると正常動作しない可能性が高いので、日本語が含まれないパスにインストールする。<br>

  6.  "Full installation" を選択し "Next" を押下する。<br>![icarus06](../images/S2_verilog_06.png)<br>

  7.  "Next" を押下する。<br>![icarus07](../images/S2_verilog_07.png)<br>
  
  8.  "Add executable folder(s) to the user PATH" にチェックを入れて "Next" を押下する。<br>![icarus08](../images/S2_verilog_08.png)<br>
  
  9.  "Install" を押下する。<br>![icarus09](../images/S2_verilog_09.png)<br>
  10. インストール処理が終了すると、以下の画面が表示されるので "Finish" を押下して閉じる。<br>![icarus_10](../images/S2_verilog_10.png)<br>
  > 確認：PowerShell を管理者権限で開いてコマンド `iverilog -v` を実行する。<br>このコマンドで Icarus Verilog のバージョンが表示されれば成功<br>![icarus_final](../images/S2_verilog_final.png)

- SLG47910 プロジェクト内での v ファイルを作成およびピン設定手順<br>
  1.  Go Configure で作成したプロジェクトの GUI 開発画面を開く。<br>![vファイル作成01](../images/S2_v_01.png)<br>

  2.  画面上部にある "FPGA Editor" を押下する。<br>![vファイル作成02](../images/S2_v_02.png)<br>
  　押下すると GUI 開発画面が以下の画面に移行する。この画面ではVerilogコードを直接記入できシミュレーションすることもできる。<br>![vファイル作成02_editor](../images/S2_v_02_editor.png)<br>
  
  3.  Sources 内のフォルダ "Custom Code" を右クリックして "New Custom Module" を選択する。<br>![vファイル作成03](../images/S2_v_03.PNG)<br>
  
  4.  v ファイルの名前を入力して "Create" を押下する。<br>![vファイル作成04](../images/S2_v_04.png)<br>
  
  5.  v ファイルにコーディングする。<br>（例：FPGA 側の LED を１秒間隔で点滅させる回路設計）<br>
  ``` 
  (* top *)
  module blink #(
      parameter HALF_PERIOD_CYCLES = 50_000_000
  )(
      (* iopad_external_pin, clkbuf_inhibit *)
      input clk,

      (* iopad_external_pin *)
      output LED,

      (* iopad_external_pin *)
      output LED_en,

      (* iopad_external_pin *)
      output clk_en
  );

      reg [25:0] counter = 26'd0;
      reg LED_status = 1'b0;

      assign clk_en = 1'b1;
      assign LED_en = 1'b1;
      assign LED = LED_status;

      always @(posedge clk) begin
          if (counter == HALF_PERIOD_CYCLES - 1) begin
              counter <= 26'd0;
              LED_status <= ~LED_status;
          end
          else begin
              counter <= counter + 1'b1;
          end
      end

  endmodule
  ```

  6.  画面左上の "Save All" を押下して保存する。<br>![vファイル作成06](../images/S2_v_06.png)<br>

- v ファイル上のピン名と FPGA のピンを対応させる手順<br>
  先述の v ファイルに記載されている Verilog 信号を FPGA の物理ピンに対応させる。<br>
  1.  GUI 開発画面（v ファイル記入できる方）の上部にある "I/O Planner" を押下する。<br>![pin01](../images/S2_pin_1.png)<br>
  
  2.  I/O Planner 内のチェック項目にある、CLK, GPIO, OSC_ctrl にチェックを入れる<br>![pin02](../images/S2_pin_2.png)<br>
  
  3.  I/O Planner 内の一覧にある物理ピンに v ファイル上のピン名を以下の通りに設定していく。<br>![pin03](../images/S2_pin_3.png)<br>この一覧から FUNCTION が OSC_CLK の行を探し、その PORT に clk と入力する。
  
  4.  手順3と同様に FUNCTION が OSC_EN の行を探し、その PORT に clk_en と入力する。
  
  5.  手順3と同様に FUNCTION が GPIO16_OUT の行を探し、その PORT に LED と入力する。
  
  6.  手順3と同様に FUNCTION が GPIO16_OE の行を探し、その PORT に LED_en と入力する。
  
  7.  "Save All"を押下して保存する


### 10.2 シミュレーション

### 10.3 回路データ（.bin）の作り方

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
