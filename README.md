<div align="center">

<img src="https://raw.githubusercontent.com/kiron0/vite-qr/main/images/icon.png" alt="" width="96" height="96">

# vite-qr

Open your Vite app on your phone without typing an address.<br>
Start your dev server and scan the QR code in your terminal.

[Website](https://viteqr.js.org) · [npm](https://www.npmjs.com/package/vite-qr) · [Changelog](https://github.com/kiron0/vite-qr/blob/main/CHANGELOG.md) · [Report a bug](https://github.com/kiron0/vite-qr/issues)

[![npm version](https://img.shields.io/npm/v/vite-qr.svg)](https://www.npmjs.com/package/vite-qr)
[![MIT license](https://img.shields.io/npm/l/vite-qr.svg)](https://github.com/kiron0/vite-qr/blob/main/LICENSE)

</div>

## Scan it and test

<img src="https://raw.githubusercontent.com/kiron0/vite-qr/main/images/dev.png" alt="npm run dev prints http://192.168.1.20:5199 and its QR code above the usual Vite output" width="560">

The code appears each time you start the server. Your phone has to be on the same network as your computer.

## Quick start

You need Vite 5 or newer and Node.js 20 or newer. Run this in your project:

```bash
npx vite-qr@latest init
npm run dev
```

`init` installs vite-qr, adds it to your Vite config, and adds `--host` to your `dev` script so your phone can connect.

### Set it up by hand

```bash
npm install -D vite-qr
```

```ts
import { defineConfig } from 'vite';
import viteQRCode from 'vite-qr';

export default defineConfig({
  server: { host: true },
  plugins: [viteQRCode()],
});
```

In a CommonJS config, use `const viteQRCode = require('vite-qr')`.

## And the rest

| Feature                      | Details                                                             |
| ---------------------------- | ------------------------------------------------------------------- |
| **Right address**            | Follows your port, your `base` path and HTTPS                       |
| **Tells you what's missing** | Says so when the server only accepts connections from your computer |
| **Several networks**         | Prints a code for each address, or only the ones you choose         |
| **Waits for Wi-Fi**          | Started offline? The code appears once you are connected            |
| **Monorepos**                | Run `init` from the root when the workspace has one Vite app        |
| **Only in development**      | Does nothing in `vite build`                                        |

## Commands

| Command          | What it does                                     |
| ---------------- | ------------------------------------------------ |
| `vite-qr init`   | Set up vite-qr in your project                   |
| `vite-qr doctor` | Check the setup and say how to fix what is wrong |

| Option for `init` | Purpose                                    |
| ----------------- | ------------------------------------------ |
| `--check`         | Show the changes without writing any files |
| `--skip`          | Do not ask for confirmation                |
| `--force`         | Add the plugin again, even if it is there  |
| `--quiet`         | Print less                                 |

## Settings

Pass them to the plugin, such as `viteQRCode({ once: false })`.

| Setting           | Default          | Purpose                                                         |
| ----------------- | ---------------- | --------------------------------------------------------------- |
| `enabled`         | `true`           | Set to `false` to turn it off                                   |
| `once`            | `true`           | Set to `false` to print again when files change                 |
| `path`            | Your `base` path | Open another page, such as `/login`                             |
| `protocol`        | From your server | `http` or `https`                                               |
| `hostFamily`      | `ipv4`           | `ipv4`, `ipv6` or `all`                                         |
| `includeHosts`    | All addresses    | Use only these addresses                                        |
| `excludeHosts`    | None             | Leave these addresses out                                       |
| `preferInterface` | None             | Put one network first, such as `en0` or `wlan`                  |
| `filter`          | None             | A function that gets each address and returns `true` to keep it |
| `logger`          | `console`        | Your own `log` and `warn` functions                             |

## Use it in your own scripts

| Function                                | What it does                                            |
| --------------------------------------- | ------------------------------------------------------- |
| `printQRCodes(port, options)`           | Print the addresses and codes, and return the addresses |
| `getLocalNetworkUrls(port, options)`    | Return the addresses without printing                   |
| `getPreferredNetworkUrl(port, options)` | Return the first address, or `null`                     |

## Good to know

- With `--host`, anyone on your network can open your dev server. Leave it off on networks you do not trust.
- The code is black on white. When the output goes through another tool, or your terminal has few colors, it uses your theme's colors instead, which some cameras cannot read on a dark theme.
- If your phone cannot connect, check that your firewall allows the port and that the network lets devices reach each other.

Using Next.js? Try [next-qr](https://github.com/kiron0/next-qr).

## Links

[Website](https://viteqr.js.org) · [Changelog](https://github.com/kiron0/vite-qr/blob/main/CHANGELOG.md) · [Report a bug](https://github.com/kiron0/vite-qr/issues) · [MIT license](https://github.com/kiron0/vite-qr/blob/main/LICENSE)
