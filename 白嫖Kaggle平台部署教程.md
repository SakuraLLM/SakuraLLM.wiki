# Kaggle平台白嫖T4\*2/P100\*1显卡部署Sakura模型教程

### 0. 你需要有一个[ngrok平台](https://ngrok.com/)的账号，以用来内网穿透。

打开ngrok的[官网](https://ngrok.com/)，点击注册。如果已经有账号了，那么可以直接点击登录，并跳过这一步。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/89c4e56f-aa7b-4841-84ee-799330c56dc4)

注册流程和下面kaggle的注册流程差不多，填写用户名/邮箱/密码，接收验证码进行验证等等。注册成功后，进入dashboard页面的[Your AuthToken页面](https://dashboard.ngrok.com/get-started/your-authtoken)

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/d721388c-22e8-4797-8907-c87ca9cbced2)

进入这个页面后，直接点击右侧的copy，复制token

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/19427884-fa65-4a03-86fb-c56c24d9f7a5)

好的，记录下这个token，后面会用到。

### 1. 首先，打开Kaggle的官网 https://kaggle.com ，点击注册。如果已经有账号了，可以直接登录，跳过下面的注册环节。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/758bc708-4f34-4a04-9d28-15a9be46c680)

### 2. 选择你想用哪种方式注册。哪种都可以，这里以用邮箱注册为例。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/c18b9916-2a89-45d6-8941-15eda0a804d4)

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/3f62bee5-d90c-4714-bb9c-f79f8611441a)

### 3. 然后可以看到下面的页面，直接点击I agree

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/8ba6ce62-c2ca-4764-b87e-a798560df68f)

### 4. 从你填写的注册邮箱处查看kaggle发的验证邮件，将验证码填入，并点击Next

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/58e158ad-a402-48cc-a531-b09a27296ea0)

### 5. 好了，如果你看到他跳转到了主页面，那说明你注册成功了。接下来，你需要打开这个[链接](https://www.kaggle.com/kernels/welcome?src=https://github.com/Isotr0py/SakuraLLM-Notebooks/blob/main/Sakura-13B-Galgame-Kaggle-llama.cpp.ipynb)。（注：这里默认使用了llama-cpp-python模型和后端的脚本，如果你需要使用autogptq模型和后端进行推理，那么请点击这个[链接](https://www.kaggle.com/kernels/welcome?src=https://github.com/Isotr0py/SakuraLLM-Notebooks/blob/main/Sakura-13B-Galgame-Kaggle-ChatGPTQ.ipynb)）

### 6. 此时，我们仍需要继续进行几步操作才能正常运行。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/9818fd4e-b427-4ab8-8250-3a9afb485b6a)

这时会弹出一个认证手机号的窗口，中国大陆的+86手机号就能绑定，所以直接绑定手机号即可。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/09833ca6-c0b9-4767-8900-2bd9263b9259)

上述操作完毕后，需要到手机上查看验证码短信，将验证码填入后，点击Verify。

如果成功了，就会出现下面的页面，这时点击close，回到之前的页面。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/e81cc394-543b-4648-b2ef-23fee75c7e03)

### 7. 之前点击close后，弹出的窗口消失，我们又回到了之前的页面。如果上述步骤均成功，我们会发现右侧的Notebook options栏里多了一项ACCELERATOR，下方也多了一个INTERNET。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/798f784e-a094-48b4-b506-0bcac2483d0d)

点击ACCELERATOR，会出现几个选项。这里我们直接使用`GPU T4 x2`。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/c2364b5c-82ec-45ac-8654-95a441300019)

这时会弹出一个确认窗口，点击Turn on GPU T4 x2即可。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/8f013408-905c-42c5-8f5c-9e53688fddc7)

此时我们可以看到目前账号具有的免费额度30小时，以及已经使用的额度。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/c4296a5f-d3bc-471e-a37a-07eba8499c40)

### 8. 然后我们看之前说的INTERNET选项

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/c6475421-d344-4c1c-a629-07b102e3df7f)

点击按钮，将其打开。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/8e2deebb-340c-46d8-9f7a-0cbd415c7af5)

### 9. 上述步骤均完成后，点击图中箭头指示的开始按钮。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/fc68b397-fdde-4dbc-95af-14d6a1d2bf84)

耐心等待，直到下图箭头所指的图标又变回上图的图标，表示这一栏的命令已经执行完毕了。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/1c01cc33-8773-4b22-8bdd-3f99ca4926fe)

在这个执行过程中，如果你看到了这个报错，请直接无视，这不会有影响。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/15bec82d-428e-49c5-94bd-4cbf8e8c9ac3)

### 10. 现在我们执行第二个格子。但在执行之前，我们需要先进行一点配置。

下图中框起来的两行就是我们需要配置的两行。第一行是第0步时我们拿到的token，填到双引号之间。第二行是模型的名字，推荐使用`sakura-13b-lnovel-v0.9.0pre3-Q6_K`。当然这一项有很多选择，可以是`sakura-13b-lnovel-v0.9-Q4KM_awq4bit`, `sakura-13b-lnovel-v0.9-Q5_K_M`(更快，但效果可能稍差，但差得并不多)，也可以是`sakura-13b-lnovel-v0.9-Q8_0`(更慢，但效果可能稍好，但实测差不多)。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/43c942fc-a139-4e0c-9d11-ec25d51623e9)

### 11. 如果你已经配置完上述步骤，那么接下来就可以点击格子左上方的启动按钮。

点击后，log的第一行会出现一个address：xxxx，将后面的链接复制出来。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/6a2dffec-7faf-43ba-b3e4-542077ba5f28)

这时，程序仍然在启动中，还不能正常使用。我们需要等待模型下载完毕，程序启动完毕，之后才可以使用。

如果log输出了下图红框里的内容，那么程序就启动完毕了。此时上面的链接就是Sakura API。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/6583b7eb-2afb-406d-b0a4-726dfb45524b)

### 12. 启动完毕后，我们可以将Sakura API放入支持Sakura模型的项目进行使用。

#### 其一：[轻小说机翻机器人网站](https://books.fishhawk.top/)

在添加翻译器页面，将上面的Sakura API链接填到"链接"栏里，如下图所示。

![image](https://github.com/SakuraLLM/Sakura-13B-Galgame/assets/56287117/3c9d95e4-a5cb-446d-bc7c-88eed1171014)

