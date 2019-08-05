![](https://github.com/nustxujun/Portable/blob/master/img/vl.png)

![](https://github.com/nustxujun/Portable/blob/master/img/vl2.png)

流程上没什么可说的, 拷贝代码就可以了. 但是要想理解代码就得先理解理论知识

### 问题
1. 步进采样数量多了影响性能, 降低采样数量的同时, 不用说 还是一套 downsample + jitter + filter 套餐(上面两图都把采样开到最大...看看就好了..).

2. 利用texture3d来保存一些信息来加速运算, 这个霜寒有实现,有时间可以看看实现一套.

3. 雾本身应该还受间接光的影响, 这样在直接光照不到的地方不至于一片黑
### 参考
[基于物理的大气渲染](https://note.youdao.com/ynoteshare1/index.html?id=89011e8600970e6357432eb0f8b6792b&type=note)

[实现参考](https://www.shadertoy.com/view/XlBSRz)