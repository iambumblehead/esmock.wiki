```diff
+                                                ██╗
+ ██████╗  ███████╗ █████═████╗  ██████╗  ██████╗██║   ██╗
+██╔═══██╗██╔═════╝██╔══██╔══██╗██╔═══██╗██╔════╝██║  ██╔╝
+████████║╚██████╗ ██║  ██║  ██║██║   ██║██║     ██████╔╝
+██╔═════╝ ╚════██╗██║  ██║  ██║██║   ██║██║     ██╔══██╗
+╚███████╗███████╔╝██║  ██║  ██║╚██████╔╝╚██████╗██║  ╚██╗
+ ╚══════╝╚══════╝ ╚═╝  ╚═╝  ╚═╝ ╚═════╝  ╚═════╝╚═╝   ╚═╝
```
**esmock** provides native ESM import mocking on a per-unit basis.


## How to Install

```shell
$ npm install --save-dev esmock
```

After `esmock` is installed, update your package.json "test" script to use `--loader=esmock`
```json
{
  "name": "give-esmock-a-star",
  "type": "module",
  "scripts": {
    "test": "node --loader=esmock --test",
    "test-tap": "NODE_OPTIONS=--loader=esmock tap",
    "test-uvu": "NODE_OPTIONS=--loader=esmock uvu spec",
    "test-ava": "NODE_OPTIONS=--loader=esmock ava",
    "test-mocha": "mocha --loader=esmock",
    "test-ts": "node --loader=ts-node/esm --loader=esmock --test *ts"
  }
}
```


## How to Call

`esmock` returns a "simulated" module composed of a source module and mock definitions, with syntax as follows:
```javascript
const simulated = await esmock(
  './to/module.js', // filepath to the source module being simulated
  { ...childmocks }, // mock definitions imported by the simulated module, directly
  { ...globalmocks }) // mock definitions imported anywhere in the simulated module

// esmock tries to return a default export as the simulated result
const defaultExport = simulated;

// esmock also tries to define a result with "named" and "default" exports
const { default: defaultExport, namedExport } = simulated;

// the definition returned by esmock will depend on the source module
```

The "mock" definitions passed to `esmock` are defined in the following way,
```javascript
const mocks = {
  // define mock definitions for a package
  eslint : { ESLint : cfg => cfg },

  // define mock definitions for a core module
  fs : { readFileSync : () => 'returns this globally'; },

  // define mock definitions for a local file
  '../src/main.js' : { start: 'go' },

  // define mock definitions with default and named exports
  '../src/hello.js': {
    default: () => 'world',
    exportedFunction: () => 'foo'
  },

  // define mock definitions with short-hand default exports
  '../src/init.js' : () => 'init'
  // for some modules, esmock is unable to apply the short style
}
```


## A Little Example

This example mocks a package and a local file imported by "./src/main.js",

_/src/main.js_
```javascript
import serializer from 'serializepkg';
import someDefaultExport from './someModule.js';

export default () => serializer(someDefaultExport())
```

_/tests/main.js_
```javascript
test('should mock modules and local files', async t => {
  const main = await esmock('../src/main.js', {
    serializepkg: {
      default: obj => JSON.stringify(obj)
    },
    '../src/someModule.js' : {
      default: () => ({ foo: 'bar' })
    }
  });

  // Because `serializepkg` is mocked as a function calling JSON.stringify()
  // and `someDefaultExport` is mocked as a function returning { foo: 'bar' }
  t.is(main(), JSON.stringify({ foo: 'bar' }));
});
```

## A Lazy Example

Use `esmock.p(...)` to mock `await import`'d modules. When `esmock.p` is used, mock definitions are saved and returned later, when a module is imported dynamically. For example, let's use `esmock.p()` to test another file using `await import('eslint')`,

_loadConfig.js_
``` javascript
export default async function loadConfig (config) {
  const eslint = await import('eslint');

  return new eslint.ESLint(config);
};
```

_loadConfig.test.js_
``` javascript
test('should mock module using `async import`', async t => {
  const loadConfig = await esmock.p('./loadConfig.js', {
    eslint : { ESLint : o => o }
  });

  t.is(await loadConfig('config'), 'config');

  // the test runner ends each test process to free memory
  // you probably don't need to call purge, demonstrated below,
  esmock.purge(loadConfig);
});
```

## Typescript

`esmock` can be chained with [ts-node/esm][11] to mock typescript files. See [the examples here.][12]

Typescript-support is a recent thing that comes with chained loader calls, [added in node v18.6.0.][10]

[10]: https://github.com/nodejs/node/releases/tag/v18.6.0
[11]: https://github.com/TypeStrong/ts-node#node-flags-and-other-tools
[12]: https://github.com/iambumblehead/esmock/tree/master/spec


## Problems, node-v16.13.0

[When typescript support was added,][20] esmock began failing in some releases of v16, such as node v16.13.0. **Use the latest minor version of node v12, v14, v16 or v18 with `esmock`,** because those are used in the `esmock` unit-test pipeline.


[20]: https://github.com/iambumblehead/esmock/pull/68#issuecomment-1191884521


## Problems, exporting

`esmock` might return definitions in un-expected ways, due to different ways export is used. Consider these changes,
```diff
-const module1 = await esmock('./module1.js')
+const { default: module1 } = await esmock('./module1.js')

-const module2 = await esmock('./module2.js')
+const module2 = (await esmock('./module2.js')).default
```

`esmock` may also mock definitions in un-expected ways. Consider these changes,
```diff
const module1 = await esmock('./module1.js', {
+  () => 'the exported default value'
-  default: () => 'the exported default value'
})

const module2 = await esmock('./module2.js', {
+  namedValue: 'mock123'
-  default: { namedValue: 'mock123' }
})

const functionWithProperty = () => {}
functionWithProperty.namedValue = 'mock123'
const module3 = await esmock('./module3.js', {
+  namedValue: 'mock123'
-  default: functionWithProperty
})
```





## Credit

Credit to [Gil Tayar](https://github.com/giltayar) for showing a way to mock modules in his [blog post here.](https://dev.to/giltayar/mock-all-you-want-supporting-es-modules-in-the-testdouble-js-mocking-library-3gh1)
