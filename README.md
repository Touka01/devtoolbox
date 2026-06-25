# DevToolbox

A fast, private collection of everyday developer utilities that runs entirely in the browser. Nothing you paste is ever sent to a server, so it is safe to use with tokens, payloads, and other sensitive data.

[**Live demo**](https://touka01.github.io/devtoolbox/) · built with React

## Why

Most online developer tools send your input to a backend, which is a problem the moment you paste a real JWT or an internal API response. DevToolbox does all of its work locally using native browser APIs, so your data never leaves the page. It also works offline once loaded.

## Tools included

- **JSON Formatter and Validator** — pretty-print, minify, and validate JSON with clear error messages.
- **JWT Decoder** — inspect the header and payload of a token and see its expiry, all locally.
- **Base64 Encoder and Decoder** — full Unicode support in both directions.
- **URL Encoder and Decoder** — percent-encode text for safe use in query strings.
- **Hash Generator** — SHA-1, SHA-256, and SHA-512 using the Web Crypto API.
- **UUID Generator** — bulk generation of cryptographically random version 4 UUIDs.
- **Unix Timestamp Converter** — convert between timestamps and human dates in both directions.

## Tech

- React 18
- Native browser APIs only: Web Crypto for hashing, `crypto.randomUUID` for UUIDs, no third party network calls
- Zero build step, so it deploys to any static host

## Run locally

Because there is no build step, you only need a static file server:

```bash
# from the project folder
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deploy

Push the folder to a repository and enable GitHub Pages on the `main` branch. The app is fully static.

## License

MIT
