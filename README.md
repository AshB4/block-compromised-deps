# block-compromised-deps

A tiny install-time guard for Node projects that blocks known-compromised dependency versions before they land in your project.

Current blocked versions:
- `axios@1.14.1`
- `axios@0.30.4`

## What it checks
- `package.json`
- `package-lock.json`
- `npm-shrinkwrap.json`
- `pnpm-lock.yaml`
- `yarn.lock`
- `node_modules/axios/package.json`

## Why use it
If a compromised package version shows up in a direct dependency, a lockfile, or an already-installed copy, installs should fail loudly instead of quietly proceeding.

## Quick start
1. Copy `block-compromised-deps.mjs` into your project, for example:
   - `scripts/security/block-compromised-deps.mjs`
2. Add a `preinstall` hook to your `package.json`:

```json
{
  "scripts": {
    "preinstall": "node scripts/security/block-compromised-deps.mjs"
  }
}
```

3. Optional: force a known-safe axios version with overrides:

```json
{
  "overrides": {
    "axios": "1.14.0"
  }
}
```

## Example package.json
```json
{
  "name": "my-app",
  "private": true,
  "type": "module",
  "scripts": {
    "preinstall": "node scripts/security/block-compromised-deps.mjs"
  },
  "overrides": {
    "axios": "1.14.0"
  }
}
```

## Supported package managers
- npm
- pnpm
- yarn classic / Berry

The script is best for Node/JS dependency workflows. It is not a general-purpose supply-chain scanner for non-Node ecosystems.

## Updating the blocked list
Edit the `BLOCKED` map near the top of the script.

Example:
```js
const BLOCKED = {
  axios: new Set(["1.14.1", "0.30.4"]),
  someOtherPackage: new Set(["2.3.4"]),
};
```

## Notes
- This is a hard fail guard, not a malware cleanup tool.
- If a bad version was already installed during a compromise window, treat the environment as potentially compromised and rotate secrets as appropriate.
- Prefer native `fetch` where practical if you do not actually need `axios`.
