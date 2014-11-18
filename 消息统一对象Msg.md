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
  * SendStart(0)
  * SendSucceed(1)
  * SendReceived(2)
  * SendFailed(3)
  * HaveRead(4)
* `enum Type type`
  *Text(0)
  *Response(1)
  *Image(2)
  *Audio(3)
  *Location(4);