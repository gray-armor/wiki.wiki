Wayland compositorを作ろうと、この記事を参考にしようとした。

https://drewdevault.com/2018/02/17/Writing-a-Wayland-compositor-1.html

筆者は[wlroot](https://github.com/swaywm/wlroots)というライブラリの作者

### wlroot
> Pluggable, composable, unopinionated modules for building a Wayland compositor; or about 50,000 lines of code you were going to write anyway.

記事のチュートリアルもwlrootを使ってWayland compositorを作ると言うもの。

ただし以下の理由でこれを使うのをやめた。

- wlrootはこれから動かそうとしているcompositorがXやWayland上でネストして動かそうとしているのか、それともDRM経由でディスプレイに描画しようとしているのかとかを自動で判断したりなどしてくれる。普通のユーザにとっては便利ではあるが、僕たちのユースケースには向かなそうに感じた。
- API仕様がまだまだ定まってなく、チュートリアルもそのままでは全然動かなかった。(まぁ3年も前の記事だしね。)
- API仕様の変更を追って書き換えたら動いたけど、Wayland on Waylandの状況でしか動かず、これ以上wlrootをデバッグするのは無意味だと感じた。
  - だったら生Waylandを触った方が早そう & 必要そう