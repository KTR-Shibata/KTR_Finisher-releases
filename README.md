<div align="center">
  <img src="docs/assets/icon.svg" width="88" height="88" alt="">
  <h1>KTR Finisher</h1>
  <p><strong>ミックスの仕上げを、1 つの画面で。</strong><br>
  音色を整え、音をまとめ、音量を上げる。無料の VST3 プラグインです。</p>
  <p><a href="https://github.com/KTR-Shibata/KTR_Finisher-releases/releases/download/v1.0.0/KTR_Finisher-1.0.0-setup.exe"><picture><source srcset="docs/assets/btn_dark.webp" media="(prefers-color-scheme: dark)"><img src="docs/assets/btn_light.webp" width="420" alt="KTR Finisher をダウンロード（無料。Windows 10 / 11、インストーラー）"></picture></a></p>
  <p>ver. 1.0.0 ・ 8.2 MB ・ 登録も認証も要りません</p>
  <p><a href="https://ktr-shibata.github.io/KTR_Finisher-releases/">紹介ページ</a> ・ <a href="https://ktr-shibata.github.io/KTR_Finisher-releases/manual.html">使い方</a> ・ <a href="https://github.com/KTR-Shibata/KTR_Finisher-releases/releases/download/v1.0.0/KTR_Finisher-1.0.0-win-x64.zip">zip 版</a> ・ <a href="#english">English</a></p>
  <picture><source srcset="docs/assets/main_dark.webp" media="(prefers-color-scheme: dark)"><img src="docs/assets/main_light.webp" width="830" alt="KTR Finisher の画面。左から TONE、真ん中に大きな AMOUNT のつまみがある CHARACTER、LIMITER"></picture>
</div>

## 入れ方

### 1. DAW を閉じて、ダウンロードしたファイルを開く

`KTR_Finisher-1.0.0-setup.exe` をダブルクリックします。

### 2. Windows に止められたら、「詳細情報」→「実行」

デジタル署名をしていないために出る表示です。そのあとは、画面の案内に沿って進めます。

<p>
  <picture><source srcset="docs/assets/warn1_dark.webp" media="(prefers-color-scheme: dark)"><img src="docs/assets/warn1_light.webp" width="400" alt="1：警告の窓で「詳細情報」を押す"></picture>
  <picture><source srcset="docs/assets/warn2_dark.webp" media="(prefers-color-scheme: dark)"><img src="docs/assets/warn2_light.webp" width="400" alt="2：「実行」を押す"></picture>
</p>

### 3. DAW を開き直して、マスターに挿す

エフェクトの一覧で「KTR Finisher」を選びます。挿した時点で、標準の設定で掛かっています。あとは、真ん中の AMOUNT を回して効き具合を決めます。

<p>
  <picture><source srcset="docs/assets/slot_dark.webp" media="(prefers-color-scheme: dark)"><img src="docs/assets/slot_light.webp" width="400" alt="マスターのいちばん後ろに KTR Finisher を挿す"></picture>
  <picture><source srcset="docs/assets/knob_dark.webp" media="(prefers-color-scheme: dark)"><img src="docs/assets/knob_light.webp" width="400" alt="真ん中の AMOUNT のつまみを回す"></picture>
</p>

## できること

- **TONE**：低域・中域・高域の 3 つのつまみで、音色を整えます
- **CHARACTER**：大きなつまみ 1 つで、音をまとめます。まとまり方は 3 種類から選べます
- **LIMITER**：音量を上げて、決めた天井で抑えます
- **プリセット 48 個**：マスター、曲のジャンル、ドラムやボーカルなどのバス向け

聞き比べ（A/B・MATCH・DELTA）や、細かく決める ADVANCED もあります。くわしくは[紹介ページ](https://ktr-shibata.github.io/KTR_Finisher-releases/)へ。

## 動作環境

- Windows 10 / 11（64 ビット）。ほかに入れるものはありません。Mac 版はありません
- VST3 に対応した DAW（64 ビット）。DAW が無くても、一緒に入るスタンドアロン版で試せます

## 困ったとき

<details>
<summary>ブラウザーがダウンロードを止める</summary>

Edge で「一般的にダウンロードされていません」と出たら、その行の「…」→「保存」→「詳細表示」→「保持する」の順に押します。言葉や並びは、ブラウザーの版によって少し違います。

</details>

<details>
<summary>DAW の一覧に出てこない</summary>

DAW を開き直し、「KTR Finisher」で検索してください。それでも出ないときは、DAW の設定でプラグインを読み直します。

</details>

<details>
<summary>zip 版の入れ方</summary>

[zip 版](https://github.com/KTR-Shibata/KTR_Finisher-releases/releases/download/v1.0.0/KTR_Finisher-1.0.0-win-x64.zip)を展開し、`KTR Finisher.vst3` をフォルダーごと `C:\Program Files\Common Files\VST3\` に置きます。中身はインストーラー版と同じです。
前にインストーラーで入れたことがあるときは、その中の `KTR` フォルダーにある物と入れ替えてください。

</details>

<details>
<summary>消し方</summary>

Windows の「設定」→「アプリ」から消せます。保存した設定とプリセットは `ドキュメント\KTR music lab\KTR Finisher` に残ります。

</details>

<details>
<summary>作った曲を公開・販売してもいい？</summary>

自由です。ソフト名を書く必要もありません。

</details>

<details>
<summary>ファイルが本物か確かめたい</summary>

[リリースのページ](https://github.com/KTR-Shibata/KTR_Finisher-releases/releases/latest)に載せている SHA-256 と見比べます。

```
certutil -hashfile KTR_Finisher-1.0.0-setup.exe SHA256
```

</details>

## English

KTR Finisher is a free VST3 plug-in (with a standalone application) for finishing a mix on Windows 10 / 11, 64-bit.
Shape the tone, glue the mix with one big knob, and raise the level with a true-peak limiter, all on one screen. 48 presets are included.

1. Close your DAW and run **[the installer](https://github.com/KTR-Shibata/KTR_Finisher-releases/releases/download/v1.0.0/KTR_Finisher-1.0.0-setup.exe)** (or use [the zip](https://github.com/KTR-Shibata/KTR_Finisher-releases/releases/download/v1.0.0/KTR_Finisher-1.0.0-win-x64.zip)).
2. The file is not code-signed. If Windows shows a warning, choose "More info", then "Run anyway".
3. Open your DAW again, put KTR Finisher last on the master, and turn AMOUNT.

The labels on the screen are in English. Tooltips can be switched to English with the gear button. The user guide is in Japanese.

---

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

<details>
<summary>同梱ソフトウェア</summary>

[JUCE](https://juce.com/)、VST3 SDK、zlib、libpng、jpeglib、libwebp、HarfBuzz、SheenBidi、LunaSVG、PlutoVG を使っています。
スタンドアロン版には、FLAC、libogg、libvorbis、Opus、opusfile、libopusenc も入っています。
ライセンス表記は、ダウンロードしたファイルの中の `THIRD-PARTY-NOTICES.txt` をご覧ください。
VST は Steinberg Media Technologies GmbH の登録商標です。

</details>
