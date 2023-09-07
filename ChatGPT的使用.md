感谢您使用我的插件。
- 本插件中提供了ChatGPT的功能，您可以通过点击机器人和ChatGPT进行交互，但是由于ChatGPT是付费的，所以我在默认代码控制了ChatGPT的Token数量。

当前设置为：`"MaxTokens": 200`

历史对话为10条往复的Context（上下文）5条包含自己说的：

例如：

`我：你好`

`AI：你好，有什么可以帮你`

`我：使命召唤是一个什么游戏？`

`AI：使命召唤是一个FPS游戏。`

以上对话是2条。

- 您可以通过[后台设置](https://www.live2dweb.com/Sites)将其修改为自己使用的Open AI API

目前支持Azure OpenAI和Open AI官方接口，可以使用`gpt-3.5-turbo` `GPT-3.5-Turbo-0613` 和 `GPT-4`

![image](https://github.com/jiangweifang/wp-live2d/assets/38683169/7ce6ce71-8814-44ac-9f0f-432ded2a4f83)

- Azure OpenAI 设置：
1. Api Key 和 Endpoint(节点)：
> 在Azure后台 Keys and Endpoint 中可以获取Key和Endpoint
> 
> 如下图所示Key可以二选一，Endpoint终结点是你这个实例的名称，而**不是**下面那个节点网址。
> 
> ![image](https://github.com/jiangweifang/wp-live2d/assets/38683169/a914ea54-47d2-4f38-bd0d-993742bd8c59)

2. Model Name(部署的模型名称)：
> 进入 https://oai.azure.com/portal/
> 
> 创建模型后可以在Deployments中看到Deployment Name
> 
> ![image](https://github.com/jiangweifang/wp-live2d/assets/38683169/33fb36d2-12f6-4852-b328-cf6bbe957184)
> 
> 将此名称放入Model Name(部署的模型名称)中即可。
> 
> ![image](https://github.com/jiangweifang/wp-live2d/assets/38683169/4c6986d8-4592-4680-8732-4ea99984b4e5)

3. Version(版本)：请参阅 https://learn.microsoft.com/zh-cn/azure/ai-services/openai/concepts/models#update--deploy-models-via-the-api
> 目前所示的最新版本为`2023-05-01`可以填写此固定值。

