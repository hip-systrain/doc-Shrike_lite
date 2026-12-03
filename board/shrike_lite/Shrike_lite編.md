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
