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


## Install

```shell
$ npm install --save-dev esmock
```

_**Note: For versions of node prior to v20.6.0,** "--loader" command line arguments must be used with `esmock` as demonstrated below. Current versions of node do not require "--loader"._
```json
{
  "name": "give-esmock-a-star",
  "type": "module",
  "scripts": {
    "test": "node --loader=esmock --test",
    "test-mocha": "mocha --loader=esmock",
    "test-tap": "NODE_OPTIONS=--loader=esmock tap",
    "test-ava": "NODE_OPTIONS=--loader=esmock ava",
    "test-uvu": "NODE_OPTIONS=--loader=esmock uvu spec",
    "test-tsm": "node --loader=tsm --loader=esmock --test *ts",
    "test-ts": "node --loader=ts-node/esm --loader=esmock --test *ts",
    "test-jest": "NODE_OPTIONS=--loader=esmock jest",
    "test-tsx": "⚠ https://github.com/esbuild-kit/tsx/issues/264"
  },
  "jest": {
    "runner": "jest-light-runner"
  }
}
```

## Hello World
``` javascript
import test from 'node:test'
import assert from 'node:assert/strict'
import esmock from 'esmock'

test('should mock hello world', async () => {
  const hello = await esmock('../src/hello.js', {
    '../src/icons': { world: '🌎' }
  })
  
  assert.strictEqual(hello('world'), '🌎')
})
```

## Decide Strict or Partial

Before using esmock, decide which mocking type suits your tests —"strict mocking" or "partial mocking".

**Strict mocking** _**replaces**_ original module definitions with mock definitions
```javascript
mockStrict = mockDefs
```
**Partial mocking** _**merges**_ original module definitions with mock definitions
```javascript
mockPartial = Object.assign(await import('/module.js'), mockDefs)
```

**Strict mocking** is recommended for safety and clarity. For each mocked-module, the test context must define every name imported to the mock tree. When imported names are renamed in source files, mocking test files must be updated with those names. Both requirements are seen as features by advocates of strict mocking.

**Partial mocking** is recommended for brevity and simplicity. It allows the test context to define only test-relevant mocked-module definitions. For some situations, it makes sense to import and export all original definitions, while only stubbing those specifically mocked definitions.

**Neither strict nor partial mocking are specifically recommended by esmock's author.** esmock supports both strict and partial mocking and uses partial mocking by default,
 * to use "partial mocking" import and use `esmock(...args)`
 * to use "strict mocking" `import { strict as esmock } from 'esmock'` or use `esmock.strict(...args)`


## Call esmock

`esmock` returns an imported module with an import tree composed of original and mock definitions,
```javascript
await esmock(
  './to/module.js', // filepath to the source module being tested
  { ...childmocks }, // mock definitions imported by the source module, directly
  { ...globalmocks }) // mock definitions imported anywhere in the source import tree
```

Child and global "mocks" passed to `esmock` are both defined the same way,
```javascript
const mocks = {
  // package
  eslint: { ESLint: cfg => cfg },

  // core module
  fs: { readFileSync: () => 'returns this globally' },

  // global variable
  import: { fetch: () => ({ res: 200 }) },

  // local file
  '../src/main.js': { start: 'go' },

  // subpath
  '#feature': { release: () => 'release time' },

  // default and/or named exports
  '../src/hello.js': {
    default: () => 'world',
    exportedFunction: () => 'foo'
  },

  // short-hand default exports
  '../src/init.js': () => 'init'
}
```

## Call esmock, basic

This example mocks a local file and a package,

