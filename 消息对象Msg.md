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