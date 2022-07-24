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
    "test-tsm": "node --loader=tsm --loader=esmock --test *ts",
    "test-ts": "node --loader=ts-node/esm --loader=esmock --test *ts"
  }
}
```


## How to Call

`esmock` returns a "simulated" module composed of a source module and mock definitions, with syntax as follows:
```javascript
const simulated = await esmock(
  './to/module.js', // filepath to the source module being tested
  { ...childmocks }, // mock definitions imported by the sim module, directly
  { ...globalmocks }) // mock definitions imported anywhere in the sim module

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

Use `esmock.p(...)` to mock `await import`'d modules. When `esmock.p` is used, mock definitions are saved and returned later, when a module is imported dynamically. For example, let's use `esmock.p()` to test a different file that calls `await import('eslint')`,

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

## Typescript, ts-node and tsm

`esmock` can be chained with [ts-node/esm][11] or [tsm][13] to mock typescript files. See [the examples here.][12]

Typescript-support is a recent thing that comes with chained loader calls, [added in node v18.6.0.][10]

[10]: https://github.com/nodejs/node/releases/tag/v18.6.0
[11]: https://github.com/TypeStrong/ts-node#node-flags-and-other-tools
[12]: https://github.com/iambumblehead/esmock/tree/master/tests
[13]: https://www.npmjs.com/package/tsm


## Problems, node-v16.13.0

[When typescript support was added,][20] esmock began failing in some releases of v16, such as node v16.13.0. **Use the LATEST MINOR VERSION of node v12, v14, v16 or v18 with `esmock`,** because those are used in the `esmock` unit-test pipeline.


[20]: https://github.com/iambumblehead/esmock/pull/68#issuecomment-1191884521


## Problems, jest

jest is a popular test runner [that inhibits][30] the use of --loader tools. It bypasses node's runtime and loads everything into a scripted runtime instead. It is not usable with esmock and other --loader-based tools. jest cannot be called or configured in a special way that prevents this limitation.

Will jest be usable with esmock in the future? Probably not. Is it possible to write a jest plugin that allows unit-test mocking? _Probably._ Someone familiar with jest's internal workings will have a better chance of success.


[30]: https://github.com/facebook/jest/issues/11786#issuecomment-907136701


## Problems, edge cases

Sometimes, when a module uses a complex export definition, `esmock` will not return the "default" value automatically. This is normal and sometimes necessary. Consider these different definitions returned by `esmock`,
```javascript
const module1 = await esmock('./module1.js')
const { default: module2 } = await esmock('./module2.js')
const module3 = (await esmock('./module3.js')).default
```

Sometimes, mock definitions need to be constructed in different ways. Consider these mock definitions,
```javascript
const module1 = await esmock('./module1.js', {
  packageone: () => 'the exported default value'
})

const module2 = await esmock('./module2.js', {
  packagetwo: { default: () => 'the exported default value' }
})

const module3 = await esmock('./module3.js', {
  packagethree: { namedValue: 'mock123' }
})

const module4 = await esmock('./module4.js', {
  packagefour: { default: { namedValue: 'mock123' } }
})

const functionWithProperty = () => {}
functionWithProperty.namedValue = 'mock123'
const module5 = await esmock('./module5.js', {
  packagefive: { default: functionWithProperty }
})
```


## Credit

Credit to [Gil Tayar](https://github.com/giltayar) for showing a way to mock modules in his [blog post here.](https://dev.to/giltayar/mock-all-you-want-supporting-es-modules-in-the-testdouble-js-mocking-library-3gh1)
