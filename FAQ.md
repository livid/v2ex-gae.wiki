#FAQ （中文）#

* 为什么不能用中文用户名？

    可以添加个昵称字段。目前没有完整解决方案。

* 怎样在帖子中添加图片？

    使用在线图片服务，然后将网址直接粘贴即可，注意网址的前后在粘贴的时候要留空格。  
    目前支持的图片服务：  
    <http://img.ly/>  
    <http://getcloudapp.com/>
      
* 怎样使用 Gravatar 头像？

    看 v2ex/templatetags/filters.py
    可以把这个文件中的 def avatar 改成 def oldavatar，然后把 def gravatar 改成 def avatar 就可以开始用 gravatar 了。

* 节点导航要怎么设置？

    首先设置节点的“节点开放分类”，然后再“主页分类”中添加那个分类。
    
* cl.ly的图片怎么不能显示？

    在cl.ly中选择长链接。

* 为什么帖子中的链接没有被解析？

  请在半角字符与全角字符间加空格。链接两端加空格。

* 页面尾端导航怎么修改？

  目前修改比较麻烦，在将来的版本中会整合到迷你站中，并在后台添加相应功能。（2.40RC1）

* 为什么手机上不能注册？

 Mobile界面没有验证码，可以手动加上。此bug还未修复。

* 怎样添加发帖快捷键 ctrl+enter ？

 可以使用 tab+enter 。

* 更新到2.4.1后，后台链接消失？

 进入 Datastore Viewer，找到你自己的账户，将其 level 修改为 0 http://v2ex.appspot.com/t/5610

* 为何搜索无法使用？

 目前搜索组件还不完善，无法开源使用。 http://v2ex.appspot.com/t/3324

* 使用 忘记密码 功能后报错？

 你需要在 main.py 里查找替换 v2ex.livid@gmail.com 这个字符串，换成你自己上传 PB2 的那个 Gmail 帐号。 http://www.v2ex.com/t/8840
---
参考来源：<https://babel2.jottit.com/> 