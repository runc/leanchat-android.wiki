messages表：
```sql
create table if not exists messages (id integer primary key, objectId varchar(63) 
  unique not null,ownerId varchar(255) not null,fromPeerId varchar(255) not null, 
  convid varchar(255) not null ,toPeerId varchar(255), content varchar(1023),
  status integer,type integer,roomType integer,timestamp varchar(63))
```

有字段

* `id`
* `objectId`
* `ownerId`，区别不同的用户
* `fromPeerId`
* `toPeerId`
* `convid`
* `content`
* `status`
* `type`
* `roomType`
* `timestamp`

这其实是 [Msg](https://github.com/leancloud/leanchat-android/wiki/%E6%B6%88%E6%81%AF%E5%AF%B9%E8%B1%A1Msg) 成员的映射

## 历史消息查询

```java
Cursor c = db.query(MESSAGES, null,"convid=?",new String[]{convid}, null, null,TIMESTAMP + " desc",size + "");
```

按`convid`来查找即可，convid的构建请见 ```https://leancloud.cn/docs/rest_api.html#构建对话-id```

## 最近会话查询

```java
Cursor c = db.query(true, MESSAGES, null, "ownerId=?",
        new String[]{ownerId}, CONVID, null, TIMESTAMP + " desc", null);
```

根据CONVID来 group，并按时间的逆序排列。