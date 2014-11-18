有下列成员,

* `AVMessage internalMessage`
  * timestamp
  * toPeerIds
  * fromPeerId
* `String content`
  * Type 为文本时，content即为文本内容
  * Type 为图片、语音时，content为`url`
  * Type 为地理位置时，content为`address&latitude&longitude`

* `String objectId`
  * uuid

* [`String convid`](https://leancloud.cn/docs/rest_api.html#构建对话-id)
  * 单聊时，将peerId排序后，`peerId1:peerId2`的md5值
  * 群聊时，为groupId

* `enum RoomType roomType` 
  * Single，单聊
  * Group，群聊

* `enum Status status`
  * SendStart，点击发送按钮后
  * SendSucceed，到达服务器
  * SendReceived，到达对方
  * SendFailed，失败
  * HaveRead，已阅读，还未实现

* `enum Type type`
  * Text
  * Response
  * Image
  * Audio
  * Location