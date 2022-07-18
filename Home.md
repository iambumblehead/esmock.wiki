**esmock** provides native ESM import mocking on a per-unit basis.

## Install

```shell
$ npm install --save-dev esmock
```

After `esmock` is installed, update your package.json's `test` script to use --loader=esmock. `esmock` must be used with node's experimental --loader
```json
{
  "name": "give-esmock-a-star",
  "type": "module",
  "scripts": {
    "test": "node --loader=esmock --test",
    "test-tap": "NODE_OPTIONS=--loader=esmock tap",
    "test-uvu": "NODE_OPTIONS=--loader=esmock uvu spec",
    "test-ava": "NODE_OPTIONS=--loader=esmock ava",
    "test-mocha": "mocha --loader=esmock"
  }
}
```

## Mock ESM imports inside unit tests

Mocking is done on a per-unit basis. Each unit in your test can be mocked differently. The syntax is as follows:
```javascript
const simulatedModule = await esmock(
  './to/module.js', // path to target module being tested
  { ...childmocks }, // mock definitions directly imported by simulatedModule
  { ...globalmocks }) // mock definitions imported anywhere in simulatedModule import tree

// if it can safely do so, esmock returns a "default" export as the simulatedModule
const defaultExport = await esmock(
  '../to/module.js',
  childmocks,
  globalmocks)

// esmock tries to define "named" and "default" exports on the simulatedModule
const { default: defaultExport, namedExport } = await esmock(
  '../to/module.js',
  childMocks,
  globalMocks)
```

Define `childmocks` and `globalmocks` in the same way,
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


## A Little Mocking Example

This example mocks a named module and a local js file. This example tests "./src/main.js" and mocks the modules it imports.

_/src/main.js_
```javascript
import serializer from 'serializepkg';
import someDefaultExport from './someModule.js';

export default () => serializer(someDefaultExport())
```

_/tests/main.js_
```javascript
test('should mock modules and local files at same time', async t => {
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

## An Example Using Await Import

When mocking modules loaded with `await import`, use `esmock.p(...)` rather than `esmock(...)`. When `esmock.p` is used, `esmock` saves mock definitions and they can be used later, when a module is loaded with `await import`. 

For example, let's test a file using `await import('eslint')`,

_loadConfig.js_
``` javascript
export default async function loadConfig (config) {
  const eslint = await import('eslint');

  return new eslint.ESLint(config);
};
```

Use `esmock.p()` to load the file.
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

## Credit

Credit to [Gil Tayar](https://github.com/giltayar) for showing a way to mock modules in his [blog post here.](https://dev.to/giltayar/mock-all-you-want-supporting-es-modules-in-the-testdouble-js-mocking-library-3gh1)
