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

### Cuboid Windowって回転しないの？
- Cuboid Windowは回転しないAABBとしています。
- Cuboid Windowは移動と(+x|-x|+y|-y|+z|-z|+xy|+x-y|...)方向の拡大だけでかなり自由度が高くこれをさらに回転できることにするとパニック
(開発がパニックではなくてユーザがかなり操作しにくいと考える。)
- またCuboid Windowを外部から回転させるより、Cuboid Window内でアプリケーションに回転してもらった方が良さそう
- そうすればユーザの頭のある方向をクライアントに教えて、常に頭の方を向くアプリケーションとか作れそう。
- もしくはCuboid Windowの回転をrayの動きと連動させなければいいだけで、アプリケーションがCuboid Windowを回転させたい角度(delta)をサーバに伝える形でCuboid Windowを回転させるという手法でも十分か。
- そしたら、Applicationの向きとCuboid Windowの向きとがアラインしていいかも 