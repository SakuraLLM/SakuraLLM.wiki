# Sakura部署教程-llama.cpp一键包部署教程

> Source：[Sakura模型本地部署教程](https://books.fishhawk.top/forum/656d60530286f15e3384fcf8)

Sakura模型要求较高的计算资源。如果你有一张性能强劲的NVIDIA显卡，那将是最佳选择。然而，如果没有这样的显卡，你也可以选择在拥有足够大内存的电脑上部署Sakura模型，代价是相当缓慢的翻译速度（十分之一左右）。

目前只提供NVIDIA显卡的教程，AMD的朋友暂时只能各凭本事了。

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

1. 从这个[下载链接](https://1drv.ms/f/s!AjPIUNMWbIi0gU_eT41gJ6RAayk0)处根据你的部署方式选择一个压缩包下载：

  - **NVIDIA显卡部署**：
    - 先试试`sakura-launcher-cublas12-b1954.zip`
    - 如果CUDA版本不支持，就换`sakura-launcher-cublas11-b1954.zip`，或者更新显卡驱动。

  - **CPU部署**：查看你的CPU支持的指令集（查看方式参考附录），根据指令集支持情况在下面三个中选择一个下载：
    - `sakura-launcher-avx-b1954.zip`
    - `sakura-launcher-avx2-b1954.zip`
    - `sakura-launcher-avx512-b1954.zip`

    当然也可以选择都试一遍。

2. 解压下载的压缩包到文件夹。解压完之后会有个sakura-launcher开头的文件夹，里面有个叫做llama的文件夹和一些启动脚本。

3. 下载模型

|   发布时间-底模-参数量-版本  | GGUF量化模型 | 镜像网站(如左侧一列的无法访问/下载)
|:-------:|:-------:|:-------:|
| 20240111-Qwen-14B-v0.9 | 🤗 [Sakura-13B-LNovel-v0.9b-GGUF](https://huggingface.co/SakuraLLM/Sakura-13B-LNovel-v0.9b-GGUF) | 🤗 [Sakura-13B-LNovel-v0.9b-GGUF](https://hf-mirror.com/SakuraLLM/Sakura-13B-LNovel-v0.9b-GGUF) |
| 20240116-Qwen-7B-v0.9 | 🤗 [Sakura-7B-LNovel-v0.9-GGUF](https://huggingface.co/SakuraLLM/Sakura-7B-LNovel-v0.9-GGUF) | 🤗 [Sakura-7B-LNovel-v0.9-GGUF](https://hf-mirror.com/SakuraLLM/Sakura-7B-LNovel-v0.9-GGUF) |
| 20240213-Qwen1.5-14B-v0.9 | 🤗 [Sakura-14B-Qwen2beta-v0.9-GGUF](https://huggingface.co/SakuraLLM/Sakura-14B-Qwen2beta-v0.9-GGUF) | 🤗 [Sakura-14B-Qwen2beta-v0.9-GGUF](https://hf-mirror.com/SakuraLLM/Sakura-14B-Qwen2beta-v0.9-GGUF) |
| 20240214-Qwen1.5-1.8B-v0.9.1 | 🤗 [Sakura-1B8-Qwen2beta-v0.9.1](https://huggingface.co/SakuraLLM/Sakura-1B8-Qwen2beta-v0.9.1-GGUF) | 🤗 [Sakura-1B8-Qwen2beta-v0.9.1](https://hf-mirror.com/SakuraLLM/Sakura-1B8-Qwen2beta-v0.9.1-GGUF) |
| 20240303-Qwen1.5-14B-v0.10pre0 | 🤗 [Sakura-14B-Qwen2beta-v0.10pre0-GGUF](https://huggingface.co/SakuraLLM/Sakura-14B-Qwen2beta-v0.10pre0-GGUF) | 🤗 [Sakura-14B-Qwen2beta-v0.10pre0-GGUF](https://hf-mirror.com/SakuraLLM/Sakura-14B-Qwen2beta-v0.10pre0-GGUF) |

从表格中选择一个版本打开链接，里面后缀名是gguf的就是模型文件。例如`sakura-13b-lnovel-v0.9b-Q4_K_M.gguf`，就是4bit量化模型。下载完后放在sakura-launcher文件夹里面。你也可以下载多个模型文件，启动脚本可以输入数字选择启动哪个。**不要修改模型名字。**

5. 双击对应的脚本启动服务器。CPU部署请双击`启动Sakura服务器-CPU.bat`，NVIDIA显卡部署请双击`启动Sakura服务器-N卡.bat`。

好的，如果一切顺利，你将看到一个黑乎乎的窗口弹出。这表示Sakura服务已成功启动，其默认地址为`http://127.0.0.1:8080`。如果你需要关闭Sakura服务，只需关闭该窗口即可。

## 测试和使用Sakura模型进行翻译

**Sakura服务启动成功后，请不要关闭该窗口。**

接下来，前往[Sakura工作区](https://books.fishhawk.top/sakura-workspace)，点击"添加Sakura翻译器"，链接输入`http://127.0.0.1:8080`，确保`LlamaApi`开关是打开的，然后点击添加。添加完成后，点击进行测试。如果一切顺利，将显示翻译的结果。

测试成功后，你可以使用Sakura翻译小说了。在文件翻译里面点击排队即可添加Sakura任务，然后在Sakura工作区点击启动即可启动翻译器，翻译器会按顺序翻译任务队列里的小说。

## 附录：如何卸载部分模型到CPU？

如果你的Nvidia显卡显存不够大，无法加载整个模型，可以试试卸载部分模型到CPU。

- 相比于纯Nvidia显卡部署，速度更慢，但是显存要求更低。
- 相比于纯CPU部署，有可能速度更快，但不一定，取决于相关硬件。

具体步骤如下：

- 按照Nvidia显卡部署完成前述教程。
- 右键点击`启动Sakura服务器-N卡.bat`，并选择`编辑`。在打开的文件中，你会找到一行代码`set ngl=999`。这里的ngl代表部署在GPU上的模型层数，999表示全部都部署在GPU上。
- Sakura模型总共有43层，因此ngl可以设置为0~43之间的数。以25为例，将这行代码修改为`set ngl=25`，即可将剩余层数卸载到CPU上。你可以根据需要尝试不同的数值，找到既不会导致显存溢出，同时翻译速度最快的数字。