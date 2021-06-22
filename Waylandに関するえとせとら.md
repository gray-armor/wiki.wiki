### Hot links
- [[Wayland-Interfaces]]
- [[xdg-shell.xml]]
- [[wayland.xml]]
- [[Weston-Communication-Example]]

### 木内のメモ用

読んで理解できるように書くつもりはあまりないのでご容赦を。

#### WaylandのコアプロトコルでZ11とバッティングしそうな場所

- wl_output.mode
  - ディスプレイのサイズやフレッシュレートをクライアントに教えている。フレッシュレートはよいとして、ディスプレイサイズはどうしようか。

#### x_waylandをクライアントとして走らせるためにServer側で用意しないといけないGlobal Object達

https://gitlab.freedesktop.org/xorg/xserver/-/blob/master/hw/xwayland/xwayland-screen.c#L360