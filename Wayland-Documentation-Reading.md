# Chapter 2
https://wayland.freedesktop.org/docs/html/ch02.html

## Embedding Compositor

このような記述があった。

> X11 lets clients embed windows from other clients, or lets clients copy pixmap contents rendered by another client into their window. 

Waylandの代わりにこの機能を使う手もあるかもしれないと思った。

--> Chapter3を見てやっぱりダメだとわかった。

# Chapter 3
https://wayland.freedesktop.org/docs/html/ch03.html

WaylandのコンポジッタがどうWayland clientからPixmapを含むbufferへのポインタをもらえるのか、大まかにわかる。
XWaylandを使ってXClientが描画したデータをもらうときもそれ以外の時と同じようにwl_bufferから描画情報を取得できそうな気がする内容だった

# Chapter 4. Wayland Protocol and Model of Operation
https://wayland.freedesktop.org/docs/html/ch04.html

## Basic Principles

主に Client と Server間の通信に関するBasic Principleだった
