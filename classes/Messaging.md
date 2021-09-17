# Class: Messaging

## Constructors

### constructor

• **new Messaging**(`socket`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `socket` | `Client` |

#### Defined in

[Messaging.ts:85](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L85)

## Properties

### dispatchLimit

• **dispatchLimit**: `number`

How many messages we allow through.
0 means cork it up
-1 means unlimited.

#### Defined in

[Messaging.ts:79](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L79)

___

### eventEmitter

• **eventEmitter**: `EventEmitter`<`string` \| `symbol`, `any`\>

The general event emitter for incoming messages and socket events.
Reply messages are not emitted using this object but are emitted on message specific event emitters.

#### Defined in

[Messaging.ts:42](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L42)

___

### incomingQueue

• **incomingQueue**: `IncomingQueue`

Data read on socket and transformed to messages.

#### Defined in

[Messaging.ts:31](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L31)

___

### instanceId

• **instanceId**: `string`

#### Defined in

[Messaging.ts:83](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L83)

___

### isBusyIn

• **isBusyIn**: `number`

#### Defined in

[Messaging.ts:82](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L82)

___

### isBusyOut

• **isBusyOut**: `number`

#### Defined in

[Messaging.ts:81](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L81)

___

### isClosed

• **isClosed**: `boolean`

Set to true if we have closed.

#### Defined in

[Messaging.ts:57](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L57)

___

### isOpened

• **isOpened**: `boolean`

Set to true if we have opened.

#### Defined in

[Messaging.ts:52](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L52)

___

### keyPair

• `Optional` **keyPair**: `Object`

Our public and secret key pair used for encryption.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `publicKey` | `Buffer` |
| `secretKey` | `Buffer` |

#### Defined in

[Messaging.ts:72](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L72)

___

### outgoingQueue

• **outgoingQueue**: `OutgoingQueue`

Messages transformed and sent.

#### Defined in

[Messaging.ts:36](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L36)

___

### peerPublicKey

• `Optional` **peerPublicKey**: `Buffer`

The peer public key used for encryption

#### Defined in

[Messaging.ts:67](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L67)

___

### pendingReply

• **pendingReply**: `Object`

Messages sent from here which are expecting replies.

#### Index signature

▪ [msgId: `string`]: `SentMessage`

#### Defined in

[Messaging.ts:26](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L26)

___

### socket

• **socket**: `Client`

The given client socket to communicate with.

#### Defined in

[Messaging.ts:47](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L47)

___

### useEncryption

• **useEncryption**: `boolean`

Set to true to have streams encrypted/decrypted

#### Defined in

[Messaging.ts:62](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L62)

## Methods

### assembleIncoming

▸ `Protected` **assembleIncoming**(): `void`

Assemble messages from decrypted data and put to next queue.

#### Returns

`void`

#### Defined in

[Messaging.ts:463](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L463)

___

### cancelPendingMessage

▸ **cancelPendingMessage**(`msgId`): `void`

Remove a stored pending message so that it cannot receive any more replies.

#### Parameters

| Name | Type |
| :------ | :------ |
| `msgId` | `Buffer` |

#### Returns

`void`

#### Defined in

[Messaging.ts:133](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L133)

___

### checkTimeouts

▸ `Protected` **checkTimeouts**(): `void`

Check every pending message to see which have timeouted.

#### Returns

`void`

#### Defined in

[Messaging.ts:626](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L626)

___

### close

▸ **close**(): `void`

Close this Messaging object and it's socket.

#### Returns

`void`

#### Defined in

[Messaging.ts:169](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L169)

___

### cork

▸ **cork**(): `void`

#### Returns

`void`

#### Defined in

[Messaging.ts:177](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L177)

___

### decodeHeader

▸ `Protected` **decodeHeader**(`buffer`): `undefined` \| [`Header`, `Buffer`]

#### Parameters

| Name | Type |
| :------ | :------ |
| `buffer` | `Buffer` |

#### Returns

`undefined` \| [`Header`, `Buffer`]

#### Defined in

[Messaging.ts:271](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L271)

___

### decryptIncoming

▸ `Protected` **decryptIncoming**(): `Promise`<`void`\>

Decrypt buffers in the inqueue and move them to the dispatch queue.

#### Returns

`Promise`<`void`\>

#### Defined in

[Messaging.ts:420](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L420)

___

### dispatchIncoming

▸ `Protected` **dispatchIncoming**(): `void`

Dispatch messages on event emitters.

#### Returns

`void`

#### Defined in

[Messaging.ts:509](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L509)

___

### dispatchOutgoing

▸ `Protected` **dispatchOutgoing**(): `void`

#### Returns

`void`

#### Defined in

[Messaging.ts:614](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L614)

___

### emitEvent

▸ `Protected` **emitEvent**(`eventEmitters`, `eventType`, `arg?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventEmitters` | `EventEmitter`<`string` \| `symbol`, `any`\>[] |
| `eventType` | `EventType` |
| `arg?` | `any` |

#### Returns

`void`

#### Defined in

[Messaging.ts:340](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L340)

___

### encodeHeader

▸ `Protected` **encodeHeader**(`header`): `Buffer`

#### Parameters

| Name | Type |
| :------ | :------ |
| `header` | `Header` |

#### Returns

`Buffer`

#### Defined in

[Messaging.ts:243](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L243)

___

### encryptOutgoing

▸ `Protected` **encryptOutgoing**(): `Promise`<`void`\>

Encrypt and move buffer (or just move buffers if not using encryption) to the next out queue.

#### Returns

`Promise`<`void`\>

#### Defined in

[Messaging.ts:589](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L589)

___

### extractBuffer

▸ `Protected` **extractBuffer**(`buffers`, `length`): `undefined` \| `Buffer`

Extract length as single buffer and modify the buffers array in place.

#### Parameters

| Name | Type |
| :------ | :------ |
| `buffers` | `Buffer`[] |
| `length` | `number` |

#### Returns

`undefined` \| `Buffer`

#### Defined in

[Messaging.ts:311](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L311)

___

### generateMsgId

▸ `Protected` **generateMsgId**(): `Buffer`

#### Returns

`Buffer`

#### Defined in

[Messaging.ts:238](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L238)

___

### getAllEventEmitters

▸ `Protected` **getAllEventEmitters**(): `EventEmitter`<`string` \| `symbol`, `any`\>[]

#### Returns

`EventEmitter`<`string` \| `symbol`, `any`\>[]

#### Defined in

[Messaging.ts:346](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L346)

___

### getEventEmitter

▸ **getEventEmitter**(): `EventEmitter`<`string` \| `symbol`, `any`\>

Get the general event emitter object.
This is used to listen for incoming messages
and socket events such as close and error.

#### Returns

`EventEmitter`<`string` \| `symbol`, `any`\>

#### Defined in

[Messaging.ts:142](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L142)

___

### getInstanceId

▸ **getInstanceId**(): `string`

#### Returns

`string`

#### Defined in

[Messaging.ts:107](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L107)

___

### getNow

▸ `Protected` **getNow**(): `number`

#### Returns

`number`

#### Defined in

[Messaging.ts:234](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L234)

___

### getTimeoutedPendingMessages

▸ `Protected` **getTimeoutedPendingMessages**(): `SentMessage`[]

#### Returns

`SentMessage`[]

#### Defined in

[Messaging.ts:649](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L649)

___

### isOpen

▸ **isOpen**(): `boolean`

#### Returns

`boolean`

#### Defined in

[Messaging.ts:161](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L161)

___

### open

▸ **open**(): `void`

Open this Messaging object for communication.
Don't open it until you have hooked the event emitter.

#### Returns

`void`

#### Defined in

[Messaging.ts:150](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L150)

___

### processInqueue

▸ `Protected` **processInqueue**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[Messaging.ts:405](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L405)

___

### processOutqueue

▸ `Protected` **processOutqueue**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[Messaging.ts:576](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L576)

___

### send

▸ **send**(`target`, `data?`, `timeout?`, `stream?`): `undefined` \| `EventEmitter`<`string` \| `symbol`, `any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `string` \| `Buffer` |
| `data?` | `Buffer` |
| `timeout?` | `number` |
| `stream?` | `boolean` |

#### Returns

`undefined` \| `EventEmitter`<`string` \| `symbol`, `any`\>

#### Defined in

[Messaging.ts:185](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L185)

___

### setEncrypted

▸ **setEncrypted**(`peerPublicKey?`, `keyPair?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `peerPublicKey?` | `Buffer` |
| `keyPair?` | `Object` |
| `keyPair.publicKey` | `Buffer` |
| `keyPair.secretKey` | `Buffer` |

#### Returns

`void`

#### Defined in

[Messaging.ts:111](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L111)

___

### setUnencrypted

▸ **setUnencrypted**(): `void`

#### Returns

`void`

#### Defined in

[Messaging.ts:126](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L126)

___

### socketClose

▸ `Protected` **socketClose**(`hadError`): `void`

Notify all pending messages about the close.

#### Parameters

| Name | Type |
| :------ | :------ |
| `hadError` | `boolean` |

#### Returns

`void`

#### Defined in

[Messaging.ts:377](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L377)

___

### socketData

▸ `Protected` **socketData**(`data`): `void`

Buffer incoming raw data from the socket.
Ping decryptIncoming so it can have a go on the new data.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Buffer` |

#### Returns

`void`

#### Defined in

[Messaging.ts:398](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L398)

___

### socketError

▸ `Protected` **socketError**(`error?`): `void`

Notify all pending messages and the main emitter about the error.

#### Parameters

| Name | Type |
| :------ | :------ |
| `error?` | `Buffer` |

#### Returns

`void`

#### Defined in

[Messaging.ts:359](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L359)

___

### uncork

▸ **uncork**(`limit?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `limit?` | `number` |

#### Returns

`void`

#### Defined in

[Messaging.ts:181](https://github.com/bashlund/pocket-messaging/blob/3ae0582/src/Messaging.ts#L181)
