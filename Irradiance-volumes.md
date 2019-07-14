![](https://github.com/nustxujun/Portable/blob/master/img/sh_iv.png)

1.球谐系数可以使用Texture3D来保存, 获取数值时,可以很方便的利用线性采样来插值. 3阶需要用到3x9个float, 也就是7张float4的texture3d. 这种方法很适合均匀分布的irradiance volumes.



### 参考
[Irradiance Volumes for Games](https://github.com/nustxujun/Portable/blob/master/ref/Irradiance%20Volumes%20for%20Games.pdf)