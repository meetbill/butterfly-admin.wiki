Welcome to the butterfly-admin wiki!

jsonp接口（callback参数作为func名）
# Tips
使用 nav 模拟 tab
```
在标准的 tabs 组件中，当你点击切换时，amis 只是在当前页面隐藏旧内容、显示新内容。URL 通常不会变，或者只变 # 后面的部分。

而利用 nav 插件模拟的效果是：
视觉上：通过 CSS 样式（如 b-l b-b b-r 边框线）将底部的 wrapper 与顶部的 nav 连在一起，看起来像是一个完整的 Tab 组件。
逻辑上：当你点击“选项卡 2”时，amis 会触发一次页面路由跳转。
持久化：因为每个 Tab 都有独立的 URL，你可以直接把 .../tab2 的链接发给同事，他打开后直接就是选项卡 2 的内容，而不需要先进入主页再手动点击。
```

# 传送门
* [用Fastapi结合AMIS实现个后台管理框架 - fastapi-amis-webframe](https://my.oschina.net/ykbj/blog/4961904)
* [【JSON2WEB】10 基于 Amis 做个登录页面login.html](https://blog.csdn.net/html5builder/article/details/136911096)
* [登录按钮](https://github.com/baidu/amis/issues/2977)
