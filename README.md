<img src="docs/assets/icon.svg" width="72" height="72" alt="">

# KTR Finisher

ミックスを仕上げるための、Windows 用の無料の VST3 プラグインです。
音色を整え（TONE）、音をまとめ（CHARACTER）、音量を上げる（LIMITER）ところまでを、1 つの画面で行います。

<picture>
  <source srcset="docs/assets/main_dark.webp" media="(prefers-color-scheme: dark)">
  <img src="docs/assets/main_light.webp" width="920" alt="KTR Finisher の画面">
</picture>

## ダウンロード

### **[▶ 紹介とダウンロードのページへ](https://ktr-shibata.github.io/KTR_Finisher-releases/)**

[最新版のリリース](https://github.com/KTR-Shibata/KTR_Finisher-releases/releases/latest) から直接選ぶときは、次のどちらかです。中身は同じです。

| ファイル | 内容 |
|---|---|
| `KTR_Finisher-<版>-setup.exe` | インストーラー版。ふつうはこちら |
| `KTR_Finisher-<版>-win-x64.zip` | zip 版。自分でフォルダーに置く |

「Source code」は GitHub が自動で付けるもので、このページの案内文書だけが入っています。

## 動作環境

- Windows 10 / 11（64 ビット）。ほかに入れるものはありません
- VST3 に対応した DAW（64 ビット）。DAW が無くても、スタンドアロン版で試せます

使い方は[マニュアル](https://ktr-shibata.github.io/KTR_Finisher-releases/manual.html)にあります（配布物にも入っています）。

<details>
<summary>English</summary>

KTR Finisher is a free VST3 plug-in (with a standalone application) for finishing a mix on Windows 10 / 11, 64-bit.
Shape the tone, glue the mix with one big knob, and raise the level with a true-peak limiter, all on one screen.
48 presets, three compression styles, loudness meters, A/B comparison and external sidechain are included.

Download `setup.exe` (installer) or `win-x64.zip` from the [latest release](https://github.com/KTR-Shibata/KTR_Finisher-releases/releases/latest).
See `README_en.txt` inside for installation. The labels on the screen are in English, and tooltips can be switched to English with the gear button.

</details>

<details>
<summary>はじめて起動するとき・ファイルの確かめ方</summary>

コード署名をしていないため「Windows によって PC が保護されました」と表示されることがあります。「詳細情報」→「実行」で起動できます。

ダウンロードしたファイルが本物かどうかは、各リリースに載せている SHA-256 と照らし合わせて確かめられます。

```
certutil -hashfile KTR_Finisher-<版>-setup.exe SHA256
```

</details>

<details>
<summary>同梱ソフトウェア</summary>

[JUCE](https://juce.com/)、VST3 SDK、zlib、libpng、jpeglib、libwebp、HarfBuzz、SheenBidi、LunaSVG、PlutoVG を使っています。
スタンドアロン版には、FLAC、libogg、libvorbis、Opus、opusfile、libopusenc も入っています。
ライセンス表記は、ダウンロードしたファイルの中の `THIRD-PARTY-NOTICES.txt` をご覧ください。
VST は Steinberg Media Technologies GmbH の登録商標です。

</details>

<details>
<summary>禁止事項 / Prohibited acts</summary>

本ソフトウェア（KTR Finisher。同梱のオープンソースソフトウェアを除きます）について、次のことを禁止します。

- リバースエンジニアリング、逆コンパイル、逆アセンブル、そのほかの方法でプログラムを解析すること
- 解析して得た情報や、本ソフトウェアに含まれるデータ（内蔵のプリセットなど）を、本ソフトウェアと同等または類似の製品・サービスの開発や提供に使うこと
- 改変すること、改変したものを配布すること
- 作者の許可なく、再配布・販売・貸与すること（ダウンロードページの紹介やリンクは自由です）

ただし、適用される法令が、この定めにかかわらず認めている行為は、その範囲に限り除きます。同梱のオープンソースソフトウェアは、それぞれのライセンス（`THIRD-PARTY-NOTICES.txt`）に従います。
本ソフトウェアを使って作った曲や音声は、この禁止事項の対象ではありません。公開・販売も自由で、ソフト名の表記も要りません。ご自身で作ったプリセットも、自由に配ってかまいません。

The following are prohibited for this software (KTR Finisher, excluding the bundled open-source software):

- Reverse engineering, decompiling, disassembling, or otherwise analyzing the program
- Using information obtained by such analysis, or the data included in this software (such as its built-in presets), to develop or provide a product or service that is equivalent or similar to this software
- Modifying it, or distributing modified versions of it
- Redistributing, selling, or lending it without the author's permission (introducing or linking to the download page is welcome)

These restrictions do not apply to the extent that applicable law expressly permits an act despite them. The bundled open-source software is governed by its own licenses (see `THIRD-PARTY-NOTICES.txt`).
Music and audio you make with this software are not subject to these restrictions: you may publish and sell them freely, with no credit required. You may also share presets you make yourself.

</details>

<details>
<summary>免責事項</summary>

本ソフトウェアは無償で提供するもので、動作・品質・特定の目的への適合性などについて、いかなる保証もいたしません。
本ソフトウェアの使用または使用できなかったことによって生じたいかなる損害（データの消失、プロジェクトや作成した音声の
破損、パソコンやスピーカーなどの機器の不具合を含みます）についても、作者は一切の責任を負いません。ご利用は利用者ご自身の責任でお願いします。

This software is provided free of charge, "as is", without warranty of any kind. The author accepts no liability
for any damage arising from its use or inability to use it. Use it at your own risk.

</details>
