# Software / Programming

BARONDUINO EVERYのソフトウェアは、**HEADのArduino Nano Every互換性**と、**BODYによる書き込み・シリアル通信機能**の2つに分けられます。

## HEAD — Arduino Nano Every互換

HEADはATmega4809を搭載し、Arduino Nano Everyとの互換性を重視しています。

| 互換性 | 内容 |
| --- | --- |
| **バイナリ互換** | Arduino Nano Every向けにビルドしたプログラムをHEADでも使用できる設計 |
| **コード互換** | Arduino Nano Every向けのソースコードを、変更や再移植なしで利用できる設計 |
| **ピン互換** | Arduino Nano Everyと同じピン番号・機能の対応を維持する設計 |

HEADを小さくしても、Nano Every向けに蓄積されたソフトウェア資産を活用できることを目指しています。

※互換性は設計上の目標・仕様です。対応するボード設定、ヒューズ設定および実機での互換性確認は、検証結果に応じて追記します。

## BODY — HEADへの書き込み・シリアル通信

BODYは、USB Type-CとCH552Gを備えた**書き込み・シリアル通信用インターフェース**です。BODY側の専用ソフトウェアによって、HEADへのSerialUPDIによるプログラム書き込みとUSBシリアル通信（Arduino IDEのシリアルモニタ等）を行う構成です。

HEADの埋め込み前後で、使用するBODYは同じです。接続する端子が異なります。

| HEADの状態 | BODYとの接続 |
| --- | --- |
| **埋め込み前** | HEAD裏面5接点とBODYのポゴピン |
| **埋め込み後** | BODYのJ2（1～4番：GND / UPDI / RXout / TXin）からHEAD表面4端子（GND / UPDI / RX / TX） |

これにより、HEADを機器へ埋め込んだ後も、BODYを介してファームウェアの修正・書き換えを継続できます。別種の専用書き込み装置を前提とするものではありません。なお、ブレークポイント設定やステップ実行などのオンチップデバッグには対応していません。

HEADを埋め込み先から給電している場合、ファームウェアの更新だけならGNDとUPDIの2本で接続できます（BODYの5V ENは開放）。シリアルモニタも使う場合はRX/TXを追加します。

詳細は[スタートアップガイド](https://baronduino.uk/every/start/)を参照してください。

## Arduino IDE ボード定義（手動導入版 v0.1.0）

2026-11-30、試作BODYとHEAD A8でIDEからの書き込みとシリアルモニタへの自動復帰を確認しました。

1. Arduino IDEに Arduino megaAVR Boards 1.8.8 をインストールします。
2. Arduinoのツール avrdude 8.0.0-arduino1 がインストールされていることを確認します。
3. [boards.txt](hardware/baronduino/megaavr/boards.txt) と [platform.txt](hardware/baronduino/megaavr/platform.txt) をスケッチブックの `hardware/baronduino/megaavr/` に配置し、IDEを再起動します。
4. BARONDUINO Boards → BARONDUINO EVERY を選択し、BODYのシリアルポートを選んで書き込みます。

SerialUPDI 115200 bps、16 MHz、書き込み後の読み戻し照合を使用します。専用PID取得までは手動でボードを選択してください。ボードマネージャ配布は準備中です。

**注意:** シリアルポートを1200 bpsで開いて閉じると、BODY自身がファーム更新用ブートローダーに入ります。HEADへの書き込みには1200 bpsタッチを使用しません。

BODYのファームウェアRev.5およびRev.A4のハードウェアは[専用リポジトリ](https://github.com/ymmtynk/BARONDUINO_EVERY_BODY)で公開済みです。Rev.4ファームウェアは試作実機で確認済み、Rev.5はコメントのみの変更です。Rev.A4の回路構成および主要機能は電気的に等価な試作回路を用いて実機検証済みです。Rev.A4のPCBレイアウトでの実機評価は今後実施予定です。
