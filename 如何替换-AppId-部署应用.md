1、替换掉appId和appKey
```
AVOSCloud.initialize(this, publicId,
        publicKey);
```
卸载掉原来的LeanChat，避免包名一致，用原来的系统的数据。

2、在手机上，自行注册一个用户

3、 初始化数据表

请创建下面几个表(Class)，创建表即可，不用设置字段。
```
AddRequest
Avatar
UpdateInfo
```

还可以查看该项目的表结构，请以公共账号登录 [leancloud.cn](https://leancloud.cn) ，账号/密码：leancloud@163.com/Public123 ，选择应用LeanChat-Public即可，只是一个示例，和本demo的表结构一样，而数据不一样。

接下来就可以正常加好友和聊天了，其它可以细读源代码。