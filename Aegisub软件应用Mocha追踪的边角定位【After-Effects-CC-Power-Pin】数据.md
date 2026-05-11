## 一、背景

在Aegisub软件里我们使用摩卡追踪数据时，基本是依赖Aegisub-Motion这个插件，而这个插件只支持Mocha的变换数据【After Effects Transform Data [position, scale and rotation]】，不支持摩卡的边角定位数据。虽说变换数据已经可以应对大多数的场景，但处理一些大视角的场景时，效果就有点不尽人意了。而边角定位可以很好的处理大视角场景。

## 二、效果对比

下面我们通过实例来对比一下两种数据在处理相同场景时的效果。

### 1. 变换数据

“汽车影院”这几个字会随着视角的不同，左右漂移，下面素材的视角还不算太大，视角越大越严重。

<img width="960" height="540" alt="变换数据效果" src="https://github.com/user-attachments/assets/0394db50-d4ac-4e03-a0a2-087323d2326e" />

### 2. 边角定位数据

可以明显的改善左右漂移的情况。

<img width="960" height="540" alt="边角定位效果" src="https://github.com/user-attachments/assets/754e7b70-4047-49da-8a1e-a0ac0e47c974" />

## 三、边角定位的追踪和应用

### 1. 追踪方法

边角定位追踪和变换数据追踪基本是一样的，唯一不同的是要勾选**透视**。如图：

<img width="698" height="206" alt="勾选透视" src="https://github.com/user-attachments/assets/e0267403-4b26-40e2-a2a2-ab4fa0483d07" />

导出数据时选择After Effects CC边角定位【After Effects CC Power Pin】

<img width="446" height="147" alt="导出选项" src="https://github.com/user-attachments/assets/e5d7251c-8080-4067-b1bb-9c5d846a7bcc" />

下图是摩卡中英数据名称对比：

<img width="427" height="144" alt="中英对比1" src="https://github.com/user-attachments/assets/c2b16422-bb60-492a-80d2-b1b4619711d0" />

<img width="427" height="147" alt="中英对比2" src="https://github.com/user-attachments/assets/fcd006f1-1050-41b2-a037-48d6dff5ef7f" />

### 2. Aegisub版本说明

我使用的Aegisub版本是**B大**的修改版，这个版本内置了对After Effects CC边角定位数据的应用，同时也内置了变换数据的应用，非常方便。

<img width="611" height="463" alt="版本界面" src="https://github.com/user-attachments/assets/02030789-1f5a-43ad-8fe5-9ab13eccf82e" />

点击应用即可。其他的一些选项就不介绍了，可以自己尝试一下。

<img width="377" height="482" alt="应用选项" src="https://github.com/user-attachments/assets/9d611549-1c8e-48bf-82ff-3964d9fb3640" />

[视频教程](https://www.bilibili.com/video/BV1445t6bE3m/)