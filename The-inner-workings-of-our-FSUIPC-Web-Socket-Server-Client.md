> Self documenting code who?

Our tech stack is
 - Simulator
 - FSUIPC
 - FSUIPC Web Socket Server
 - FSUIPC Web Socket Server Client (ours)

Talking to the simulator directly is a bit of a mess, and pretty difficult. This problem has been solved by people before us in the form of FSUIPC - a service for the sim which makes it easier to read and write data to the sim. FSUIPC Web Socket Server talks to FSUIPC and provides a web socket server that can be talked to by a web app, and forwarded like any other web service and thus can accessed anywhere in the world.

This page focusses on our Web Socket Server Client, which communicates to FSUIPC WebSocket Server and how it's been implemented.

## Connecting
An instance of `FSUIPC` is pretty bland at first. It's websocket (`ws`) is empty, and attempting to call any communication related method will result in an error being thrown.

```TypeScript
private ws: WebSocket | null = null;
```

To get started we first must call `ConnectAsync` which starts a background task (promise) with a timeout of 5 seconds. 

The promise is rejected if:
 - If this timeout passes without a connection
 - The websocket returns an error upon attempt to connect.

The promise starts by creating the socket with the address provided in the call to `ConnectAsync`

```TypeScript
this.ws = new WebSocket(address, "fsuipc");
```

and attaches some event handlers to it:
### onopen
 - Activated on successful connection to FSUIPC Web Socket Server.
 - When activated, the timeout is cancelled, further information about the server is requested and stowed in JSON format, and the promise is resolved.

```TypeScript
this.ws.onopen = function (e: Event) {
	Logging.Log("WebSocket Open");
	try
	{
		clearTimeout(timeoutId)
		self.SendRequest(
			new Request(Commands.AboutRead),
			(r: Response) => {

				if (r.success)
				{
					// @ts-ignore
					const {data} = r;
					self.about = JSON.stringify(data, null, 2)
				}
			}
		);

		_resolve(undefined);
	} catch (e) {}
};
```

## onclose
Activated when the socket's connection to the web server has ended for some reason.

Logs that socket is closed. 

```TypeScript
this.ws.onclose = function (e: Event) {
	Logging.Log("WebSocket Closed");
};
```

In future, this should ideally notify consumer that the socket has closed, try to reconnect, or dispose of the socket.

## onerror
Activated when there's an error in the socket itself.

- Logs error
- Assumes error means the socket has failed to connect and disposes of it (which is probably not a good assumption.)
- Rejects the promise, assuming the error means a failure to connect.

```TypeScript
this.ws.onerror = function (e: Event) {
	Logging.Log("WebSocket Error");
	try
	{
		_reject("Failed to connect.");
	} catch (e) {}
	self.ws = null;
}
```

## onmessage
Activated when the web socket has sent a message to the client over the socket.

 - Logs the raw message
 - Bumps message count (for diagnostics report, reports number of messages handled)
 - Parses JSON message into a Response model
 - Attempts to find a handler to process the response. (Handlers explained later.)

```TypeScript
this.ws.onmessage = function (msg: MessageEvent) {
	Logging.LogWebResponse(msg.data)
	self.messages++;

	let fsuipcResponse: Response = JSON.parse(msg.data) as Response;

	try {
		self.HandleResponse(fsuipcResponse);
	} catch (e) {
		Logging.LogError("Failed handling FSUIPC response", e);
		self.handlingFailures++;
	}
}
```

> Note here that responses are modelled as the base `FSUIPCResponse` type (imported as `Response`), but some responses may conform to extensions of `Response` which contain more information, such as the response for `vars.read` which contains information about variable state, which is modelled as `FSUIPCVarsResponse`. This is figured out later once the message handler is identified.

# Messages
The API we're using is all JSON, and is documented [here](http://fsuipcwebsockets.paulhenty.com/). This API is very much asynchronous, meaning messages sent by us are fired at the server and the client code then continues after sending it. The server will handle the request, and return it's response some time later. We'll handle the response on the `onmessage` event mentioned above, which we'll get to in a second.

## Requests & Responses
The requests are all documented in the docs linked above, but put simply a request generally starts like this:

