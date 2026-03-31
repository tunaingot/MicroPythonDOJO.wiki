# 開発環境を整備しよう
Picoを手に入れたら、Pythonでプログラム開発するための環境を整えます。

# Raspberry Pi PicoをPython開発マシンに変える！
Picoは、買った時には何もできないマイコンボードです。

まずはPythonを理解できるマイコンボードに変身させます。

[こちらのサイト](https://www.raspberrypi.com/documentation/microcontrollers/micropython.html)に行ってみましょう。

<p align="center">
<img width="600" src="images/100.png" />
</p>

はじめにUF2ファイルというものをダウンロードします。

今回使うのはPicoというボードなので、**Pico**をクリックしてダウンロードします。

ダウンロードされたファイルを使って、PicoをPythonマシンに変えます。

ダウンロードのページに動画がありますので、これをみながら作業してみましょう。

動画では下記のステップで進められています。
1. Picoをクリックすると「RPI_PICO-20251209-v1.27.0.uf2」がダウンロードされる
2. Picoの白いスイッチを押しながらMac/PCにUSBケーブルで接続する
3. Mac /PCに「RPI-RP2」というドライブが現れる
4. ダウンロードしたUF2ファイルを「RPI-RP2」ドライブへドラッグ＆ドロップする
5. Picoが自動で再起動します
6. 完了

これでPicoはPythonが使えるマシンになりました！

# Pythonの開発環境を手にいれる
Mac / PCで使える**Thonny**がおすすめです。

[こちらのサイト](https://thonny.org)に行ってみましょう。
<p align="center">
<img width="600" src="images/200.png" />
</p>

お使いのパソコンに応じたものをダウンロードしましょう。

ダウンロードしたら、パソコンにThonnyをインストールしてください。

これで開発の準備はできました！

# ThonnyとPicoを繋いでみる
では、Thonnyを起動してみましょう。
<p align="center">
<img width="600" src="images/300.png" />
</p>

状況によって表示されている内容は違うかもしれませんが、気にしない。

では、PicoをMac / PCに繋いでみましょう。

すでに繋いでいる人はそのままでOK。


<p align="center">
<img width="600" src="images/400.png" />
</p>

Thonnyウィンドウの右下をクリックしてください。

Mac / PCでここに出てくる内容は違いますが、「Raspberry Pi Pico」を選んでください。

すると、シェルというエリアに「>>>」が表示されます。

これでPythonでプログラムを入力する準備ができています。
<p align="center">
<img width="600" src="images/500.png" />
</p>

もし>>>が表示されない場合は、ウィンドウ上部の赤い「STOP」をクリックします。

これで>>>が表示されます。

## メッセージを出してみよう
Thonnyの上下に分かれたエリアで、上がプログラムをする場所、下のシェルが結果などを表示する場所です。

まずはメッセージをシェルに出すプログラムを書いてみましょう。

```
print("Hello World")
```

プログラムを書き終わったら、ウィンドウ左上にある緑色の再生ボタン「▶︎」を押してみましょう。

すると、シェルにメッセージが表示されます。
<p align="center">
<img width="600" src="images/600.png" />
</p>

<div align="right">
<a href="https://github.com/tunaingot/MicroPythonDOJO/wiki/I03_LChika">LEDを点滅させよう ➔</a>
</div>