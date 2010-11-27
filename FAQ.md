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

---
参考来源：<https://babel2.jottit.com/> 