```JSON
{
    command: 'about.read',
    name: 'myRequest'
}
```

All requests and responses contain these two items.

Breaking this request down:
 - command: a pre-defined string telling the server what we want it to do. We have these defined as constants in the `Commands` class.
 - name : an identifier defined by the client to later identify responses which are associated with this request.
      This value can be any string, what's of note here is that any response from the server will also contain this name property pertaining to the command which caused the response.

Requests and responses generally hold more information, such as variable definitions or states, but again - reffer to the web socket api docs for that.

In order to handle these responses, we need some way of the `onmessage` event to find a piece of code associated with the server's message to handle it. We do this using the `name` property, in two different ways.

### Method A : Random UUID.

Some requests are simple request-response type requests, where they will only return one single response - `about.read`, for example.

For these types of request, we can use a random UUID to identify the request and it's handler.

The client contains a `SendRequest` method which takes a request, and an associated handler.

```TypeScript
SendRequest<THandler extends Response>(
    request: Request,
    responseHandler: nbl<ResponseHandler<THandler>> = null)
{
    this.AssertConnected();

    const id = uuid();

    request.name = id;

    if (responseHandler != null) {
        this.handlers.set(id, responseHandler)
    }

    this.SendRequestCore(request);
}
```

A handler is just some function which accepts the expected `Response` type, and returns nothing.

```TypeScript
export type ResponseHandler<TResponse extends Response> = (r: TResponse) => void;
```

We saw the usage earlier inside of `onopen`, where we send an `about.read` request, with a function to handle the response.

```TypeScript
self.SendRequest(
    new Request(Commands.AboutRead),
    (r: Response) => {

        if (r.success)
        {
            // @ts-ignore
            const {data} = r;
            self.about = JSON.stringify(data, null, 2)
        }
    }
);
```

> Note here that i haven't yet made a special model for the response of AboutRead response, so it just uses the base `Response` type for now.

The way this all comes together is the request is randomly assigned a UUID in it's `name` property, and the response is stored in the `handlers` property on the client.

```TypeScript
private handlers: Map<string, ResponseHandler<any>> = new Map()
```

You can see this property is a Map, which maps a string to a handler. As you can probably guess, the string being used as the key is the UUID.

After the handler was stored, the request is sent and `SendRequest` returns without waiting for the response.

Later, when the response is recieved, the client uses the `name` property in the response to look in `handlers` list for the matching handler, and invokes it with the response. The handler is then deleted from the client, as it's no longer needed.

> BUG the handlers are not actually deleted currently, but should be. lol whoops i forgot to do that and only just realised that whilst writing this.

```TypeScript
let uuidHandler = this.handlers.get(id);

if (uuidHandler != undefined) {
    uuidHandler!(fsuipcResponse);
    return;
}
```

There's also a `SendRequestAsync` method, which is similar to `SendRequest` but awaits the response and returns it to the caller of the method.

Unlike `SendRequest`, which immidiately returns and allows code execution of the caller, `SendRequestAsync` allows the caller to wait for the response before continuing.

`SendRequestAsync` does this by creating a background task (promise) with a timeout of 5 seconds (in-case there is no timely response from the server), and calls the `SendRequest` described above with a handler which resolves the promise with the response from the server:

```TypeScript
this.SendRequest(request, (r: Response) => {
    resolve(r);
});
```

To the consumer, this alters the usage from

```TypeScript
self.SendRequest(
    new Request(...),
    (r: Response) => { // Handle Response Here }
);

// Consumer's code here immediately resumes without awaiting response
```

to

```TypeScript
let response: Response = await self.SendRequestAsync(new Request(...)); // Consumer's code stays here until the response comes back.
// Handle Response here.
```

## Method B : Multi-Response messages

Some requests are a bit more tricky in that they cannot be randomly assigned a UUID. These types of requests must use a known name, and all future requests must also use the same name. The main case here is requests for variable groups. These messages *must* all be identified by the name of the variable group (i.e `ELEC_PANEL`). 

Many requests, with differing commands, may be made relating to this variable group - and many responses may later be returned by the server also relating to this variable group. 

For example if a `vars.read` request with a polling interval is sent, such a request asks the server to read a set of simulator variables every `x` milliseconds, and send us a message any time those variables change.

