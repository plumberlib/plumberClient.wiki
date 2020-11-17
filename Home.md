# Importing Plumber

This example supposes the server is located at [https://plmbr.herokuapp.com/](https://plmbr.herokuapp.com/). Please replace this with the proper URL for your server.

Import the plumber library:
```html
<script src="https://plmbr.herokuapp.com/plumber.js"></script>
```

Load a plumber client. Replace `XXXXX` with your API key and `'wss://plmbr.herokuapp.com'` with the correct URL for your server (use `ws://` if you are not using https):
```javascript
plumber.config({
    websocketURL: "wss://plmbr.herokuapp.com",
    apiKey: "XXXXX"
});
```

# Plumber Basics

Plumber allows programmers to create "pipes" that send and receive data to/from the plumber server.

## Creating Pipes
To create a pipe, call `plumber.getPipe`. This function will create a pipe if it doesn't exist or retrieve a pipe if it does exist. These calls should be made *after* calling `plumber.config()`. For example:

- `pipe = plumber.getPipe('messages')` gets a pipe named `'messages'`
- `pipe = plumber.getPipe()` gets the "default" pipe (named `'default'`)
- The `plumber` object itself is also a pipe (the default pipe)

## Subscribing to Pipes

To "listen" to pipe events, we need to "subscribe" to the pipe by calling `pipe.subscribe` (if `pipe` is a pipe):

```javascript
const subscription = pipe.subscribe((data) => {
});
```