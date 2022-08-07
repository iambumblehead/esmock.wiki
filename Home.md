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
  eslint: { ESLint: cfg => cfg },

  // define mock definitions for a core module
  fs: { readFileSync: () => 'returns this globally' },

  // define mock definitions for a local file
  '../src/main.js': { start: 'go' },

  // define mock definitions with default and named exports
  '../src/hello.js': {
    default: () => 'world',
    exportedFunction: () => 'foo'
  },

  // define mock definitions with short-hand default exports
  '../src/init.js': () => 'init'
  // for some modules, esmock is unable to apply the short style
}
```


## A Little Example

This example mocks a package and a local file imported by "./src/main.js",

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

## A Lazy Example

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

## A Partial Example

Use `esmock.px(...)` to get a "partial mock" that merges the mock definitions into the original definition, allowing the original definitions to be imported and used inside the mocked space.

```js
test('should suppport partial mocks', async () => {
  const pathWrap = await esmock('../src/pathWrap.js', {
    path: { dirname: () => '/path/to/file' }
  })

  // an error, because path.basename was not defined
  await assert.rejects(async () => pathWrap.basename('/dog.png'), {
    name: 'TypeError',
    message: 'path.basename is not a function'
  })

  // use esmock.px to create a "partial mock"
  const pathWrapPartial = await esmock.px('../src/pathWrap.js', {
    path: { dirname: () => '/home/' }
  })

  // no error, because "core" path.basename was merged into the mock
  assert.deepEqual(pathWrapPartial.basename('/dog.png'), 'dog.png')
  assert.deepEqual(pathWrapPartial.dirname(), '/home/')
})
```

## Typescript

`esmock` can be chained with [ts-node/esm][11] or [tsm][13] to mock typescript files. See [the examples here.][12]

Typescript-support is a recent thing that comes with chained loader calls, [added in node v18.6.0.][10]

[10]: https://github.com/nodejs/node/releases/tag/v18.6.0
[11]: https://github.com/TypeStrong/ts-node#node-flags-and-other-tools
[12]: https://github.com/iambumblehead/esmock/tree/master/tests
[13]: https://www.npmjs.com/package/tsm


## Problems, module resolution

**`esmock` is unable to mock some file-based modules.** This is an area that is improving and if you encounter a module that isn't mocked, feel free to report that and, if possible, submit a demonstration PR with a failing test case.

`esmock` will resolve "conservative" export rules, for example, a single `{ exports: { import: './main.js' } }`. More complicated patterns may yet be un-supported, for example ["#" sign subpath-patterns][38] are still un-supported `{ imports: { '#main': './main.js' } }`.

The plan is to update `esmock` with support for the [import-meta-resolve package,][35] an industrial strength ESM resolver, while continuing to update [the current resolver.][39] Additionally, the nodejs runtime [may one day provide a host function][33] that resolves all modules for `esmock`. [The resolver currently used][39] by `esmock` fails to resolve some export expressions, but [is only ~5.12kB][36] compared to [import-meta-resolve's ~182kB size.][37] Also, the current resolver will locate paths using non-standard extensions, such as ".tsx".

If `import-meta-resolve` were smaller there would be no issue using it. The current resolver, with a few improvements, could be good enough for most use-cases, IMO. The `esmock` resolver doesn't need to catch every error because most error-situations would prevent one from running unit-tests and the resolver only needs to locate local-filesystem modules. The current `esmock` only lacks support for some export patterns --the rest of the behaviour that locates a module's package.json, is perfectly accurate on Windows and Unixy systems.


[20]: https://github.com/iambumblehead/esmock/pull/68#issuecomment-1191884521
[30]: https://github.com/facebook/jest/issues/11786#issuecomment-907136701
[31]: https://nodejs.org/api/esm.html#resolver-algorithm-specification
[32]: https://nodejs.org/api/packages.html#package-entry-points
[33]: https://nodejs.org/api/esm.html#importmetaresolvespecifier-parent
[34]: https://github.com/nodejs/modules/issues/550
[35]: https://www.npmjs.com/package/import-meta-resolve
[36]: https://packagephobia.com/result?p=resolvewithplus
[37]: https://packagephobia.com/result?p=import-meta-resolve
[38]: https://nodejs.org/api/packages.html#subpath-patterns
[39]: https://github.com/iambumblehead/resolvewithplus



## Problems, edge cases

Sometimes, when a module uses a complex export definition, `esmock` must return something like `{ default }` rather than `default`. This is normal and sometimes necessary. Consider these different definitions returned by `esmock`,
```javascript
const module1 = await esmock('./module1.js')
const { default: module2 } = await esmock('./module2.js')
const module3 = (await esmock('./module3.js')).default
```

Sometimes, mock definitions need to be constructed in different ways. Consider these mock definitions,
```javascript
const functionWithProperty = () => {}
functionWithProperty.namedValue = 'mock123'

const mocked = await esmock('./mymodule.js', {
  package1: () => 'the exported default value',
  package2: { default: () => 'the exported default value' },
  package3: { namedValue: 'mock123' },
  package4: { default: { namedValue: 'mock123' } },
  package5: { default: functionWithProperty }
})
```


## Credit

Credit to [Gil Tayar](https://github.com/giltayar) for showing a way to mock modules in his [blog post here.](https://dev.to/giltayar/mock-all-you-want-supporting-es-modules-in-the-testdouble-js-mocking-library-3gh1)
