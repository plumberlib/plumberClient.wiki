[ShareDB](https://github.com/share/sharedb) is "a realtime database backend based on [Operational Transformation (OT)](https://en.wikipedia.org/wiki/Operational_transformation) of JSON documents." Plumber includes a basic version of ShareDB that allows clients to create, subscribe to, and modify documents.

For the most part, plumber's API just exposes a subset of [ShareDB's client API](https://github.com/share/sharedb). However, there are some small differences. First, to create a new document, create a pipe and then call either `.createDoc` or `.getDoc`:

- `pipe.createDoc(documentID, data)`
    - `documentID` is the ID of the document
        - Unlike ShareDB docs, there is no separate "namespace" for the doc (the pipe name is used as the namespace)
    - `data` is the initial data
    - Returns: a [ShareDB document](https://github.com/share/sharedb#class-sharedbdoc)
- `pipe.getDoc(documentID)`
    - `documentID` is the ID of the document
    - Returns: a [ShareDB document](https://github.com/share/sharedb#class-sharedbdoc)


The code below supposes we have a pipe named `pipe`:

```javascript
const doc = pipe.createDoc('counter', {clickCount: 0});
```

Now, `doc` is a [ShareDB document](https://github.com/share/sharedb#class-sharedbdoc). We can then, for example, call `.subscribe`, `.on`, or `.submitOp`.

Notes:
- We plan to explore more ways to make our ShareDB integration more powerful. If you have some suggestions, feel free to [make a feature request (as an issue)](https://github.com/plumberlib/plumberClient/issues) or submit a pull request.