### Hot links
- [[Wayland-Interfaces]]
- [[xdg-shell.xml]]
- [[xdg-output.xml]]
- [[wayland.xml]]
- [[Weston-Communication-Example]]
- [[Weston-Communication-Example2]]
- [[Weston-Communication-Example3]]
- [[Weston-Communication-Example4]]

### Q&A

- #### クライアントからのshared memoryをどのタイミングで扱えば良いか

[[wl_surface-Wayland-Interface]] こいつの`attach`とかのdescriptionを読むとよい。

shared memoryへの実際のアクセスに関してはこちらも見る。

https://wayland.freedesktop.org/docs/html/apc.html#Server-structwl__shm__buffer

### 木内のメモ用

読んで理解できるように書くつもりはあまりないのでご容赦を。

#### WaylandのコアプロトコルでZ11とバッティングしそうな場所

- wl_output.mode
  - ディスプレイのサイズやフレッシュレートをクライアントに教えている。フレッシュレートはよいとして、ディスプレイサイズはどうしようか。

#### x_waylandをクライアントとして走らせるためにServer側で用意しないといけないGlobal Object達

https://gitlab.freedesktop.org/xorg/xserver/-/blob/master/hw/xwayland/xwayland-screen.c#L360

こいつらはグローバルObjectであって、その他のInterfaceもいっぱい実装しなきゃ
