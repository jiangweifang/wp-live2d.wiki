感谢您使用Live2D Web Canvas！

关于：[如何配置V3或更高版本的自定义模型](https://github.com/jiangweifang/wp-live2d/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8ver-3%E6%88%96%E6%9B%B4%E9%AB%98%E7%89%88%E6%9C%AC%E7%9A%84%E8%87%AA%E5%AE%9A%E4%B9%89model)

关于：[ChatGPT的使用](https://github.com/jiangweifang/wp-live2d/wiki/ChatGPT%E7%9A%84%E4%BD%BF%E7%94%A8)。

关于：[V3或更高版本的自定义模型的触摸区域](https://github.com/jiangweifang/wp-live2d/wiki/ver3%E6%88%96%E6%9B%B4%E9%AB%98%E7%89%88%E6%9C%AC%E7%9A%84%E8%A7%A6%E6%91%B8%E5%8C%BA%E5%9F%9F)

关于：[自己搭建一个旧版模型服务器](https://github.com/fghrsh/live2d_api)

注意事项：

1. 请自行保护模型版权，我将会在2.0版本升级到可以防盗用的版本，在那之前，创意工坊不提供上传功能。

2. 您可以通过上传到阿里云OSS 或者腾讯云COS通过防盗链和跨域保护来保证自己的模型不被盗用。

3. 您需要控制您的模型材质，不要过大，建议到2048即可，否则加载模型的时间会很长。

4. moc3的缩放比例可能会比较小，所以您需要将模型缩放比例调整至合适大小，建议2.0，我没有进行控制是因为如果我在代码中写入2.0，其计算方式将会x2 ，例如1.1 实际计算结果将会是2.2。

5. 请务必保证您的Wordpress REST API (rest_route) 可以被正常访问，如果你在保存时出现异常，请检查您的站点是否将Wordpress REST API设置白名单，如果是Cloudflare用户，很有可能出现这种情况。

6. 使用CDN加速的朋友请注意，更新插件后记得刷新CDN加速缓存

7. live2d.js 无需JS压缩，如果压缩后出现错误，请自行查看是否已排除。

8. 内网用户，请使用公网IP访问您的网站，并配置好域名，可以是花生壳免费域名。本地测试，插件无法保存。

9. 您可以在[nizima](https://nizima.com/) 中购买到正版MOC3模型。

10. 您可以在官方 [https://www.live2d.jp/](https://www.live2d.jp/showcase/live2dwebcanvas/) 中看到我的插件介绍。

11. 更新日志将会于https://weibo.com/nagatosaki 或[bilibili](https://space.bilibili.com/70444) 更新。

12. 付费后如果没有反应请及时联系我的QQ：85838607， 我会尽快给你解决