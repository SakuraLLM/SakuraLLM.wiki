# Sakura部署教程-llama.cpp一键包部署教程

> Source：[Sakura模型本地部署教程](https://books.fishhawk.top/forum/656d60530286f15e3384fcf8)

Sakura模型要求较高的计算资源。如果你有一张性能强劲的NVIDIA显卡，那将是最佳选择。然而，如果没有这样的显卡，你也可以选择在拥有足够大内存的电脑上部署Sakura模型，代价是相当缓慢的翻译速度（十分之一左右）。

## 什么是量化等级

Sakura模型提供了多个量化等级的模型文件。总的来说量化等级越低，模型越小，速度越快，质量损失越大。

作为参考，以0.9版本为例，不同量化等级的Sakura模型占用显存如下表所示（注意此处为GGUF量化模型，与AutoGPTQ量化模型不同）：

|  模型量化类型  | 模型大小 | 推荐显存大小 |
|:-------:|:-------:|:-------:|
| fp16 | 26.3G | 超出游戏显卡显存范围 |
| Q8_0 | 14G | 24G |
| Q6_K | 11.4G | 20G |
| Q5_K_M | 10.1G | 16G |
| Q4_K_M | 8.8G | 16G |
| Q3_K_M | 7.2G | 16G |
| Q2_K | 6.1G | 12G |

在选择合适的量化等级时，请考虑你的显卡的显存情况，显存不足可能导致翻译速度严重下降。此外，请注意你的显卡上可能同时运行有其他程序，比如桌面环境或小红车，它们也会占用一定的显存资源。

## 开始部署llama.cpp server

1. 下载Sakura GUI启动器，将exe文件放进sakura文件夹。感谢[@PiDanShouRouZhouXD](https://github.com/PiDanShouRouZhouXD)开发。[下载链接](https://github.com/PiDanShouRouZhouXD/Sakura_Launcher_GUI/releases)。

2. 双击运行Sakura GUI启动器。

3. 进入下载页面，根据说明选择适合的llama.cpp和sakura模型下载。

4. 进入运行Server页面，点击"运行"。

如果一切顺利，会弹出一个黑色的窗口。这说明Sakura服务已成功启动，其默认地址为 http://127.0.0.1:8080。如果你需要关闭Sakura服务，只需关闭黑色窗口即可。

## 测试和使用Sakura模型进行翻译

**Sakura服务启动成功后，请不要关闭该窗口。**

接下来，前往[Sakura工作区](https://books.fishhawk.top/sakura-workspace)，点击"添加Sakura翻译器"，链接输入`http://127.0.0.1:8080`，确保`LlamaApi`开关是打开的，然后点击添加。添加完成后，点击进行测试。如果一切顺利，将显示翻译的结果。

测试成功后，你可以使用Sakura翻译小说了。在文件翻译里面点击排队即可添加Sakura任务，然后在Sakura工作区点击启动即可启动翻译器，翻译器会按顺序翻译任务队列里的小说。

更详细的使用教程参见[Sakura Launcher GUI 用户手册](https://github.com/PiDanShouRouZhouXD/Sakura_Launcher_GUI/blob/main/Sakura%20Launcher%20GUI%20%E7%94%A8%E6%88%B7%E6%89%8B%E5%86%8C.md)。