# Hardware — HEAD / BODY

**設計資料に基づく概要（試作検証前の項目を含みます）**

## システム構成

```mermaid
flowchart TB
    PC["PC / 開発環境"]
    BODY["BODY<br/>USB / SerialUPDI"]
    HEAD["HEAD<br/>ATmega4809"]
    DEVICE["埋め込み先の回路・機器"]

    PC <-->|USB-C| BODY
    BODY <-->|埋め込み前：裏面5接点 / ポゴピン| HEAD
    BODY <-->|埋め込み後：表面4端子| HEAD
    HEAD <-->|側面24端子| DEVICE
```

**HEADは、埋め込み前には裏面5接点、埋め込み後には表面4端子を介して同じBODYに接続でき、ファームウェアの書き込み・更新を継続できます。**

*機能を示す概念図です。寸法・端子位置を示す製造図ではありません。*

## 実寸比較 — 100円玉・500円玉と並べる

![実装済み製品の同一縮尺比較](https://raw.githubusercontent.com/ymmtynk/BARONDUINO.uk/main/assets/product/size-comparison.svg)

*HEAD/BODYは実際の基板PNGを使用し、硬貨は寸法比較用の模式図です。すべて同じ縮尺（15 px/mm）で配置しています。*

## HEAD — Rev.A11

| 表面：デバッグ4端子 | 裏面：BODY接続用5接点 |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/ymmtynk/BARONDUINO.uk/main/assets/product/head_top_t.png" alt="HEAD 実装済み" width="460"> | <img src="../assets/head-reva11-bottom.png" alt="HEAD 裏面接点（設計資料）" width="460"> |

*いずれもRev.A11の設計データから出力した未実装基板のPNGです。*

- **基板外形: 25.40 × 10.16 mm、厚さ0.8 mm（FR-4、2層）**
- MCU: Microchip ATmega4809、VQFN-48、6 × 6 mm、0.4 mmピッチ
- 電源: 5 V
- **側面端子: 24端子** — 埋め込み先との接続
- **裏面接点: 5点** — BODYのポゴピンと接続（+5V、RX、TX、GND、UPDI）
- **表面デバッグ端子** — 開発・検証に加え、**HEADを機器に埋め込んだ後もプログラムを書き換えるためのアクセス端子**（裏面のBODY接点とは別）
- 設計資料の表面デバッグ端子: J2、4つのスルーホール、2.54 mmピッチ、GND / UPDI / DBG_RX / DBG_TX（ヘッダ部品は通常未実装）
- LED: 電源表示は赤（基板上の P）、D13連動は青（基板上の M）

Rev.A11で赤色の電源LEDを追加しました。基板外形、側面24端子、裏面5接点、表面デバッグ端子の位置はRev.A10と共通です。

### 5枚シート

<img src="../assets/head-reva11-5sheet-top.png" alt="HEAD Rev.A11を5枚配置したシートの表面" width="280">

切り離して使えるHEADを5枚並べたシートの表面レンダリングです。

### HEADの端子の役割

```mermaid
flowchart TB
    H["HEAD / ATmega4809"]
    SIDE["側面 24端子<br/>埋め込み・入出力"]
    BACK["裏面 5接点<br/>BODYへの接続"]
    FRONT["表面 デバッグ端子<br/>埋め込み後もFW修正・書き込み"]
    H --- SIDE
    H --- BACK
    H --- FRONT
```

*概念図です。表面デバッグ端子の実際の位置・形状・ピン配置は基板レイアウト図で確認してください。*

## BODY — Rev.A4

| 表面 | 裏面 |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/ymmtynk/BARONDUINO.uk/main/assets/product/body_ped_t_s.png" alt="BODY ペデスタル装着済み" width="380"> | <img src="https://raw.githubusercontent.com/ymmtynk/BARONDUINO.uk/main/assets/product/body_ped_head_t_s.png" alt="HEAD 装着状態" width="380"> |

*Rev.A4の未実装基板レンダリングです。*

BODY Rev.A4の設計・製造データは[CERN-OHL-P-2.0で専用リポジトリ](https://github.com/ymmtynk/BARONDUINO_EVERY_BODY)に公開済みです。Rev.A4の回路構成および主要機能は電気的に等価な試作回路を用いて実機検証済みです。Rev.A4のPCBレイアウトでの実機評価は今後実施予定です。HEADの製造データは非公開です。

- CH552GによるUSB通信・SerialUPDIインターフェース
- USB Type-C
- 5個のポゴピンによるHEAD接続
- 基板寸法: 31 × 28 × 1.6 mm（設計資料）
- PWR / HEAD / PROG / MON表示LED
- Rev.A4でHEADとのUART配線を修正。BODYのTXはJ2のRXoutへ、BODYのRXはJ2のTXinへ接続

## 埋め込み後も続けられるファームウェア開発

HEADは機器に埋め込んだ後も、**同じBODYを表面4端子に接続してファームウェアの修正・書き込みを繰り返せる設計**です。埋め込み前は裏面5接点とポゴピンで接続し、埋め込み後は表面4端子を利用します。最終ファームウェアを事前に確定させる必要はなく、コード修正→書き込み→動作確認を繰り返す開発を想定しています。

実際にアクセスできるかどうかは、埋め込み先の筐体・実装方法で表面端子を利用可能にしておく必要があります。HEADを埋め込み先から給電している場合、ファームウェアの更新だけならGNDとUPDIの2本で接続できます（BODYの5V ENは開放）。シリアルモニタも使う場合はRX/TXを追加します。 詳細は[スタートアップガイド](https://baronduino.uk/every/start/)を参照してください。

[スタートアップガイド](https://baronduino.uk/every/start/)を参照してください。

## PCB名刺

[基板名刺の詳細](../business-card/README.md)をご覧ください。

**注記**：設計データは更新される場合があります。製造・実装の前にリビジョンを確認してください。
