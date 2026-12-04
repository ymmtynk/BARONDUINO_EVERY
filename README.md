# BARONDUINO Every

[English](README.en.md)

### Born to be Embedded.
**「組み込み」ではなく、「埋め込み」。**

Arduino Nanoでも、まだ大きすぎる。

小さな電子工作や機器の内部にマイコンを入れようとすると、USBコネクタや書き込み回路、開発時にしか使わない部分が、完成品の中でも場所を占め続けます。マイコンそのものはもっと小さくできるのに、開発のための仕組みまで一緒に残さなければならないのでしょうか。

BARONDUINOは、その疑問から生まれました。

目指したのは、単に小さなArduino互換ボードではありません。**回路の中に、存在を意識させずに「埋め込める」マイコン**です。

## HEAD / BODY — サイズ比較

![Arduino Nano Every・HEAD・BODY・100円玉・500円玉の同一縮尺比較](https://raw.githubusercontent.com/ymmtynk/BARONDUINO.uk/main/assets/product/size-comparison.svg?v=04)

*実装イメージと硬貨の模式図。Arduino Nano Everyは公称寸法に基づく概略形です。HEAD基板寸法：25.40 × 10.16 mm、BODY基板寸法：31 × 28 mm。*

## なぜ、HEADとBODYに分けたのか

BARONDUINO Everyでは、機器に残すマイコン本体を **HEAD**、開発時に使うUSBインターフェースを **BODY** として分離しました。

- **HEAD** は、ATmega4809を搭載した **25.40 × 10.16 × 約1.8 mm（実装時の設計目安）** の細長い基板。機器に必要なマイコンと接続端子を凝縮しました。
- **BODY** は、USB-CとCH552Gを備えた開発用インターフェース。HEADとポゴピンで接続して使用する設計です。

開発用の回路を、すべての完成品に持たせる必要はありません。必要なときに使い、不要になれば切り離せる。それがHEAD/BODYという構成です。

```mermaid
flowchart TB
    PC["PC / 開発環境"]
    BODY["BODY<br/>USB-C / CH552G"]
    HEAD["HEAD<br/>ATmega4809"]
    DEVICE["埋込先の機器"]

    PC <-->|USB-C| BODY
    BODY <-->|埋め込み前：裏面5接点 / ポゴピン| HEAD
    BODY <-->|埋め込み後：表面4端子 / J2| HEAD
    HEAD <-->|側面24端子| DEVICE
```

**埋め込み前後とも同じBODYを使用します。** 埋め込み前は裏面5接点とポゴピン、埋め込み後はBODYのJ2とHEAD表面4端子を接続して、書き込みとシリアル通信を行います。接続・操作手順は[公式スタートアップガイド](https://baronduino.uk/every/start/)を参照してください。

*構成の概念図です。実際の基板形状・配置を示す図ではありません。*

## 埋め込んだら終わり、ではない

ここはBARONDUINO Everyの重要な特徴です。

**HEADは機器に埋め込んだ後も、BODYを表面4端子に接続してファームウェアを書き換えられる設計です。**

つまり、「埋め込み前に最終版のファームウェアを書き込んで、それで完成」という一方通行ではありません。**機器に実装したまま、プログラムを修正し、書き換え、動作を確認し、また修正する**。そんな開発サイクルを想定しています。

```mermaid
flowchart LR
    EDIT["コードを修正"] --> WRITE["BODYからHEAD表面4端子へ書き込み"]
    WRITE --> TEST["機器に実装した状態で動作確認"]
    TEST --> EDIT
```

HEADには、用途の異なる3つの接続手段があります。

| 接続箇所 | 役割 |
| --- | --- |
| **側面24端子** | 機器の回路へ埋め込むための入出力 |
| **裏面5接点** | BODYとの接続 |
| **表面デバッグ端子（4端子）** | **埋め込み後も含めた、ファームウェアの書き換え・開発・検証** |

表面デバッグ端子はGND / UPDI / RX / TXの4端子（2.54 mmピッチ）。埋め込み後に利用する場合は、機器側で端子へのアクセスを確保する必要があります。HEADを埋込先から給電している場合、スケッチ書き込みのみならGND・UPDIの2本で接続できます。シリアル通信も利用する場合はRX・TXを追加します。5V端子は接続不要です。

**小さく埋め込めることと、埋め込んだ後も開発を続けられること。その両方を目指しています。**

## BARONDUINOからBARONDUINO Everyへ

BARONDUINOは、Arduino Nanoでも大きすぎる用途に向けて始まった超小型Arduino互換ボードの試みです。

その考え方を受け継ぎ、ATmega4809を採用したのが **BARONDUINO Every**。Arduino Nano Everyのソフトウェア資産を活用できる互換性を目標に、HEADとBODYを分離した構成を追求しています。

「小さなArduinoを作る」ことが目的ではありません。**使いたい機器の大きさや形を、マイコンボードに決めさせない**ことが目的です。

## Hardware at a glance

| 項目 | HEAD Rev.A11 | BODY Rev.A4 |
| --- | --- | --- |
| 主なIC | ATmega4809 | CH552G |
| 基板寸法 | **25.40 × 10.16 × 0.8 mm** | 31 × 28 × 1.6 mm |
| 製品外形寸法（実装後） | 25.40 × 10.16 × 約1.8 mm（設計目安） | 31 × 28 × 約8 mm（設計目安、突起部を除く） |
| 主な接続 | 側面24端子、裏面5接点、表面デバッグ4端子 | USB-C、ポゴピン5点、J2（1×7、通常未実装） |
| 表示LED | 電源（赤）、D13（青） | PWR / HEAD / PROG / MON |
| 役割 | 埋め込み・実装後の開発と更新 | SerialUPDI書き込み・USBシリアル通信 |

詳細は[ハードウェア仕様](hardware/README.md)をご覧ください。

## PCB Business Card — 名刺も基板に

BARONDUINO Everyの考え方を、手に取れる形で紹介するための**PCB名刺**も設計しました。

一枚の名刺基板に、切り離せるHEADとBODYを収め、QRコードとNFCタグを組み合わせています。名刺をきっかけにこのリポジトリを訪れた方が、製品の考え方から技術仕様、組立情報まで辿れる構成です。

個人情報を含む実際の名刺券面や製造データは、ここでは公開していません。

- [PCB名刺の紹介](business-card/README.md)
- [組立ガイド](business-card/assembly.md)
- [主要部品表](business-card/bom.md)
- [NFCとLEDの仕組み](business-card/nfc.md)

名刺のQRコード・NFCタグのリンク先：**https://github.com/ymmtynk/BARONDUINO_EVERY**

## Documentation

- [HEAD / BODY：ハードウェア仕様](hardware/README.md)
- [ソフトウェア・書き込み](software/README.md)
- [公式スタートアップガイド（ボード定義 v0.1.1）](https://baronduino.uk/every/start/)
- [PCB Business Card](business-card/README.md)

- [BODY専用リポジトリ — オープンハードウェア・ファームウェア](https://github.com/ymmtynk/BARONDUINO_EVERY_BODY)

## 開発状況

本リポジトリは資料整備中です。掲載している基板仕様は設計資料に基づき、実機評価前の項目を含みます。試作BODYとHEAD A8でArduino IDEからの書き込みとシリアルモニタへの自動復帰を確認済みです。[ボード定義と設定方法](software/README.md)を公開しています。BODY Rev.A4の設計データ（CERN-OHL-P-2.0）およびファームウェアRev.5（MIT）は[専用リポジトリ](https://github.com/ymmtynk/BARONDUINO_EVERY_BODY)で公開済みです。Rev.4ファームウェアは試作実機で確認済みで、Rev.5はコメントのみ変更しています。Rev.A4の回路構成および主要機能は電気的に等価な試作回路を用いて実機検証済みです。Rev.A4のPCBレイアウトでの実機評価は今後実施予定です。HEADの製造データは非公開です。

## ライセンス

ライセンスの考え方と対象ごとの内容は [LICENSING.md](LICENSING.md) を参照してください。

## Trademarks / 商標について

The NFC Forum Wayfinding Marks is a registered trademark owned by the NFC Forum, Inc.

Arduino is a trademark of Arduino S.r.l.

NFC Forum Wayfinding Markの帰属表示と使用ライセンスは別の要件です。マークの使用は本製品がNFC Forum Certifiedであることを意味しません。
