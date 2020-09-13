# ポテンシャル法
障害物を避けながら、指定されたゴール地点に到達するために用いられる手法の１つ。

![](https://github.com/Takahiro-Kunii/potential/blob/master/doc/potential-method.png?raw=true)

参照した技術論文→[ポテンシャル法によるロボット製品の障害物回避技術の開発](https://www.mhi.co.jp/technology/review/pdf/511/511040.pdf)

## 考え方
ポテンシャル法は、2次元でも3次元でも利用可能。考え方は同じなのでここでは2次元で説明する。<br />
まずは、ゴールに近づくほど負の値が強くなる場を考え、この中にスタート地点が置かれていると考える。

![](https://github.com/Takahiro-Kunii/potential/blob/master/doc/goal.png?raw=true)

ここで、スタート地点から、y軸と並行、正方向にdだけ移動した地点Py、同じくx軸並行、正方向にdだけ移動した地点Pxを考える。

![](https://github.com/Takahiro-Kunii/potential/blob/master/doc/grad.png?raw=true)

仮に、それぞれの地点の、ゴールからの距離で作り出される値が、それぞれ
```
スタート：-1
Py：-0.5
Px：-2.2
```

![](https://github.com/Takahiro-Kunii/potential/blob/master/doc/potential-at.png?raw=true)

だとすると、スタート地点からPy、Px地点それぞれにdだけ進む間の値の増減は
```
スタート　→ Py：(-0.5 - (-1)) / d = 0.5/d
スタート　→ Px：(-2.2 - (-1)) / d = -1.2/d
```
となる。<br />
この2つの値それぞれを、y軸と並行なベクトル、x軸と並行なベクトルの大きさとし、その2つを合成することでスタート地点からの移動ベクトルを作成する。

![](https://github.com/Takahiro-Kunii/potential/blob/master/doc/direction.png?raw=true)

注意）負の値が大きくなる方向（ゴールの方向）に進みたいので、移動ベクトルとしては値の逆数を使う。<br />

あとは、この移動ベクトルにしたがって、少し移動しては、同じことをして新しい移動ベクトルを計算、これを繰り返すことでゴールに到達する軌道が完成する。

![](https://github.com/Takahiro-Kunii/potential/blob/master/doc/step.png?raw=true)

### 障害物の追加
障害物を加える場合もやることは同じ。<br />
ただし、障害物の場合は、障害物に近づくほど正の値が大きくなるとする。<br/>
そうすることで、障害物からは反発力が得られることになる。<br />

![](https://github.com/Takahiro-Kunii/potential/blob/master/doc/obstruct.png?raw=true)

障害物を考慮してスタート地点、Py、Px地点の値を計算し、同じ方法で移動ベクトルを決定していく。
## ポテンシャル関数
スタート地点、Py、Px地点といった指定された位置の値を計算する関数をポテンシャル関数と呼ぶ。

![](https://github.com/Takahiro-Kunii/potential/blob/master/doc/grad-2.png?raw=true)

ポテンシャル関数をどのように作るかは自由。<br/>
例えば任意の3次元位置（X, Y, Z）での、障害物の位置(Xo, Yo, Zo)側からの影響を考えるなら、次のような式が思いつく。<br />

<img src="https://latex.codecogs.com/svg.latex?P_o(x,y,z)=\frac{1}{\sqrt{(x-x_o)^2&plus;(y-y_o)^2&plus;(z-z_o)^2}}" /><br />

これで、遠ざかるにつれ値が小さくなる。<br/>
注意）数学的には（X, Y, Z）= (Xo, Yo, Zo)で無限大の大きさになるが、実際のプログラムでは0で除算エラーとなるので対策が必要。サンプルでは10000固定値とした。<br />
同じくゴール側からの影響値の計算例<br />

<img src="https://latex.codecogs.com/svg.latex?P_g(x,y,z)=-\frac{1}{\sqrt{(x-x_g)^2&plus;(y-y_g)^2&plus;(z-z_g)^2}}" /><br />

これらゴール、障害物からの影響値を合成して任意の3次元位置（X, Y, Z）での値とするのがポテンシャル関数となる<br />

<img src="https://latex.codecogs.com/svg.latex?P(x,y,z)=(\sum_{o}w_oP_o)&plus;w_gP_g" /><br />

注意）Wo、Wgはどのくらいの影響度にするかの係数。通常ゴール側が大きめの値になる。<br/>

このポテンシャル関数で、どのようにゴール、障害物を考慮して値を決定するかで、作成される経路が変わってくる。<br/>
以下は、4つの障害物とゴールを組み合わせ、xz平面を移動平面とし、場所ごとのポテンシャル関数値をy値に反映させた3D画像となる。

![](https://github.com/Takahiro-Kunii/potential/blob/master/doc/visual.png?raw=true)

## 勾配
移動ベクトルを作るために、スタート地点からPy、Px地点それぞれにdだけ進む間の値の増減を調べる手法は、数学的にはdを無限小にすることで偏微分と呼ぶ。x,yを同時に無限小で微分するのではなく、xだけ、yだけ行うので（偏）微分と呼び、記号もd/dxではなく∂/∂xとなる。<br/>
ベクトル解析での偏微分は勾配（gradient：グラディエント）と呼ばれる。

<img src="https://latex.codecogs.com/svg.latex?\mathrm{grad}P(x,y,z)=\left[&space;\frac{\partial&space;P}{\partial&space;x},\frac{\partial&space;P}{\partial&space;y},\frac{\partial&space;P}{\partial&space;z}&space;\right&space;]" /><br />

別の書き方として∇（ナブラ）を使い

<img src="https://latex.codecogs.com/svg.latex?\nabla&space;P(x,y,z)=\frac{\partial&space;P}{\partial&space;x}\hat{x}&plus;\frac{\partial&space;P}{\partial&space;y}\hat{y}&plus;\frac{\partial&space;P}{\partial&space;z}\hat{z}"  /><br />

と書く場合もある。

## ナブラ
ナブラはベクトルの各要素に対し偏微分を行うという記号。位置(x, y, z)を位置ベクトルと考える。
* [ナブラ](https://ja.wikipedia.org/wiki/ナブラ)

位置(x, y, z)を位置ベクトルuとしたり、シグマ記号を使い

<img src="https://latex.codecogs.com/svg.latex?\nabla&space;P\vec{u}=\sum_{i=1}^n&space;\frac{\partial&space;P}{\partial&space;x_i}\hat{e}^{i}" /><br />

と書くものもあるが、意味は同じ。<br/>

同じように、先のPo関数を次のように、位置(x, y, z)を位置ベクトルu、障害物の位置(Xo, Yo, Zo)を位置ベクトルoとして書く場合もある。

<img src="https://latex.codecogs.com/svg.latex?P_o(\vec{u})=\frac&space;{1}{\left&space;\|&space;\vec{u}-\vec{o}&space;\right&space;\|}" /><br />

### ノルム
|| ||はノルム記号。ノルムの定義は複雑だが、ここではベクトルの大きさという意味で使用。単純に絶対値の記号| |を使う場合もある。以下はベクトルuの大きさを示す。

<img src="https://latex.codecogs.com/svg.latex?\left&space;|&space;\vec{u}&space;\right&space;|=\left&space;\|&space;\vec{u}&space;\right&space;\|=\sqrt{u_x^2&plus;u_y^2&plus;u_z^2}" /><br />

厳密にはベクトルの大きさを測る、2乗値の合計と平方根はユークリッドノルムと呼ばれるものなので、明示的に

<img src="https://latex.codecogs.com/svg.latex?\left&space;\|&space;\vec{u}&space;\right&space;\|_2=\sqrt[2]{u_x^2&plus;u_y^2&plus;u_z^2}" title="\left \| \vec{u} \right \|_2=\sqrt[2]{u_x^2+u_y^2+u_z^2}" /><br />

と書く場合もある。