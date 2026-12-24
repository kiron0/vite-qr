# Changelog

## 1.2.1

### Easier to scan

- The QR code is dark on white with a border, so cameras can read it on dark terminals too.

### Dev server

- Explains that `--host` is needed when the server only accepts connections from this computer, instead of printing a code that cannot work.
- Adds your `base` path to the address.
- Warns once while you are offline, then prints the code when you are connected.
- `includeHosts` and `excludeHosts` also apply when the code is printed again.

### `vite-qr init`

- Keeps trailing commas, line breaks and the indentation of `package.json`.
- Uses `import` in `.js` configs written as ES modules.
- Exits with an error when the package could not be installed.

### Package

- Works with TypeScript 5 and 6.
- Needs Node.js 20 or newer.

## 1.2.0

- `vite-qr init` works with plugin lists that end in `.filter(Boolean)`.

## 1.1.0

- `vite-qr init` adds `--host` to your `dev` script.

## 1.0.0

- First release, with the Vite plugin, `vite-qr init` and `vite-qr doctor`.
