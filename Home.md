# ポテンシャル法
障害物を避けながら、指定されたゴール地点に到達する軌道を決定するために用いられる手法の１つ。

障害物、ゴール、それぞれが持つポテンシャルによって場を重み付けし、勾配の発生した空間を移動させることで軌道を決定する。

<img src="https://latex.codecogs.com/svg.latex?P_o(x,y,z)=\frac{1}{\sqrt{(x-x_o)^2&plus;(y-y_o)^2&plus;(z-z_o)^2}}" /><br />

<img src="https://latex.codecogs.com/svg.latex?P_d(x,y,z)=-\frac{1}{\sqrt{(x-x_d)^2&plus;(y-y_d)^2&plus;(z-z_d)^2}}" /><br />

<img src="https://latex.codecogs.com/svg.latex?P(x,y,z)=(\sum_{o}w_oP_o)&plus;w_dP_d" /><br />

<img src="https://latex.codecogs.com/svg.latex?\mathrm{grad}P(x,y,z)=\left[&space;\frac{\partial&space;P}{\partial&space;x},\frac{\partial&space;P}{\partial&space;y},\frac{\partial&space;P}{\partial&space;z}&space;\right&space;]" /><br />

<img src="https://latex.codecogs.com/svg.latex?\nabla&space;P(x,y,z)=\frac{\partial&space;P}{\partial&space;x}\hat{x}&plus;\frac{\partial&space;P}{\partial&space;y}\hat{y}&plus;\frac{\partial&space;P}{\partial&space;z}\hat{z}"  /><br />

<img src="https://latex.codecogs.com/svg.latex?\nabla&space;P\vec{u}=\sum_{i=1}^n&space;\frac{\partial&space;P}{\partial&space;x_i}\hat{e}^{i}" /><br />

<img src="https://latex.codecogs.com/svg.latex?P_o(\vec{u})=\frac&space;{1}{\left&space;\|&space;\vec{u}-\vec{o}&space;\right&space;\|}" /><br />

<img src="https://latex.codecogs.com/svg.latex?\left&space;|&space;\vec{u}&space;\right&space;|=\left&space;\|&space;\vec{u}&space;\right&space;\|=\sqrt{u_x^2&plus;u_y^2&plus;u_z^2}" /><br />

<img src="https://latex.codecogs.com/svg.latex?\left&space;\|&space;\vec{u}&space;\right&space;\|_2=\sqrt[2]{u_x^2&plus;u_y^2&plus;u_z^2}" title="\left \| \vec{u} \right \|_2=\sqrt[2]{u_x^2+u_y^2+u_z^2}" /><br />