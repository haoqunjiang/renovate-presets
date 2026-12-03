# Haoqun's Renovate Presets

Personal presets for [Renovate](https://github.com/renovatebot/renovate).

## Usage

Add this into `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>haoqunjiang/renovate-presets:npm.json5"
  ]
}
```

### Node.js versions

`npm.json5` includes `node.json5`, which keeps Node.js versions in step with the [Node.js release schedule](https://github.com/nodejs/Release#release-schedule):

- Whatever pins a single release line follows the active LTS: `@types/node`, `.nvmrc`, `.node-version`, `actions/setup-node`, `engines.node` ranges like `^24.1.0`, etc.
- `engines.node` ranges that admit several release lines, like `>=22` or `^22.18.0 || >=24.12.0`, lose a release line once it reaches end-of-life.

For packages that have to run on every maintained Node.js release line, which is typically the case for libraries, add `node-oldest-maintained.json5`.
`@types/node`, `@tsconfig/node*` and `engines.node` then follow the oldest maintained release line instead of the active LTS:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>haoqunjiang/renovate-presets:npm.json5",
    "github>haoqunjiang/renovate-presets:node-oldest-maintained.json5"
  ]
}
```

Or apply it to some of the files only. List the tsconfig files too, so that their `extends` moves along with `@tsconfig/node*` in `package.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>haoqunjiang/renovate-presets:npm.json5"
  ],
  "packageRules": [
    {
      "matchFileNames": ["package.json", "tsconfig.json"],
      "extends": ["github>haoqunjiang/renovate-presets:node-oldest-maintained.json5"]
    }
  ]
}
```

## Useful Links

- [Renovate Configuration Options](https://docs.renovatebot.com/configuration-options/)
- [Renovate Presets](https://docs.renovatebot.com/config-presets/)
