# aisles-beauty

The official CLI and JavaScript client for [Aisles Beauty](https://aislesinventory-beauty.com/): makeup, skin care and fragrance, with prices across stores. Read-only, no key.

```sh
npx -y aisles-beauty search "perfume" --city chicago
npx -y aisles-beauty ask "where can I buy perfume in miami"
```

```js
const { createClient } = require('aisles-beauty');
const aisles = createClient(); // https://aislesinventory-beauty.com
const r = await aisles.search({ q: 'perfume', city: 'chicago' });
```

API docs: https://aislesinventory-beauty.com/developers · OpenAPI: https://aislesinventory-beauty.com/openapi.json · MCP: https://aislesinventory-beauty.com/mcp
