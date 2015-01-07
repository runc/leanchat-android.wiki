1. 替换掉appId和appKey
```
AVOSCloud.initialize(this, publicId,
        publicKey);
```
卸载掉原来的LeanChat，避免包名一致，用原来的系统的数据。

2. 在手机上，自行注册一个用户

3. 在登录状态下，执行App.initTables() 来创建一些后台的表。即找到MainActivity.java，不注释 App.initTables()，运行一次，再注释回去。

4. 添加好友需要部署云代码，fork一份[云代码](https://github.com/leancloud/leanchat-cloudcode)，在管理台写上地址部署一下，参考[云代码指南](https://leancloud.cn/docs/cloud_code_guide.html#部署代码)

![qq20150107-3](https://cloud.githubusercontent.com/assets/5022872/5632845/1bcfe104-960d-11e4-8733-3a33e7805022.png)

![qq20150107-4](https://cloud.githubusercontent.com/assets/5022872/5632872/3dd4e286-960d-11e4-9275-419bc46e0bc4.png)

还可以查看该项目的表结构，请以公共账号登录 [leancloud.cn](https://leancloud.cn) ，账号/密码：leancloud@163.com/Public123 ，选择应用LeanChat-Public即可，只是一个示例，和本demo的表结构一样，而数据不一样。

接下来就可以正常加好友和聊天了，其它可以细读源代码。