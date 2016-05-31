## Tests

Stub function-returned modules by using this in `proxyquire`:

```javascript
function aux () {}
aux['@global'] = true;

const auth = proxyquire(`${authPath}/index`, {
  'express-jwt': aux // express-jwt is the one we wanna stub
});
```