The **shout** integration allows one client to broadcast data to other clients connected to the same pipe. If we are connected to a pipe named `pipe`, we can call the `.shout` method:

```javascript
pipe.shout(data);
```

Other clients that are subscribed to the same pipe will receive a message `{type: 'shout', data: data}`. The original client that performed the shout will also receive an event (with an additional key `source` set to `true`).

Notes:
- `.shout` stringifies its argument using [`JSON.stringify`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify).
- Clients that are not subscribed when data is sent will not be notified