1. 替换掉appId和appKey

AVOSCloud.initialize(this, publicId,
        publicKey);

卸载掉原来的LeanChat，避免包名一致，用原来的系统的数据。

2. 自行注册一个用户

3. 在登录状态下，执行App.initTables() 来创建一些后台的表。

4. 添加好友需要部署云代码，fork一份[云代码](https://github.com/leancloud/leanchat-cloudcode)，在管理台写上地址部署一下，参考[云代码指南](https://leancloud.cn/docs/cloud_code_guide.html#部署代码)



