# 🚀MicroPython道場へようこそ
<p align="center">
<img width="400" src="images/pythonDOJOCard.png" />
</p>

このページはPlaygramでPythonを学んだ方が、マイコンボードを動かしてみたい...と興味を持った方向けに作りました。

もちろん、Playgramで学んでいない方でも大丈夫ですよ。

まずは比較的学びやすいRaspberry Pi PicoをPythonで動かすことを目標にします。

# マイコンボードをPythonで動かそう

ここから先はRaspberry Pi Picoと、Pythonのプログラミング環境「Thonny」を初めて使う方のための情報を掲載しています。

# 概要
Playgramで学習したPythonを使って、電子回路を動かしてみよう！

Playgramでプログラミングをするのも楽しいですが、実際に「モノ」が光ったり、動いたりするのは面白いです。

まずはRaspberry Pi Picoというマイコンボードを使ってLEDを点滅させてみます。

他に部品などを購入しなくても、Raspberry Pi PicoだけでもLEDの点滅を試すことはできます。

# Raspberry Pi Picoについて
<p align="center">
<img width="300" src="images/picoimage01.jpeg" />
</p>

Raspberry Pi Pico(以降Picoと書きます)はそれほど高性能なマイコンボードではありません。


でも、Pythonを使って電子回路を動かすには十分な性能を持っています。

そして、しっかりとした仕様も公開されているので、企業の製品開発の前段階で使われることもあります。  

このサイトのリポジトリにも[公式データシート](https://github.com/tunaingot/MicroPythonDOJO/blob/main/RP-008307-DS-1-pico-datasheet.pdf)をアップロードしてあります。

技術的な内容が英語で記載されているので、技術系の方でないとわからないことが大半ですが、それほど知らなくても使えてしまうのがPicoのいいところです。

ただし、電子回路をPicoに繋ぐときは、このデータシートを見ておかないと、Picoを壊してしまうこともあるので、注意しましょう。

<div align="right">
<a href="https://github.com/tunaingot/MicroPythonDOJO/wiki/I01_getPico">Raspberry Pi Picoを手に入れよう ➔</a>
</div>