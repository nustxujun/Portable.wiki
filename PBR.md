### 参考
* [理论知识](https://learnopengl.com/PBR/Theory)
* [参考代码](https://learnopengl.com/PBR/Lighting)
* IBL [漫反射](https://learnopengl.com/PBR/IBL/Diffuse-irradiance) [镜面反射](https://learnopengl.com/PBR/IBL/Specular-IBL)


1. 在法线分布函数中 roughness 如果等于零就会导致除0, 在传入前需要处理
2. [关于光的衰减](https://imdoingitwrong.wordpress.com/2011/01/31/light-attenuation/),主要是点光源和聚光灯,两者都有范围限制,除去正常光线衰减,还需要在边界衰减掉