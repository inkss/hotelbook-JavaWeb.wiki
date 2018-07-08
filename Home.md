## 部署注意事项

* Tomcat 版本必须在 9 之上（含）

* 使用了 MD5 加密密码，发现在 JDK9 以上似乎一些 API 有所更改。

* 访问地址必须为 http://localhost:8080/hb

* 数据库的密码在 c3p0 的配置文件中自行修改

---

> 原因： cookie 中含有中文字段，在低版本的服务器上似乎不被支持。 
>
> 地址因设计原因，有五个字段存存在了写死固定值

---

遗漏的运行截图：

![登录](http://wx1.sinaimg.cn/large/e1b09291ly1ft2jazdi77j218s0o53z8.jpg)

![首页](http://wx2.sinaimg.cn/large/e1b09291ly1ft2jb4cp6sj218s0o5b29.jpg)

![客房预定](http://wx2.sinaimg.cn/large/e1b09291ly1ft2jb7f60bj218s0o5q4n.jpg)

![数据查询](http://wx2.sinaimg.cn/large/e1b09291ly1ft2jbagbwdj218s0o5n9c.jpg)

![系统设定](http://wx4.sinaimg.cn/large/e1b09291ly1ft2jbdl03ij218s0o5ama.jpg)