## 1. 

特性: 在定序器里控制后期材质时，不需要创建 材质参数集

1.在材质中使用 [Post1] [Post2] [Post3] 三个Vector, 作为 [传递参数 ]

或者 在轨道中修改Name. 以匹配 材质中要控制的Vector参数，默认是Post1~3

![image](https://github.com/user-attachments/assets/8282ff9c-4df4-4f3b-b77e-726687e0e158)



## 2. 创建轨道

方法1. 直接拖拽PostProcess盒子到定序器，如果赋予了材质实例，它会自动创建材质轨道. 必须是材质实例！！

![image](https://github.com/user-attachments/assets/383ef716-a625-4108-8f77-552feb525409)



方法2. 点击 PostProcess 右侧的 +号，选择材质实例.
![image](https://github.com/user-attachments/assets/b6f88148-6d5e-4476-b811-0764e78e0817)


创建后就可以K帧了
![image](https://github.com/user-attachments/assets/961c2f83-4e66-409b-ad50-bc1f6e8996b5)

## 3.自定义参数名称

![image](https://github.com/user-attachments/assets/62c2b736-7437-43f7-87c1-ee49bd6828d1)



## 4. Modify Code

后期材质很复杂，3个Vector参数不够用？ 

修改插件，相关代码已经预留好了，只需要 删掉注释，解放代码 就能添加一个新的参数.

![image](https://github.com/user-attachments/assets/15bd5fe1-2b6b-4f1d-b278-35300729edf5)
![image](https://github.com/user-attachments/assets/f6f3d771-539a-4561-b8df-e9e1d6234065)
![image](https://github.com/user-attachments/assets/b9b4be7e-5810-44aa-9338-dbc47ec8bb56)
![image](https://github.com/user-attachments/assets/f9fd9e5d-059d-4c01-a5b4-819f3f8dc141)



