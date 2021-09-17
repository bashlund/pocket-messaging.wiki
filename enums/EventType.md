# Enumeration: EventType

## Enumeration members

### CLOSE

• **CLOSE** = `"close"`

Socket close event emitted on all event emitters including main.

#### Defined in

[types.ts:108](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/types.ts#L108)

___

### ERROR

• **ERROR** = `"error"`

Socket error event emitted on all event emitters including main.

#### Defined in

[types.ts:103](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/types.ts#L103)

___

### MIXED

• **MIXED** = `"mixed"`

Mixed event emitted on message specific event emitters for the events:
REPLY,
ERROR,
CLOSE,
TIMEOUT
This is useful for having a catch-all event handler when waiting on replies.

#### Defined in

[types.ts:124](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/types.ts#L124)

___

### REPLY

• **REPLY** = `"reply"`

Data event only emitted on message specific event emitters as
replies on sent message.

#### Defined in

[types.ts:98](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/types.ts#L98)

___

### ROUTE

• **ROUTE** = `"route"`

Data event only emitted on main event emitter on new
incoming messages (which are not reply messages).

#### Defined in

[types.ts:92](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/types.ts#L92)

___

### TIMEOUT

• **TIMEOUT** = `"timeout"`

Message reply timeout event emitted on message specific event emitters
who are awaiting replies on sent message.

#### Defined in

[types.ts:114](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/types.ts#L114)
