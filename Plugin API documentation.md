# Plugin API

## Security
There's not much yet. Plugins provide a secret key on connection, but it is hardcoded in the server ATM. 
I plan to support encryption and per-plugin keys.


## Protocol
The plugin API uses [JSON-RPC version 2](http://www.jsonrpc.org/specification) encoded via [netstrings](https://en.wikipedia.org/wiki/Netstring). 

The plugin connects to the server via a TCP socket (TODO: unix sockets). Then it takes a JSON-RPC message, encodes it as a utf-8 netstring and just writes it to the socket. No newlines, no whatever. Just flush it I guess.

The server can also send JSON-RPC requests to the clients, so you need to listen for messages too.

**The server does _not_ support JSON-RPC batch requests.**


## Authentication
Before the plugin is allowed to do anything, it needs to call `init`.

init
----
* **Purpose:** authenticate to the server
* **Parameters:** 
	* `secret` - the (currently hardcoded) secret key. In the final version it'll be specified in the server config.
	* `name` - plugin's name
* **Response:**
	* `result == "success"` if everything went fine
* **Errors:**
	* `-32602: Invalid method parameter(s).` - you forgot about some parameters
	* `100: Incorrect secret.` - the secret that you provided is incorrect.

**You can't send any other requests until you receive the "success" response!**

Request example:
```
{
	"jsonrpc": "2.0",
    "method": "init",
    "params": {
    	"secret": "hardcoded_secret",
        "name": "AwesomePlugin"
    },
    "id": 123
}
```
Response example:
```
{
	"jsonrpc": "2.0",
    "id": 123,
    "result": "success"
}
```

## Events

The server acts mainly as a gateway that plugins use to talk to each other. The communications happens via events. A plugin can `subscribe` to an event, or `emit` it.

**An example:**

1. **Plugin A** subscribes to an event: `method: "subscribe"`, `params: {name: "ExampleEvent"}`
2. **Plugin B** emits an event: `method: "emit"`, `params: {name: "ExampleEvent", whatever: "foo"}`
3. **The server** calls a method on all of the subscribers (including Plugin A): `method: "event"`, with `params: {name: "ExampleEvent", whatever: "foo"}`
4. **Plugin A** *(and the rest of the subscribers)* receives the call and does whatever it wants to.

### Reserved event names
**`MESSAGE`**
* **Purpose:** it should be emmited when a IM message is received by the plugin that handles the connection to a chat network.
* **Required fields:**
	* `from` - the sender (for now, it should be a string. In the future the server will handle contact lists, and it will be an ID)
	* `to` - the recipient (a channel or a nick) (same thing as `from`)
	* `text` - the message as plain text
* **Future:** it will probably have some optional fields for rich messages (photos, voice, formatting). The plain text will always because it's something that every client can handle.

subscribe
---------
* **Purpose:** subscribe to an event (after subscribing the server will push the events to you)
* **Parameters:**
	* `name` - the event name
* **Response:**
	* `result == "success"`
* **Errors:**
	* No errors (yet) 

Request example:
```
{
	"jsonrpc": "2.0",
    "method": "subscribe",
    "params": {
        "name": "ExampleEvent"
    },
    "id": 1337
}
```
Response example:
```
{
	"jsonrpc": "2.0",
    "id": 1337,
    "result": "success"
}
```

unsubscribe
-----------
* **Purpose:** unsubscribe from an event
* **Parameters:**
	* `name` - the event name
* **Response:**
	* `result == "success"`
* **Errors:**
	* No errors (yet) 

Request example:
```
{
	"jsonrpc": "2.0",
    "method": "unsubscribe",
    "params": {
        "name": "ExampleEvent"
    },
    "id": 1338
}
```
Response example:
```
{
	"jsonrpc": "2.0",
    "id": 1338,
    "result": "success"
}
```

emit
----
* **Purpose:** emit an event
* **Parameters:**
	* `name` - the event name (some names will become reserved in the future for *default events*)
	  **WARNING**: Some events are required to have certain fields (for interoperability between plugins).  
      Those events will always use UPPERCASE NAMES. Don't make your own event names all uppercase and you'll be fine.
	* any additional keys will be passed to the receiver
* **Response:**
	* `result == "success"`
* **Errors:**
	* No errors (yet) 

Request example:
```
{
	"jsonrpc": "2.0",
    "method": "emit",
    "params": {
        "name": "ExampleEvent",
        "additional": "data",
        "whatever": "you want"
    },
    "id": 1221
}
```
Response example:
```
{
	"jsonrpc": "2.0",
    "id": 1221,
    "result": "success"
}
```