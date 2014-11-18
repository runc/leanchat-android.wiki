有下列成员,

* `AVMessage internalMessage`
  * timestamp
  * toPeerIds
  * fromPeerId
* `String content`

* `String objectId`

* `enum RoomType roomType` 
  *Single(0)
  *Group(1)

* `enum Status status`
  * SendStart
  * SendSucceed
  * SendReceived
  * SendFailed
  * HaveRead

* `enum Type type`
  * Text
  * Response
  * Image
  * Audio
  * Location