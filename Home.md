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
const targetModuleExports = await esmock(
  './to/module.js', // path to target module being tested
  { ...childmocks }, // mock definitions imported by target module
  { ...globalmocks } // mock definitions imported everywhere
);
```

- **`targetModuleExports`**: Anything the `targetModule` exports.
- **`childMocks`**: **_Optional_** Modules imported into `targetModule` that you want to mock.
- **`globalMocks`**: **_Optional_** Modules that you always want to mock, even if they're not directly imported by `targetModule`.

The `targetModuleExports` is the default export, or it can be destructured to retrieve named exports.
```javascript
const defaultExport = // Grabbing the default export
   await esmock('../src/my-module.js', childMocks, globalMocks)
const { default: defaultExport, namedExport } = // Grabbing both default and named
   await esmock('../src/my-module.js', childMocks, globalMocks)
```

The `*mocks` parameters follow the below syntax:
```javascript
childMocks | globalMocks = {
  'core-module-name': {
    default: __mock_value__,
    namedExport: __mock_value__
  },
  'npm-package-name': {
    default: __mock_value__,
    namedExport: __mock_value__
  },
  '../relative/path/to/imported/file.js': {
    default: __mock_value__,
    namedExport: __mock_value__
  }
}
```
Where `__mock_value__` could be a `string`, `function`, `class`, or anything else, depending on the module/file you're importing in your target.

## Example mocking

Here's an example, mocking a named module, as well as a local JS file. In this example, we're testing `./src/main.js` and mocking the modules and files it imports.

_./src/main.js_
```javascript
import serializer from 'serializepkg';
import someDefaultExport from './someModule.js';

export default () => {
  return serializer(someDefaultExport());
}
```

_./tests/main.js_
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

## Example mocking await import

Before `esmock` returns a module, by default it deletes mocked definitions for that module. When mocking 'await import',  use `esmock.p( ... )` rather than `esmock( ... )` so that mocked definitions won't be deleted and async imports may use them during test runtime after the module is returned.

For example, let's test a file using `await import('eslint')`,

_usesAwaitImport.mjs_
``` javascript
export default async function usesAwaitImport (config) {
  const eslint = await import('eslint');

  return new eslint.ESLint(config);
};
```

Use `esmock.p()` to load that file. Many unit-test frameworks end the process or thread holding each test, freeing important parts from memory and you might not need to call purge as demonstrated below,
``` javascript
test('should mock module using inline async import`', async t => {
  const usesAwaitImport = await esmock.p('./local/usesAwaitImport.mjs', {
    eslint : { ESLint : o => o }
  });

  t.is(await usesAwaitImport('config'), 'config');

  esmock.purge(usesAwaitImport); // esmock.purge clears the cache
});
```


## Credit

Credit to [Gil Tayar](https://github.com/giltayar) for showing a way to mock modules in his [blog post here.](https://dev.to/giltayar/mock-all-you-want-supporting-es-modules-in-the-testdouble-js-mocking-library-3gh1)
