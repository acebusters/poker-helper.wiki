We have a poker game web-app, developed with react.js and redux.



We want to add a simple chat window on the screen, to be able to exchange messages with other users at the table, similar to this one: http://www.wsop.com/start/images/software-player-notes.jpg

## Creating Chat Messages:

We have a library to create authenticated chat messages:

```
import { Receipt } from 'poker-helper';

const tableAddr = ‘0x1234’;
const privKey1 = ‘0x66778899’;  //belongs to address1
const msgReceipt = new Receipt(tableAddr).message('message').sign(privKey1);
 => ‘KYYP.zJu7J3G…’
```

## Sending Message to Backend:
Messages can be sent to backend using an http POST request:

```
curl -X POST -H 'Content-Type: application/json' -d '{
  "msgReceipt": "KYYP.zJu7J3G..."
}'
https://evm4rumeob.execute-api.eu-west-1.amazonaws.com/v0/table/0x1234/message
```

## Receiving Messages from Backend:

We receive messages from backend using websocket with pusher API.

```
const tableAddr = ‘0x1234’;
const channel = this.pusher.subscribe(tableAddr);
channel.bind('update', (message) => { … });
```

## Parse Chat Message Receipt:

Chat messages received from the websocket can be parsed like this:
```
import { Receipt } from 'poker-helper';

const msgReceipt = ‘KYYP.zJu7J3G…’;
const msg = Receipt.parse(msgReceipt);
=> { created,                       // timestamp of message
      tableAddr,
      message: 'message',
      signer: ‘0x1234’,           // belongs to privKey1
      type: Type.MESSAGE,
    };
```

## Task: 

- Create react component that allows to read and write chat messages.
- Integrate component into existing app.
- Make chat invisible when player is in turn, and visible when in turn.
