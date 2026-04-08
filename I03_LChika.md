# LEDを点滅させてみよう
さぁ、いよいよPicoのLEDを点滅させてみます。

まずはこのプログラムをそのままThonnyにコピペしてみましょう。
```
from machine import Pin
from utime import sleep

led = Pin("LED", Pin.OUT)

print("Lチカ")
while True:
    led.toggle()
    sleep(1) # sleep 1sec
```
<p align="center">
<img width="400" src="images/605.png" />
</p>
緑色の▶︎ボタンを押してプログラムを実行します。

1秒ごとに、写真の赤丸の位置にあるLEDが点灯・消灯を繰り返します。

<p align="center">
<img width="400" src="images/610.jpeg" />
</p>

1秒はこの命令
```
    sleep(1) # sleep 1sec
```
で決まっています。

この数字を変えれば、点灯・消灯の時間が変わります。

試してみましょう。

Thonnyの赤い「STOP」を押してプログラムを止めます。

例えば、
```
    sleep(0.1) # sleep 0.1sec
```
と変更して、もう一度再生ボタン「▶︎」を押してみましょう。

# プログラムの保存
このプログラムはWindowsの場合はメモ帳、Macの場合はテキストエディタなどに保存してください。

Picoに直接保存できますが、それは次のステップでやりましょう。

では、プログラムの改造をやってみましょう。

# LEDの点灯・消灯の仕方
今のプログラムでは、
```
    led.toggle()
```
と書かれていますね。

これは**値をひっくり返す**という処理をしています。

1なら0、0なら1にするということです。

Playgramでは**not**でしたね。

では、Playgramで学習したnotを使って書き換えてみましょう。

PicoのLEDは
- 0で消灯
- 1で点灯

という回路になっています。

LEDを点灯させるには以下のように書きます。
```
    led.value(1)
```
LEDを消灯させるには以下のように書きます。
```
    led.value(0)
```
今の点灯状態は以下のように取得できます。
```
    state = led.value()
```


これを踏まえて、こんなふうに書いてみました。

Playgramで学習したプログラムに近くなりましたね！
```
from machine import Pin
from utime import sleep

led = Pin("LED", Pin.OUT)   #LEDを扱うオブジェクトを作る

print("Lチカ高速")
while True:             #ずっと繰り返す
    state = led.value() #一時変数stateに現在のLED点灯状態をいれる
    state = not state   #stateの値を反転する

    led.value(state)    #LEDを点灯・消灯する, 点くか消えるかはstateで決まる
    sleep(0.1)          #0.1秒眠る(止まる)
```

これで
- LEDの点灯・消灯の命令
- 時間の変え方

がわかりましたね！

これらを組み合わせて、いろんな点灯の仕方を試してみると面白いですよ。


<div align="right">
<a href="https://github.com/tunaingot/MicroPythonDOJO/wiki/I04_saveOnPico">プログラムをPicoに保存しよう ➔</a>
</div>