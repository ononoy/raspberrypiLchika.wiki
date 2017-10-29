Raspberry Pi の任意の場所に led-flashing.py というファイルを作成して、以下のプログラムを記述します。<br>


GPIO.setmode のパラメータは、RPi.GPIO.BCM／RPi.GPIO.BOARD の二種類あります。<br>
違いはピン番号の定義で、BCM の場合は GPIO番号、BOARD の場合は Raspberry Pi の基盤のピン番号となります。<br>
今回は、直感的にわかりやすい BCM を採用しました。<br>

18行目の GPIO.cleanup() は、RPi.GPIOライブラリで GPIO を使った場合、最後に必ず記述しておきましょう。忘れてしまうと、次回実行時に「ピンが使用されているよ！」とエラーになる場合があります。（私は一度やらかしました...）