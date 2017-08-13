# 设置`Leancloud`
进入`Leancloud`>选择你的评论所存放的`应用`>设置>`邮件模板`，按下图设置好`用于重置密码的邮件主题`>然后`保存`:  
![](https://ws1.sinaimg.cn/large/006qRazegy1fiht7mk8cqj311y0di0uj.jpg)
[如果看不到图片请点击这里](https://ws1.sinaimg.cn/large/006qRazegy1fiht7mk8cqj311y0di0uj.jpg)
> **注**：请注意修改链接为你的`博客`或者`网站首页`。
```html
<p>Hi, {{username}}</p>
<p>
你在 {{appname}} 的评论收到了新的回复，请点击查看：
</p>
<p><a href="你的网址首页链接" style="display: inline-block; padding: 10px 20px; border-radius: 4px; background-color: #3090e4; color: #fff; text-decoration: none;">马上查看</a></p>
```

# 初始化`Valine`
设置`Valine`的`notify`为`true`即可打开邮件提醒。`v1.1.4-rc`以后的版本支持。
> **注**：发送次数过多，可能会暂时被Leancloud 屏蔽邮件发送功能
```html
<script src="//cdn1.lncld.net/static/js/3.0.4/av-min.js"></script>
<script src="./dist/Valine.min.js"></script>
```
```js
//
var valine = new Valine({
    av: AV,
    notify: true, // 邮件提醒
    verify: true, // 验证码
    el: '.comment',
    app_id: '3GiiCyXCrGbOIH3EelCfJ6yw-gzGzoHsz',
    app_key: 'iuneD4hXPQImdHQSRE0aOcRF',
    placeholder: 'ヾﾉ≧∀≦)o来啊，快活啊!'
})
```
> **注**：开启`邮件提醒`会默认开启`验证码`选项。

好了，赶紧去试试吧。