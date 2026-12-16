# 3d-inventory-schema

The engine-independent form of an item container, as JSON Schema 2020-12 (`inventory.schema.json`).

A container has a slot count, a stack limit and a list of items by id and total quantity. The schema does not say what an item is: ids belong to the game. Any runtime can read and write it; the Unity adapter is [`3d-unity-inventory`](../3d-unity-inventory).

`examples/backpack.json` is a valid container.

### Install and use from npm

The schema is published as the npm package [`@wawjs/3d-inventory-schema`](https://www.npmjs.com/package/@wawjs/3d-inventory-schema). The package ships JSON only (no code): `inventory.schema.json`, the example, and the docs. Its version is `<schemaVersion>.x.y`: the schema is `schemaVersion` 1, so the package major is 1 (package `1.0.0` carries `schemaVersion` 1). The `$id` is not changed.

```sh
npm install @wawjs/3d-inventory-schema
```

In Node (ESM) with Ajv 2020-12:

```js
import Ajv2020 from 'ajv/dist/2020.js';
import addFormats from 'ajv-formats';
import inventorySchema from '@wawjs/3d-inventory-schema/inventory.schema.json' with { type: 'json' };

const ajv = new Ajv2020({ strict: true, allErrors: true });
addFormats(ajv);

const validate = ajv.compile(inventorySchema);
if (!validate(document)) console.error(validate.errors);
```

In a bundler (Vite, webpack, esbuild) the same import works: JSON modules with the `type: 'json'` import attribute are supported, and nothing needs `require`. The example is exported too: `@wawjs/3d-inventory-schema/examples/backpack.json`. Unity and other runtimes keep linking to the file in this repository. See [`AI.md`](AI.md) for coding agents and [`BREAKING.md`](BREAKING.md) for changes that need action.

### Status

v1 draft: one container shape, one example.

### Roadmap

- Invalid fixtures and a validation script.
- Per-item stack limits and item metadata, if a second runtime needs them.
