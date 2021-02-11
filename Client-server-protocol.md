# Server's websocket event handlers
## ws.on('message')
Handles a request from a client. Takes in JSON string and parses it into array "arr". Then acts according to request's type.
### arr.type == "chat-message"
Request that informs the server about new message being sent by a client. Server will save it into SQL database and send it to all currently connected clients, **including the original sender**.

**arr.nick** - user's nick name

**arr.message** - message body (text)

**arr.replyList** - array of message IDs, on which this message replies to

### arr.type == "get-messages"
Requests messages from the server. Has two modes of operation. Note: if multiple modes are specified in the JSON, then only one with the highest priority will be used.

List of modes by priority (max priority at the top):

**Range - get messages with IDs in a certain range**. 

Params:

**arr.range** - array that specifies the ID range to get. 

arr.range[0] represents lower bound, arr.range[1] - upper, both inclusive. Elements after arr.range[1] are ignored. 

* If arr.range[0] evalueates to false, then it will be defaulted to 0. 
* If arr.range[1] evalueates to false, then it will be defaulted to (2^64)-1 (max primary key value) 

**arr.limit** - optional. Number that represents the max amount of messages to get in this request.

Examples:

`arr = { type: "get-messages", range: [34, 99], limit: 20} //returns up to 20 messages with IDs in range [34...99]`

`arr = { type: "get-messages", range: [34], limit: 10} //returns up to 10 messages with IDs >= 34`

`arr = { type: "get-messages", range: [undefined, 99], limit: 70} //returns up to 70 messages with IDs <= 99`

`arr = { type: "get-messages", range: []} //returns all messages (since both range bounds evaluate to false, they will be replaced by defaults, which cover all possible ID values`

`arr = { type: "get-messages"} //will result in an error, since range is undefined`


To be continued...
