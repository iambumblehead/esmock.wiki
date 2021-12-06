**esmock** provides native ESM import mocking on a per-unit basis.

## install

```shell
$ npm install --save-dev esmock
```

Install `esmock` and update the `test` script in your `package.json` to include --loader=esmock. `esmock` must be used with node's experimental --loader
```json
{
  "type": "module",
  "scripts": {
    "test-uvu": "node --loader=esmock ./node_modules/uvu/bin.js ./spec",
    "test-ava": "ava --node-arguments=\"--loader=esmock\"",
    "test-mocha": "mocha --loader=esmock --no-warnings"
  }
}
```

## mock ESM imports inside unit tests

Mocking is simple and done on a per-unit basis. Each unit in your test file can be mocked differently. The syntax is as follows:
```javascript
const targetModuleExports = await esmock(
  './to/module.js', // path to target module being tested
  { ...childmocks }, // mock definitions imported by target module
  { ...globalmocks } // mock definitions imported everywhere else
);
```

- **`targetModuleExports`**: Anything the `targetModule` exports.
- **`childMocks`**: **_Optional_** Modules imported into `targetModule` that you want to mock.
- **`globalMocks`**: **_Optional_** Modules that you always want to mock, even if they're not directly imported by `targetModule`.

The `targetModuleExports` is the default export, or it can be destructured to retrieve named exports.
```javascript
const defaultExport = // Grabbing the default export
   await esmock('../src/my-module.js', childMocks, globalMocks)
// Grabbing both the default export and a named export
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

## example mocking

Here's an example, mocking a named module, as well as a local JS file. In this example, we're testing `./src/main.js` and mocking the modules and files it imports.

**./src/main.js**:
```javascript
import serializer from 'serializepkg';
import someDefaultExport from './someModule.js';

export default () => {
  return serializer(someDefaultExport());
}
```

**./tests/main.js**:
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

## example mocking await import('modulename')

Before `esmock` returns a module, by default it deletes mocked definitions for that module. When mocking 'await import',  use `esmock.p( ... )` rather than `esmock( ... )` so that mocked definitions won't be deleted and async imports may use them during test runtime after the module is returned.

For example, let's test a file using `await import('eslint')`,

_usesAwaitImport.mjs_
``` javascript
export default async function usesAwaitImport (config) {
  const eslint = await import('eslint');

  return new eslint.ESLint(config);
};
```

Use `esmock.p()` to load that file,
``` javascript
test('should mock module using inline async import`', async t => {
  const usesAwaitImport = await esmock.p('./local/usesAwaitImport.mjs', {
    eslint : { ESLint : o => o }
  });

  t.is(await usesAwaitImport('config'), 'config');

  esmock.purge(usesAwaitImport); // esmock.purge clears the cache
});
```
 Most unit-test frameworks end the process or thread holding each test, freeing important parts from memory and you might not need to call purge.


[0]: http://www.bumblehead.com "bumblehead"
[1]: https://github.com/iambumblehead/esmock/workflows/nodejs-ci/badge.svg "nodejs-ci pipeline"
[2]: https://github.com/iambumblehead/esmock "esmock"
