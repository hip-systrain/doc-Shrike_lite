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
本章は Verilog を用いて回路データを作成し、シミュレーションや bin ファイルの生成を行う。  
そして実際に Shrike-lite の FPGA に bin ファイルを搭載して動作させるまでの流れについて説明する。  
なお本章では、「**FPGA に内蔵された LED を1秒間隔で点滅させる回路の作成**」を目標に進めながら手順を説明する。  

### 10.1 Verilog
本節では、Icarus Verilog のインストール手順、 SLG47910 のプロジェクト内に v ファイルを作成する手順、v ファイル上のピン名と FPGA のピンを対応させる手順について記載する。

Icarus Verilog は Verilog コード用のコンパイラ＆シミュレータであり、Go Configure 上でのシミュレーション時に要する。  
v ファイルは主に Verilog HDL（Verilog 用のハードウェア記述言語）のソースコードを保存するファイル形式で、今回の FPGA の回路設計のために作成される。  

#### 10.1.1 Icarus Verilog のインストール手順
本項では、回路データの開発に必要な v ファイルのコーディング、コンパイルおよびシミュレーションを Go Configure 上で行うため、Icarus Verilog のインストール手順を記載する。  
なお、本手順で記載するツールは 2026/12/04 のバージョン v12-20220611 のものを記載する。
Icarus Verilog は Verilog コード用のコンパイラ＆シミュレータであり、Go Configure 上でのシミュレーション時に要する。  
1. 下記リンクより、Icarus Verilog の公式サイトにアクセスする。
[Icarus Verilog の公式サイト](https://bleyer.org/icarus/)  
1. **iverilog-v12-20220611-x64_setup.exe** をクリックしてダウンロードする。
   ![icarus01](../images/S2_verilog_01.png)  
    >注意：最新版をインストールしようとするとセキュリティ上の問題によりブロックされる可能性があるので、"iverilog-v12-20220611-x64_setup.exe" のインストールを推奨する。
1. ダウンロードしたインストーラをダブルクリックする。  
![VerilogInstaller](../images/S2_VerilogInstaller.png)  
    >注意：インストーラーをダブルクリックすると、 Windows の 「ユーザーアカウント制御 (UAC) 」による警告が表示されるため、講師に報告し、ユーザー名とパスワードを入力する。  
1. 利用規約 "License Agreement" が表示され、"I accept the agreement" を選択する。
![icarus03](../images/S2_verilog_03.png)  
1. Next をクリックする。  
![icarusnext](../images/S2_VerilogLicenseNext.png)  
1. Information が表示され、内容を読み、 Next をクリックする。  
![icarus04](../images/S2_verilog_04.png)  
1. Next をクリックする。  
![icarusFilePass](../images/S2_VerilogFileNext.png)  
1. Select Compornents が表示され、 Full installation を選択する。  
![icarus06](../images/S2_verilog_06.png)  
1. Next をクリックする。  
![icarusCompornentsNext](../images/S2_verilogCompornentsNext.png)  
1. Next をクリックする。  
![icarus07](../images/S2_verilog_07.png)  
1. Add executable folder(s) to the user PATH をクリックする。  
![icarus08](../images/S2_verilog_08.png)  
1. Next をクリックする。  
![icarusSelectTasks](../images/S2_verilogSelectTasks.png)  
1. Install をクリックする。  
![icarus09](../images/S2_verilog_09.png)  
1. インストール処理が終了すると、以下の画面が表示されるので "Finish" を押下して閉じる。
![icarus_10](../images/S2_verilog_10.png)  
> 確認：PowerShell を管理者権限で開いて次のコマンドを実行し、 Icarus Verilog のバージョンが表示されれば成功
```
iverilog -v
```
![icarus_final](../images/S2_verilog_final.png)

#### 10.1.2 SLG47910 プロジェクト内での v ファイルを作成およびピン設定手順
1. Go Configure Software Hub を開く。
1. [9.3 SLG47910のプロジェクトの作り方](#93-SLG47910のプロジェクトの作り方)で作成したプロジェクトの GUI 開発画面を開く。  
![vファイル作成01](../images/S2_v_01.png)  
1. 画面上部にある "FPGA Editor" を押下する。  
![vファイル作成02](../images/S2_v_02.PNG)  
1. Sources 内のフォルダ "Custom Code" を右クリックする。  
![SorcesCustom](../images/S2_verilogSorcesCustom.png)  
1. New Custom Module をクリックする。  
![vファイル作成03](../images/S2_v_03.PNG)  
1. v ファイルの名前を入力する。  
![vファイル作成04](../images/S2_v_04.png)  
1. Create を押下する。  
![FileCreate](../images/S2_verilogFileCreate.png)  
1. 作成した v ファイルにコーディングする。  
(例：FPGA 側の LED を１秒間隔で点滅させる回路設計　blink.v)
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
1.  画面左上の "Save All" を押下して保存する。  
![vファイル作成06](../images/S2_v_06.png)  
>確認：下部の Genelal Log に 「Saving the state of the project.」 が表示されると成功。
![allsave](../images/S2_verilogAllSave.png)  

#### 10.1.3 v ファイル上のピン名と FPGA のピンを対応させる手順
本節では v ファイルのコーディングで作成した Verilog 信号を FPGA の物理ピンに対応させるための手順を記載する。  
1. Go Configure Software Hub を開く。
1. [9.3 SLG47910のプロジェクトの作り方](#93-SLG47910のプロジェクトの作り方)で作成したプロジェクトの GUI 開発画面を開く。  
![vファイル作成01](../images/S2_v_01.png)  
1. 画面上部にある "FPGA Editor" を押下する。  
![vファイル作成02](../images/S2_v_02.PNG)  
1. 画面の上部にある "I/O Planner" を押下する。  
![pin01](../images/S2_pin_1.png)  
1. I/O Planner 内のチェック項目にある CLK, GPIO, OSC_ctrl にチェックを入れる。  
![pin02](../images/S2_pin_2.png)  
1. I/O Planner 内の一覧にある物理ピンに v ファイル上のピン名を設定していくため、一覧から FUNCTION が OSC_CLK の行を探し、その PORT に clk と入力する。  
![I/OCLK](../images/S2_pinIOFunc.png)  
1. 手順3と同様に FUNCTION が OSC_EN の行を探し、その PORT に clk_en と入力する。  
![I/OCLKEN](../images/S2_IOEN.png)  
1. 手順3と同様に FUNCTION が GPIO16_OUT の行を探し、その PORT に LED と入力する。  
![I/OLED](../images/S2_IOLED.png)  
1. 手順3と同様に FUNCTION が GPIO16_OE の行を探し、その PORT に LED_en と入力する。  
![I/OLEDen](../images/S2_IOLEDen.png)  
    > 確認：I/O Planner 内の一覧が以下の通りになっていれば良い。  
    ![pin03](../images/S2_pin_3.png)  
1.  画面左上の "Save All" を押下して保存する。  
![vファイル作成06](../images/S2_v_06.png)  
>確認：下部の Genelal Log に 「Saving the state of the project.」 が表示されると成功。
![allsave](../images/S2_verilogAllSave.png)  

### 10.2 シミュレーション
本節では作成した v ファイルのシミュレーションを行う方法を記載する。
このシミュレーションでは、Verilog などの HDL で記述したデジタル回路を動作させた際に発生する入出力信号の変化を波形で確認するアプリケーション **"GTKWave"** を使用する。  
また今回のシミュレーションのように、デジタル回路設計の動作検証のため、入力信号を与えて出力を監視し期待値と比較する仮想環境および仕組みを **テストベンチ** と呼ぶ。

#### 10.2.1 Go Configure Software Hub 上での v ファイルのシミュレーション手順
本項では Go Configure Software Hub 上で作成した v ファイルのシミュレーションを行う手順を記載する。  
1. Go Configure Software Hub を開く。
1. [9.3 SLG47910のプロジェクトの作り方](#93-SLG47910のプロジェクトの作り方)で作成したプロジェクトの GUI 開発画面を開く。  
![vファイル作成01](../images/S2_v_01.png)  
1. 画面上部にある FPGA Editor を押下する。  
![vファイル作成02](../images/S2_v_02.PNG)  
1. 画面上部にあるメニューから Options をクリックする。
![alt text](../images/S2_simu_Options.png)  
1. Settings をクリックする。  
![simu01](../images/S2_simu_01.PNG)  
1. Tools をクリックする。  
![simu02](../images/S2_simu_02.PNG)  
1. Use system environment のチェックを外す。  
![simu03](../images/S2_simu_03.PNG)  
1. その下の Icarus Verilog に実行パスを設定する。  
実行パスの確認は、管理者でターミナルを起動し、次のコマンドを入力する。  
    ```
    where.exe iverilog.exe
    ```
    ![simu04](../images/S2_simu_04.PNG)  
1. Use system environment のチェックを外す。  
![simu05](../images/S2_simu_05.PNG)  
1. その下の GTKWave の実行パスを設定する。  
実行パスの確認は、管理者でターミナルを起動し、次のコマンドを入力する。  
    ```
    where.exe gtkwave.exe
    ```  
    ![simu06](../images/S2_simu_06.PNG)  
1. OK を押下する。  
![simuOK](../images/S2_simu_OK.png)  
1. 新規テストベンチを作成するため、Sources 内のフォルダを右クリックする。  
![simuTestBench](../images/S2_simu_TestBench.png)  
1. New Custom Testbench をクリックする。  
![simu07](../images/S2_simu_07.PNG)  
1. テストベンチの名前を入力する。  
![simu08](../images/S2_simu_08.png)  
1. "Create" をクリックする。  
![Create](../images/S2_simuCreate.png)  
    >確認：作成したテストベンチ名_tb.vt のファイルが生成されていれば成功。
    ![testbenchcheck](../images/S2_TestBenchCraft.png)  
1. 作成された vt ファイルにコーディングする。  
(例： FPGA 側の LED を短時間で点滅させる回路設計　blink_tv_tb.vt )  
※実機の FPGA では１秒間隔で LED を点滅させるが、テストベンチでは短時間で LED の動作確認をするため点滅間隔を短縮する。
    ```
    // Custom testbench

    `timescale 1ns / 1ps

    module blink_tv_tb;

        // テスト対象の信号
        reg clk;

        wire LED;
        wire LED_en;
        wire clk_en;

        // DUT（テスト対象回路）のインスタンス
        blink #(
            .HALF_PERIOD_CYCLES(5)
        ) uut (
            .clk(clk),
            .LED(LED),
            .LED_en(LED_en),
            .clk_en(clk_en)
        );

        // クロック生成（周期10ns）
        initial begin
            clk = 0;
        end

        always #5 clk = ~clk;

        // シミュレーション実行
        initial begin

            // 波形ファイルの生成
            $dumpfile("blink_tv_tb.vcd");
            $dumpvars(0, blink_tv_tb);

            // 初期状態
            $display("Simulation Start");

            // 25クロック分の動作を確認
            repeat (25) begin
                @(posedge clk);
                #1;
                $display("Time=%0t LED=%b",
                        $time, LED);
            end

            $display("Simulation Finished");

            $finish;
        end

    endmodule
    ```
1. Save All をクリックして保存する。  
![simuSave](../images/S2_simu_save.png)  
1. 画面右上の Simulaton をクリックする。  
![simulation](../images/S2_simu_simulation.png)  
1. Run RTL Simulation をクリックする。  
![simu09](../images/S2_simu_09.PNG)  
1 作成したテストベンチを選択する。  
![simu10](../images/S2_simu_10.png)  
1. Simulate を押下する。  
![simuCraft](../images/S2_simuCraft.png)  
    >確認：正常に実行され構文エラーがなければ GTKWave が自動的に起動する。　　
    ![simu11](../images/S2_simu_11.png)　　
1. GTKWave を用いて波形確認を行うため、画面左上のテストベンチ（blink_tb）をクリックする。  
![simu12](../images/S2_simu_12.PNG)  
1. 信号一覧にある clk をダブルクリックするとclk（クロック）の波形を確認できるようになる。  
![simu13](../images/S2_simu_13.png)  
1. 信号一覧にある LED をダブルクリックする。LED出力の波形を確認できるようになる。  
![simu14](../images/S2_simu_14.png)  
1. 画面左上の Zoom Fit を押下する。  
![simu15](../images/S2_simu_15.PNG)  
> 確認：以下のように LED 出力の波形が 100ns 周期で反転することを確認できれば成功。  
![simu16](../images/S2_simu_16.png)  

### 10.3 回路データ (.bin) の作り方
本節では回路データを bin ファイル（ビットストリーム）として出力する方法を記載する。  
1. Go Configure Software Hub を開く。
1. [9.3 SLG47910のプロジェクトの作り方](#93-SLG47910のプロジェクトの作り方)で作成したプロジェクトの GUI 開発画面を開く。  
![vファイル作成01](../images/S2_v_01.png)  
1. 画面上部にある FPGA Editor を押下する。  
![vファイル作成02](../images/S2_v_02.PNG)  
1. 左下にある Synthesize をクリックする。  
![bin01](../images/S2_bin_1.PNG)  
    > 確認：正常に終了すると✅マークが表示される。  
    ![binsave](../images/S2_binSave.png)  
1. その下の "Generate Bitstream" をクリックする。  
![bin02](../images/S2_bin_2.PNG)  
    >確認：正常に終了すると✅マークが表示される。  
    ![binbit](../images/S2_binBit.png)  
1. [9.3 SLG47910のプロジェクトの作り方](#93-SLG47910のプロジェクトの作り方)の手順 8 で指定した、プロジェクトの保存場所（Location）の以下のパスに FPGA_bitstream_MCU.bin が生成されていることを確認する。  
    ```
    ffpga/
    └── build/
            └── bitstream/
                └── FPGA_bitstream_MCU.bin
    ```
    例）Location = C:\Sample_Project の場合  
    "C:\Sample_Project\ffpga\build\bitstream\FPGA_bitstream_MCU.bin"  
    ![bin03](../images/S2_bin_3.PNG)  

### 10.4 bin ファイルを Shrike-lite に保存し実行する
本節では前節で出力した bin ファイルを、実際に Shrike-lite に保存して実行していく手順を記載する。

1.  Shrike-lite を PC に接続する。エクスプローラーに「USB ドライブ（D:）」が表示される。  
![flash01](../images/S2_flash_1.png)  
1.  FPGA_bitstream_MCU.bin を USB ドライブにコピーする。  
![flash02](../images/S2_flash_2.png)  
1.  Thonny を起動する。
1.  Thonny のシェルで以下のコマンドを実行する。  
    ```
    >>> import shrike                         
    >>> shrike.flash("FPGA_bitstream_MCU.bin")
    ```
    > 確認：正常に実行されていればシェルに以下のメッセージが表示され、Shrike-lite の FPGA 側 LED が１秒間隔で点滅していれば成功。
    ![flash03](../images/S2_flash_3.png)  
    ![flash_final](../images/S2_flash_final.png)  
    
    ※ FPGA の LED 点滅を停止する際は以下のコマンドを実行する。  
    ```
    >>> shrike.reset()
    ```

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
