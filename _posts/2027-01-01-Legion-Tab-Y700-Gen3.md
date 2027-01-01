---
# multilingual page pair id, this must pair with translations of this page. (This name must be unique)
lng_pair: id_Examples
title: Legion Tab Y700 Gen5 Informations

# post specific
# if not specified, .name will be used from _data/owner/[language].yml
# author:
# multiple category is not supported
category: Android
# multiple tag entries are possible
tags: [Legion_Y700_Gen5, Lenovo, Android]
# thumbnail image for post
img: ":Legion_Tab_Y700_Gen5.png"
# disable comments on this page
comments_disable: false

# publish date
date: 2027-01-01 15:00:12 +0900

# seo
# if not specified, date will be used.
#meta_modify_date: 2027-01-01 15:00:12 +0900
# check the meta_common_description in _data/owner/[language].yml
meta_description: "TB323FUについてのいろいろ"
# optional
# please use the "image_viewer_on" below to enable image viewer for individual pages or posts (_posts/ or [language]/_posts folders).
# image viewer can be enabled or disabled for all posts using the "image_viewer_posts: true" setting in _data/conf/main.yml.
#image_viewer_on: true
# please use the "image_lazy_loader_on" below to enable image lazy loader for individual pages or posts (_posts/ or [language]/_posts folders).
# image lazy loader can be enabled or disabled for all posts using the "image_lazy_loader_posts: true" setting in _data/conf/main.yml.
#image_lazy_loader_on: true
# exclude from on site search
#on_site_search_exclude: true
# exclude from search engines
#search_engine_exclude: true
# to disable this page, simply set published: false or delete this file
#published: false
---
<!-- outline-start -->
TB323FUについてのいろいろ、工事中
<!-- outline-end -->

![](/assets/img/posts/Legion_Tab_Y700_Gen5.png)<br>

> ⚠️**注意**⚠️<br>
> この記事には一部古い情報が含まれています。<br>
> また、本記事の内容を実行した上での如何なる損失も著者は保証しません。<br>
> その点をご承知おきの上、御閲覧ください。

# About 
基礎情報は[noteで書いたOverview記事](https://note.com/forsaken_love02/n/n9838e0020d61#a676f10e-3537-4ddd-a027-0ab080300e52)を参照してください。<br>
# Bootloader Unlock & GBL-Chainload
## ① BLUについて
基本的な方法は上記noteをご参照ください。<br>
Lenovoからsn.imgを申請する事も可能ですがLenovoにシリアルナンバーが知られる(=JDなど公式から買っていても保証が切れる)ため記事内の方法を推奨します。<br>
なお、以前の世代の内部コードの解析から**特定のバージョン以降Bootloader (Re)Lockができない可能性があります**ので十分にご注意ください。<br>
## ② GBL-root
本機体は8 Gen5/8 Elite Gen5世代固有の脆弱性により、**Locked状態を偽装してのroot化**が可能です。<br>
勿論MEETS_STRONG_INTEGRITYも通ります(純正OSのZUX/ZUIでのみ確認、カスタムROMでは未検証)。<br>
が、最近G社がカーネルもかなり正確に見るようになったため、基本的にはKSU系のLKMモードを推奨します(最近[SUSFSも使えるようになりました](https://github.com/inforcqb/susfs4ksu-for-lkm)し)。
ZUX/ZUIでの簡易なやり方となりますが、ここに手順を記載します。<br>

(1) [ここ](https://github.com/miner7222/gbl_root_baldur/releases/latest)からefisp eflをダウンロード。どれでも動きますがARB版が望ましいです。<br>
(2) [LTBox](https://github.com/miner7222/LTBox)と[こちら](https://monefiera.github.io/TB323FU_Tools/EDL-Tools.rar)に置いたEDL用ローダを用いて、端末にフラッシュする<br>
(3) 同じく[LTBoxの手順](https://miner7222.github.io/ltbox/en/root-a-device.html)に従ってroot化を実行する。

# Useful Tools
~~大体においてminer7222氏が偉人スギる~~
- [LTBox](https://github.com/miner7222/LTBox)
ファームフラッシュ、root化(Magisk KSU APatch及びほぼ全派生に対応)と解除、OTA無効化/有効化、GPU調整となんでもござれのめちゃくちゃツール。<br>
TB323FUはQFILが実質使えないのでほぼ必須。<br>
他世代のY700やその他の一部Lenovoタブレットにも利用できます。<br>
- [DynoBox](https://github.com/miner7222/DynoBox)
Vendor/Bootの日付を弄っ~~てSTRONGを通せるようにし~~たり、OTAファイルをマージして魔改造EDL ROMを作れたりするツール。<br>
- [zuiFont](https://github.com/miner7222/zuiFont)
Magiskモジュールに頼らず任意のフォント(ttfファイル必須)に変更できる。純正ZUI/ZUXのみ対応します。<br>
- [Game Assistant Plus](https://github.com/miner7222/GAP) + [SRFI Unlocker](https://gitlab.com/miner7222/lsrport)
一部ゲームのみに適用できるUltra HD Vision(超解像)とFrame Generationを、全ゲームに対応させるMagisk+Xposedモジュール。<br>
- [Legion GPU Unlocker](https://github.com/player-alex/legion-gpu-unlocker)
ゲームモード時に何故か掛けられるGPUのクロック制限を解除するXposedモジュール。<br>

# How to activate ROW ROM
ある意味禁断の手段になります。他操作以上にご注意の上実行願います。
<details>
<summary>こ　う　か　い　し　ま　せ　ん　ね　？</summary>
本手順の適用により、SoC内のRMPBを書き換えて完全なグローバル化が可能になっています。<br>
ただしアップデートでの文鎮化等のリスクは引き続きあると思われます。以下はある程度EDLフラッシュ等について、わかっている前提で記述します。<br>

(0) 前提としてZUX1.5/ZUI18.0でしか動作しません。ZUI18.5移行の場合は18.0のablをフラッシュしてください。 <br>
(1) ZUI18.0のファームをEDLフラッシュ、GBL Root Baldurのgeneric_superfastboot_row_arb.efiもフラッシュしてデータを消去した後、<kbd>fastboot flashing lock</kbd>を実行。<br>
(2) 正常な起動を確認した後、再びbootloaderに戻り、<kbd>fastboot oem unlock-region ROW</kbd>を実行。<br>
(3) Change Region DONE! 再びCN/PRC版に戻したい場合はZUXとgeneric_superfastboot_prc_arb.efiをフラッシュの上、<kbd>fastboot oem unlock-region PRC</kbd>を実行してください。<br>
</details>

# Links
- [XDA forums - [Gen_5] Legion Y700 Gen5 on SD 8 Elite Gen5](https://xdaforums.com/t/gen_5-legion-y700-gen5-on-sd-8-elite-gen5.4774782/)
- [XDA forums - [Gen_5] Legion Tab Gen5 ROW Global](https://xdaforums.com/t/gen_5-legion-tab-gen5-row-global.4790375/unread)
- [4pda - Lenovo Legion Y700 5th (2026) / Lenovo Legion Tab (8.8", 5) - Прошивки](https://4pda.to/forum/index.php?showtopic=1119716)
