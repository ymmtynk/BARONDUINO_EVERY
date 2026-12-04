# BARONDUINO EVERY PCB Business Card

## PCB名刺 — Rev.A2

公開用の表面画像は、氏名・肩書・専門分野・連絡先・アカウント情報をダミー表記に置き換えています。裏面は元の基板画像です。

## 基板名刺の表面・裏面

**表面（個人情報を匿名化）**

<a href="images/RevA2_top_anonymized.png"><img src="images/RevA2_top_anonymized.png" alt="BARONDUINO EVERY PCB名刺 Rev.A2 表面（匿名化済み）" width="400"></a>

**裏面**

<a href="images/RevA2_bottom.png"><img src="images/RevA2_bottom.png" alt="BARONDUINO EVERY PCB名刺 Rev.A2 裏面" width="400"></a>

画像をクリックすると拡大できます。

## 実装後のサイズ感

![Arduino Nano Every、実装済みのHEAD Rev.A11、ペデスタル付きのBODY Rev.A4、100円玉と500円玉の同一縮尺比較](https://baronduino.uk/assets/product/size-comparison.svg?v=04)

*単体版の実装イメージです。Arduino Nano Everyは公称寸法に基づく概略形で同じ縮尺です。HEAD Rev.A11とペデスタル付きのBODY Rev.A4を、100円玉・500円玉と同じ縮尺で示しています。名刺に含まれるHEADとBODYも同じリビジョンです。*

**A business card that is also a circuit board.**

BARONDUINO EVERYの設計思想を、一枚のプリント基板に凝縮したPCB名刺です。切り離せるHEADとBODY、QRコード、NFCタグ、LEDを備えています。

## 構成 — Rev.A2（設計資料）

- 外形: 91 × 55 mm、角R2.5 mm、FR-4、厚さ0.8 mm、2層
- 仕上げ: マットブラックのソルダーレジスト、白色シルク、ENIG（金色の露出銅箔）
- HEAD Rev.A11（ハートのA）。赤の電源LEDと青のD13連動LED
- BODY Rev.A4。HEADとのUART配線を修正
- NFC: NT3H2111（NTAG I²C plus 1k）、基板パターンアンテナ。QRコードは名刺の裏面に1つ配置
- LED: NFCの電界から得られる電力を利用し、通信時の点灯を意図した回路

**NFCの共振調整・LED電流・通信時の点灯は試作確認が必要です。**

## 製作資料

- [組立ガイド](assembly.md)
- [部品表](bom.md)
- [NFCの仕様と設定](nfc.md)

名刺は部品未実装でも配布されます。部品実装には微細な表面実装部品（0402、0.4 mmピッチQFN等）の作業経験・設備が必要です。

## カスタムPCB名刺という可能性

名刺の氏名・所属・連絡先などの表示内容を差し替え、HEAD・BODY・NFCの共通設計を活かした個別仕様のPCB名刺も構想できます。ただし、**現時点で受注製作サービスを提供しているという案内ではありません**。製作条件・費用・権利関係・個人情報の取り扱いは別途検討が必要です。

## プライバシーと公開範囲

表面画像は個人情報に該当する氏名・連絡先・肩書・通り名・専門分野・アカウント名を匿名化した公開用PNGです。裏面は元画像を掲載しています。製造用Gerberは公開しません。

## Trademarks

The NFC Forum Wayfinding Marks is a registered trademark owned by the NFC Forum, Inc.

Arduino is a trademark of Arduino S.r.l.
