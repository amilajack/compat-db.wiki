## Release 1.0.0
- [ ] Leverage Microsoft API Catalog for list of API's
- [ ] Configure assertions to run against SauceLabs

## Release 2.0.0
- [ ] IDEA: [Convert WEBIDL to JS](https://github.com/w3c/web-platform-tests) for type assertions

## Release 3.0.0
- [ ] IDEA: [Run w3c spec tests against browsers](https://github.com/w3c/web-platform-tests)
- [ ] Support for literal-based API's:

```js
let gpu = canvas.getContext("webgpu");
// Currently, compat-db/e-p-compat can't catch this.
// Using literals from WebIDL can possibly help us here
```