_/src/main.js_
```javascript
import serializer from 'serializepkg'
import someDefaultExport from './someModule.js'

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
  })

  // Because `serializepkg` is mocked as a function calling JSON.stringify()
  // and `someDefaultExport` is mocked as a function returning { foo: 'bar' }
  t.is(main(), JSON.stringify({ foo: 'bar' }))
})
```
 * [examples, using esmock](https://github.com/iambumblehead/esmock/blob/master/tests/tests-node/esmock.node.test.js)



## Call esmock, strict

Use `esmock.strict` or `import { strict } from 'esmock'` to use strict mocking that _**replaces**_ (rather than merges) original module definitions with mock definitions. To demonstrate the difference, a target module and its usage with esmock,

_logpath.js_
```javascript
import p from 'path'

console.log({
 dir: p.dirname('/dog.png'),
 base: p.basename('./dog.png')
})
```

_logpath.test.js_
```javascript
import esmock, { strict } from 'esmock'

esmock('./logpath.js', { path: { basename: () => 'cat.png' } })
// "dir: /, base: cat.png"

strict('./logpath.js', { path: { basename: () => 'cat.png' } })
// Error "The requested module 'path' does not provide an export named 'dirname'"

esmock.strict('./logpath.js', { path: { basename: () => 'cat.png' } })
// Error "The requested module 'path' does not provide an export named 'dirname'"
```
The "strict mocking" behaviour uses the mock definition with "basename" only and "dirname" is never defined, resulting in a runtime error.
 * [examples, strict mocking](https://github.com/iambumblehead/esmock/blob/master/tests/tests-node/esmock.node.test.js#L421-L435)


## Call esmock, strictest

Use `esmock.strictest` or `import { strictest } from 'esmock'` to use the strictest version of esmock that requires every module imported to the target module to be mocked.
```javascript
const strictestTree = await esmock.strictest(
  '../local/importsCoreLocalAndPackage.js', {
    path: { basename: () => 'core' },
    '../local/usesCoreModule.js': { readPath: () => 'local' },
    'form-urlencoded': () => 'package'
  }
)

assert.deepEqual(strictestTree.corePathBasename(), 'core')
assert.deepEqual(strictestTree.localReadSync(), 'local')
assert.deepEqual(strictestTree.packageFn(), 'package')

await assert.rejects(async () => esmock.strictest(
  '../local/importsCoreLocalAndPackage.js', {
    '../local/usesCoreModule.js': { readPath: () => 'local' },
    'form-urlencoded': () => 'package'
  }
), {
  name: 'Error',
  message: new RegExp(
    'un-mocked moduleId: "node:path" \\(used by .*importsCoreLocalAndPackage.js\\)')
})
```

 * [examples, strictest mocking](https://github.com/iambumblehead/esmock/blob/master/tests/tests-node/esmock.node.test.js#L437-L487)


## Call esmock, globals

Add mock global definitions to an 'import' namespace. This example mocks the global variable 'fetch'. A new line is added to the top of the mocked file at runtime, which imports the mocked global definition like this; `import { fetch } from 'file:///esmock.js'`

_req.js_
``` javascript
export default async url => fetch(url + '?limit=10')
```

_req.test.js_
``` javascript
const mockedReq = await esmock('../src/req.js', {
  import: {
    fetch: () => '[["jim",1],["jen",2]]'
  }
})

await mockedReq() // '[["jim",1],["jen",2]]'
```

 * [examples, global mocking](https://github.com/iambumblehead/esmock/blob/master/tests/tests-node/esmock.node.global.test.js)



## Call esmock, await import

Use `esmock.p(...)` to mock `await import`'d modules. When `esmock.p` is used, mock definitions are saved and returned later, when a module is imported dynamically. For example, let's use `esmock.p()` to test a different file that calls `await import('eslint')`,

_loadConfig.js_
``` javascript
export default async function loadConfig (config) {
  const eslint = await import('eslint')

  return new eslint.ESLint(config)
}
```

_loadConfig.test.js_
``` javascript
test('should mock module using `async import`', async t => {
  const loadConfig = await esmock.p('./loadConfig.js', {
    eslint: { ESLint: o => o }
  })

  t.is(await loadConfig('config'), 'config')

  // the test runner ends each test process to free memory
  // you probably don't need to call purge, demonstrated below,
  esmock.purge(loadConfig)
})
```
 * [examples, mocking await import](https://github.com/iambumblehead/esmock/blob/master/tests/tests-node/esmock.node.test.js#L305-L335)


## Call esmock, typescript

`esmock` can be chained with [ts-node/esm][11] or [tsm][13] to mock typescript files. See [the examples here.][12] Situations that use sourcemaps and transpiled sources may require tests to specify a `parentUrl`, usually `import.meta.url`, to define the relative location from which mocked modules are located.

The parentUrl can be defined as the second param, and `esmock` then uses a different call signature where third and fourth params define child and global mocks,
```javascript
await esmock(
  './to/module.js', // filepath to the source module being tested
  import.meta.url, // parentUrl from which mocked modules should be resolved
  { ...childmocks }, // mock definitions imported by the source module, directly
  { ...globalmocks }) // mock definitions imported anywhere in the source import tree
```

Calling `esmock` with a parentUrl as the second parameter,
```javascript
test('should locate modules from parentUrl, transpiled location', async () => {
  const indexModule = await esmock('../index.js', import.meta.url, {
    os: { hostname: () => 'local' }
  });
  
  assert.strictEqual(indexModule.getHostname(), 'local')
})
```

Calling `esmock` without a parentUrl. Used when without separated transpiling steps
```ts
import test from 'node:test'
import assert from 'node:assert'
import esmock from 'esmock'
import type Rabbit from '../rabbit.js'

test('specify the type of export returned', async () => {
  const rabbit = await esmock<Rabbit>('../rabbit.js', {
    '../util.js': {
      multiply: (numbers: number[]): number => (
        numbers.reduce((acc, n) => acc *= n, 1))
    }
  })

  assert.equal(rabbit.makebabies(), '🐇🐇🐇🐇🐇🐇🐇🐇🐇🐇🐇🐇🐇')
})
```

 * [examples, chaining loaders][12]
 * [examples, defining parentUrl](https://github.com/iambumblehead/esmock/blob/master/tests/tests-source-map/src/__tests__/index.test.ts)
 * [examples, using ts and jest,](https://github.com/iambumblehead/esmock/tree/master/tests/tests-jest-ts) jest-light-runner required


[10]: https://github.com/nodejs/node/releases/tag/v18.6.0
[11]: https://github.com/TypeStrong/ts-node#node-flags-and-other-tools
[12]: https://github.com/iambumblehead/esmock/tree/master/tests
[13]: https://www.npmjs.com/package/tsm


## Call esmock, jest

[`jest-light-runner`](https://github.com/nicolo-ribaudo/jest-light-runner) must be used to enable `--loader` with jest, as in [the example test here](https://github.com/iambumblehead/esmock/blob/master/tests/tests-jest/package.json). Set `jest-light-runner` as the jest runner and use NODE_OPTIONS like one of these,
 * `NODE_OPTIONS=--loader=esmock jest`,
 * `NODE_OPTIONS="--loader=esmock --experimental-vm-modules" jest --config jest.config.cjs`
 * [examples, using jest](https://github.com/iambumblehead/esmock/tree/master/tests/tests-jest)
 * [examples, using ts and jest,](https://github.com/iambumblehead/esmock/tree/master/tests/tests-jest-ts) jest-light-runner required


## Call esmock, absent module

Use the option param `isModuleNotFoundError: false` to mock modules not installed,
```javascript
test('should mock vue package, even when package is not installed', async () => {
  const component = await esmock('../local/notinstalledVueComponent.js', {
    vue: {
      h: (...args) => args
    }
  }, {}, {
    isModuleNotFoundError: false
  })

  assert.strictEqual(component()[0], 'svg')
})
```

 * [examples, mocking vue package not installed](https://github.com/iambumblehead/esmock/blob/master/tests/tests-node/esmock.node.test.js)


## Call esmock, yarn pnp

`esmock` is unable to resolve pnp modules due to [resolver](https://github.com/iambumblehead/resolvewithplus) limitations. To fix that issue, `esmock` supports custom resolvers (since version [2.5.3](https://github.com/iambumblehead/esmock/releases/tag/v2.5.3)) through `resolver` property in options object.

Here is a simple PnP resolver:

```javascript
import { isBuiltin } from "node:module";
import { pathToFileURL } from "node:url";
// https://yarnpkg.com/advanced/pnpapi#requirepnpapi
import pnpapi from "pnpapi";

export const resolver = (id, parent) => {
  // required according to https://nodejs.org/dist/latest-v20.x/docs/api/esm.html#resolution-algorithm-specification
  if (isBuiltin(id)) {
    return id.startsWith("node:") ? id : `node:${id}`;
  }

  // special module id used by esmock, PnP engine can't handle it properly
  if (id === "import") {
    return null;
  }

  const path = pnpapi.resolveRequest(id, parent);

  // esmock accepts file URL instead of regular path
  return path !== null ? pathToFileURL(path).href : null;
};
```

And usage example:

```javascript
import { resolver } from "./resolver.js";

await esmock("./module.js", { ApnpModule: { foo: () => "bar" } }, null, {
  resolver,
});
```

Previous workaround - to use `module.createRequire` as seen below. Credit to @tpluscode for [describing this approach.](https://github.com/iambumblehead/esmock/issues/235)
``` javascript
import test from 'node:test'
import assert from 'node:assert/strict'
import esmock from 'esmock'
import module from 'module'

const require = module.createRequire(import.meta.url)

test('mock a module from another workspace', async () => {
  const sut = await esmock('./module.js', {
    [require.resolve('ApnpModule')]: {
      foo: () => 'bar'
    }
  })

  assert.equal(sut(), 'bar')
})
```

 * [examples, issue with description](https://github.com/iambumblehead/esmock/issues/235)
 * [related discussion](https://github.com/wooorm/import-meta-resolve/issues/10) regarding resolution of pnp modules


<!--
### configuration

esmock can be called with an optional configuration object as the fourth parameter. The example below features all of the currently available options and their default values.
``` javascript
await esmock(`../example.js`, localmocks, globalmocks, {
  // should esmock throw an error when a mocked module is not found?
  // when false, dependencies can be mocked without being installed
  //
  // default is `true`
  isPackageNotFoundError: true,
  
  // from which relative location should modules be resolved?
  // sometimes it is necessary to define 'import.meta.url' here,
  // when transpiled sources are used
  //
  // default is the location of the callee file
  parent: (new Error).stack.split('\n')[2],

  // should "strict mocks" be used?
  // when true, mock definitions are not modified or merged with
  // original module definitions. Strict mocking is also available
  // through `esmock.strict`
  // default is `false`
  strict: false,

  // should esmock auto-purge values it uses before returning a value?
  // when false, esmock will save mock definitions so that they can be
  // used later on. this is useful when `await import` is used and needs
  // to import a mocked value --this keeps the mocked value around for
  // that time when import is called
  // default is `true`
  purge: true
})
```
-->



## Older Node Versions

`esmock` technically works in Node v14 and possibly still v12. Node v14 was removed from the `esmock` test pipeline due to un-solvable npm-related issues that break the pipeline; https://github.com/npm/cli/issues/2663 



## Problems or Edge Cases

Sometimes, when a module uses a complex export definition, `esmock` must return `{ default }` rather than `default`. This is normal and sometimes necessary. Consider these different definitions returned by `esmock`,
```javascript
const module1 = await esmock('./module1.js')
const { default: module2 } = await esmock('./module2.js')
const module3 = (await esmock('./module3.js')).default
```

Similarly, some mock definitions must define default explicitly as `{ default }`. Consider these mock definitions,
```javascript
const functionWithProperty = () => {}
functionWithProperty.namedValue = 'mock123'

const mocked = await esmock('./mymodule.js', {
  module1: () => 'the exported default value',
  module2: { default: () => 'the exported default value' },
  module3: { namedValue: 'mock123' },
  module4: { default: { namedValue: 'mock123' } },
  module5: { default: functionWithProperty }
})
```


## Credit

Credit to [Gil Tayar](https://github.com/giltayar) for showing a way to mock modules in his [blog post here.](https://dev.to/giltayar/mock-all-you-want-supporting-es-modules-in-the-testdouble-js-mocking-library-3gh1)
