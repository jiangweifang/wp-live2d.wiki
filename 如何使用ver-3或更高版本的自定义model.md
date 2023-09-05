- 感谢您的使用，在这段时间里，我看到很多用户问我如何使用Live2D Cubism v3或以上版本(现在已经是4.x快到5了)的朋友问我如何使用他们自己制作的模型。
- 本wiki是给您演示如何使用这种模型。

1. 首先：请付费。由于Live2D株式会社要求在使用其扩展时必须付费使用，本人（个人开发者）和Live2D株式会社签订了长期合约，按照其要求提供正版的插件。
> [关于ChatGPT，可以参考此wiki](https://github.com/jiangweifang/wp-live2d/wiki/ChatGPT%E7%9A%84%E4%BD%BF%E7%94%A8)

> 付费后，请确保完整的登录了Wordpress后台，以便Token的正常通讯。

> ![image](https://github.com/jiangweifang/wp-live2d/assets/38683169/660fe016-60f8-4044-8725-eda3e7c7266e)

2. 请正确的上传您自己制作的Live2D模型，通过B站各位UP主模型制作教学，您可以得知以下信息。

> 1. 文件清单（*.model3.json）：您需要确保上传Live2D模型后可以正确的访问文件清单。
>> - 文件清单的路径不可以为中文；
>> - 如果您的站点处于https状态，您需要保证文件清单及其全部文件都保持在https状态下，否则会出现跨域异常；

> 您可以将您做好的模型文件夹上传到您站点的目录，使用Nginx反向代理来给它指定一个二级域名，也可以上传到wordpress的路径中，但是由于wordpress的自我保护（Url Rewrite），您需要找到一个更准确的上传地址才可以直接访问到此模型及其清单文件。

> 如果您没有办法找到正确的存放位置，您可以保存到插件目录下的model文件夹中，如果您没有这个文件夹，可以创建一个，它看起来像是这样：
> ![image](https://github.com/jiangweifang/wp-live2d/assets/38683169/ad083ff3-e4f3-4d4a-b1b1-8ff19990e4a3)

> 保存好之后，您就可以获得这个路径，例如：https://[您的域名]/wp-content/plugins/live-2d/model/[模型名称]/[模型名称].model3.json 

> **【推荐方法】** 您也可以将模型上传至阿里云OSS 或者腾讯云COS，以保证版权不被侵害。

> 当然，您可能有更好的办法，比如放到Github中，这样也可以，例如：https://raw.githubusercontent.com/Live2D/CubismWebSamples/develop/Samples/Resources/Mao/Mao.model3.json
或者https://cdn.jsdelivr.net/gh/live2d/CubismWebSamples@develop/Samples/Resources/Mao/Mao.model3.json
> 但是即使您使用jsdelivr，仍然会被指向原始地址，所以在大陆地区不建议这样使用。

> 2. 请将您得到的路径复制到后台API部分:

> ![image](https://github.com/jiangweifang/wp-live2d/assets/38683169/a0a5293a-4698-4b7b-97c1-d8c3d815bffd)

> 使用您自己的模型将会导致前台无法切换模型，请在后台设置关闭那两个按钮。

> 3. 模型皮肤（材质）：您需要控制您的模型材质，不要过大，建议到2048即可，否则加载模型的时间会很长。

2. 安全问题：
> 1. 请自行保证自己模型的版权，您可以通过上传到阿里云OSS 或者腾讯云COS通过防盗链和跨域保护来保证自己的模型不被盗用。
> 2. 创意工坊目前不支持自行上传，因为我不能通过开源代码保护您的版权。

- 如果有什么问题可以提交Issues 或者加我QQ 我会继续补充文档内容。