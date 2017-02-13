## Release 1.0.0
- [x] Leverage Microsoft API Catalog for list of API's
- [x] Configure assertions to run against SauceLabs

## Release 2.0.0
- [ ] Add support for checking vendor prefixed/flagged support
- [ ] IDEA: [Convert WEBIDL to JS](https://github.com/w3c/web-platform-tests) for type assertions

## Release 3.0.0
- [ ] IDEA: [Run w3c spec tests against browsers](https://github.com/w3c/web-platform-tests)
- [ ] Support for literal-based API's:
- [ ] Support for HTML API's:

```js
let gpu = canvas.getContext("webgpu");
// Currently, compat-db/e-p-compat can't catch this.
// Using literals from WebIDL can possibly help us here
```