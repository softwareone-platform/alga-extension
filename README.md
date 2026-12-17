# SoftwareOne Extension for Alga PSA

An [Alga PSA](https://algapsa.com) extension that brings the SoftwareOne Marketplace into the MSP and client portals. It lets you browse agreements, subscriptions, orders and billing statements from SoftwareOne, and turn statements into Alga invoices.

To install a prebuilt bundle and configure it, see the [installation guide](docs/installation/INSTALL.md).

## How it works

The extension has two parts, both shipped in one bundle:

- **UI** ([src/ui/](src/ui/)): a React 19 app (Vite, Tailwind CSS, TanStack Query, React Router) that Alga renders in an iframe under the **SoftwareOne** menu item. It has separate views for MSP users and client portal users.
- **Backend** ([src/backend/](src/backend/)): TypeScript request handlers compiled to a WASM component that Alga runs per request. It proxies the SoftwareOne API, stores configuration in Alga key-value storage, and creates invoices.

Types shared by both live in [src/shared/](src/shared/). The [manifest.json](manifest.json) declares the extension's capabilities and every API endpoint.

## Development

Requires Node.js 20.19+ or 22.12+ (the range Vite 7 supports).

```bash
npm install
cp .env.example .env

npm run dev          # Start the UI dev server
npm run lint         # Run ESLint
npm run build        # Build UI, backend and WASM component into dist/
npm run build:alga   # Build, then pack dist/bundle.tar.zst with the Alga CLI
npm run deploy       # Bump the manifest version and upload the bundle to Alga PSA
```

## Things to know

- Backend code runs in a QuickJS WASM runtime, so it must be fully synchronous: no `async`/`await`, promises or timers. See [src/backend/CLAUDE.md](src/backend/CLAUDE.md).
- The Alga gateway rejects any request whose method and path are not listed under `api.endpoints` in [manifest.json](manifest.json). Add an entry whenever you add a route or call a new `/swo/...` path.
- The extension shows as **Unconfigured** after install until a SoftwareOne API endpoint and token are saved in its Settings tab.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
