## Tests

#### 1. Stub function-returned modules
Use the following code within `proxyquire`:

```javascript
function aux () {}
aux['@global'] = true;

const auth = proxyquire(`${authPath}/index`, {
  'express-jwt': aux // express-jwt is the one we wanna stub
});
```