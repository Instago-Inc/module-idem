module/idem - V8 module

Idem is a tiny placeholder module intended to show the structure of a minimal V8 module in this runtime. It provides a single example export that echoes inputs for quick smoke tests and wiring checks.

Use it as a starting point or a simple probe when validating module loading and call paths. More details about the platform are available at https://instago.ai.

## Technical reference

Exports:
- `example(args)` -> `{ ok, args }`

Usage:
- `const idem = require('idem@latest');`
- `const res = idem.example({ any: 'value' });`

Configuration:
- No required or optional env keys in `env.json`.
- No `configure` export.

Examples:
```js
const idem = require('idem@latest');

const res = idem.example({ hello: 'world' });
// res => { ok: true, args: { hello: 'world' } }
```