The bigger problem here is that responses for different types of commands will all come back with the same `name` property - so we *cannot* identify a unique handler for the response, unlike the `UUID` requests which can be uniquely identified and handled by the randomized `name` property. We instead have to use an aggregate of the `name` property and `command` property to identify an appropriate response handler.

So, we need some kind of group of response handlers associated with the `name` property - i.e relating to `ELEC_PANEL`, and this group needs to contain different handlers relating to different types of commands that may be associated with that `name`. (`read`, `delete`, etc.)

To handle this, we use a different method - `SendNamedRequest`. As this suggests, we send a request with a consumer provided name (i.e `ELEC_PANEL`).

This method accepts a Request object, which must have already been assigned a `name`, and a special type of re-usable handler called a `DynamicResponseHandler`. This handler property is optional because it only needs to be provided once, as once the client knows about this handler it won't be deleted unless the consumer calls `ForgetDynamicHandler` or `ForgetDynamicHandlerByName` - unlike the `UUID` handlers which are deleted after being used once.

Dynamic response handlers are stored seperately in `dynamicHandlers`, rather than `handlers`. 

```TypeScript
private dynamicHandlers: Map<string, DynamicResponseHandler> = new Map()
```

This is also a map, which also maps the `name` property to the handler, but the key here is common, and not a UUID.

When a message comes in for `name`, it's given to the `DynamicResponseHandler` to figure out what to do with it.

```TypeScript
SendNamedRequest(
    request: Request,
    responseHandler: nbl<DynamicResponseHandler> = null
) {
    this.AssertConnected();

    if (request.name == null) {
        throw new Error('No name provided in request.')
    }

    // Handler
    if (this.dynamicHandlers.get(request.name) == undefined) {
        if (responseHandler == null) {
            throw new Error('No handler provided, and none was previously registered.');
        }

        this.dynamicHandlers.set(request.name, responseHandler);
    }

    this.SendRequestCore(request);
}
```

## DynamicResponseHandler
The `DynamicResponseHandler` is an aggregate handler containing a list of response handlers

```TypeScript
private ResponseHandlers: Map<string, ResponseHandler<any>> = new Map();
```

Where the key for the handler is the `command` property.

When configuring the response handlder Consumers invoke `On(command: string, handler: ResponseHandler<any>)` to specify the handlers to be associated with each command.

When a message comes in for this handler, the FSUIPC Client calls `Handle(response: Response)`. This method attempts to find a handler for the command, and invokes it - or logs a warning and returns if there is none.

```TypeScript
public Handle(response: Response)
{
    let handler = this.ResponseHandlers.get(response.command ?? "");

    if (handler == undefined)
    {
        Logging.LogWarning("No dynamic handler for '" + (response.command ?? "") + "'")
        return;
    }

    handler!(response);
}
```

## DynamicResponseHanler Example
The VariableManager, a class which.. manages.. groups of variables.. defines a custom handler for responses relating to a group of variables. 

Right now, it looks like this:

```TypeScript
class VariableManagerDynamicResponseHandler extends DynamicResponseHandler
{
    OnVarRead: ((response: FSUIPCVarsResponse) => any) | null = null;

    constructor()
    {
        super();

        super.On(Commands.VarsDeclare, this.HandleVarsDeclare.bind(this))
        super.On(Commands.VarsRead, this.HandleVarsRead.bind(this))
    }

    private HandleVarsRead(response: FSUIPCVarsResponse)
    {
        this.OnVarRead?.(response);
    }

    private HandleVarsDeclare(response: FSUIPCResponse)
    {
        FSUIPCResponse.AssertSuccess(response, "Failed to create variable group.")
    }
}
```

It handles two commands only, `VarsDeclare` and `VarsRead`. 
 - The handler for `VarsRead` raises an event which subsequently leads to the manager updating it's knowledge of the variables with the new values the server just provided us.

 - The handler for `VarsDeclare` just checks that the request to declare (create) a new variable group was successful, and throws an error if the server rejected the request.

Since there's nothing in this specific implementation of `DynamicResponseHandler` specific to any one group of variables, the `VariableManager` actually re-uses one instance of this class for all variable groups to save a little memory.