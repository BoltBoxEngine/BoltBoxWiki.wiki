# Message objects

On connection to the BoltBox server, a WebSocket connection is established which will be used for all data transfer going forwards.

This data is sent in the form of messages which contain a stringified JSON object following the syntax below.

```json
{
    "type": <some type>,
    "data": <some data>
}
```

The type attribute determines how the data will be processed when received by either the server or clients.

## Message Object Types

Although more types are being actively added to BoltBox the currently supported message types are as follows:

- joinGame: Tells the BoltBox server that the sending client is now attempting to become an active participant. The id is passed through in the data attribute and is used to associate the ws client with their assigned cookie id for memory length persistence.
- changeName: Tells the server that the client is updating their name. The data attribute contains the client's new name.
- navigate: Tells the server that the client is requesting a specific interface defined through the data attribute.
