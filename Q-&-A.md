### 近いプロダクトは？

- Simula VR

- [Motorcar](https://github.com/evil0sheep/motorcar)

- VR desktop

- Virtual Desktop

- Microsoft Hololens 1/2

### Cuboid Window内に描画を確実に制限するのって難しくない？

- 確かにかなり計算量のかかる処理。
- Stencil BufferとDepth testを使って近似はできそう。
- Forrestの提案の中でもそれは扱っているが完璧ではなさそう。
- 特に目線に近い方向にcuboid windowからはみ出してるものは、その裏を描画するとかはかなり厳しそう。(vertex bufferを見て判断する必要がある。)
- Cuboid Windowは余計な描画を行わないためにも使う(視界から外れたなど)
- AppにはCuboid Windowから外れたときの挙動は未定義とするのが良さそう。(Compositorによって、もしくはcompositorのoptionによって異なる挙動をしめす。)

