基本思想就是利用geometry proxy 来模拟计算对cubemap的实际采样方向,通常这个geometry proxy 是个box或者sphere.

需要注意的是 influence volume 和 geometry proxy,两者可能某些情况下大小一致, 不过大多数使用情况下覆盖范围是不一样的, 不能偷懒用一个box或者sphere代替

### 参考
图片丰富 代码详细 https://seblagarde.wordpress.com/2012/09/29/image-based-lighting-approaches-and-parallax-corrected-cubemap/