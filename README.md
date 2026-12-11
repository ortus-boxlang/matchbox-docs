# MatchBox Documentation

Official documentation for [MatchBox](https://github.com/ortus-boxlang/matchbox), the portable Rust implementation of BoxLang. The site is built with bxSites from Markdown in `docs/` and published at [matchbox.boxlang.io](https://matchbox.boxlang.io/).

## Build and preview

Install BoxLang and bxSites, then run:

```sh
boxlang bxSites build
boxlang bxSites audit
boxlang bxSites serve --port=8081
```

The preview uses port 8081 because port 8080 is often already in use. npm shortcuts are also available: `npm run build`, `npm test`, and `npm run serve`. Each authored page receives a generated 1200x630 Open Graph image under `site/assets/og/` during the build.

Edit the current (1.x) docs in `docs/versions/1.x/`; it is published at the site root, and its navigation tree is `docs/versions/1.x/nav.json`. `docs/versions/0.x/` is the frozen 0.x documentation, published at `/versions/0.x/`; change it only to fix a broken link. `docs/assets/` and `docs/data/` are shared by both versions. Site configuration is in `bxsites.yaml`. `site/` is generated output and must not be edited by hand.

## Function reference

`docs/versions/1.x/reference/functions/` and `docs/data/functions.json` are generated from the MatchBox source by `tools/gen-bif-reference.mjs`; do not edit them by hand. With a MatchBox checkout next to this repository, `node tools/gen-bif-reference.mjs ../matchbox` regenerates them and `npm run test:functions` checks them. The `Function Reference` workflow runs that check against MatchBox `develop` on every pull request, on pushes to `main` and daily.

## Playground

The browser playground is published at `/playground/`, and the home page has a small live REPL. The layout is `docs/.overrides/bootstrap/playground.bxm`; the WebAssembly runtime, worker and editor scripts are in `docs/assets/playground/`. The Rust crate that builds the runtime is `playground-runtime/` (it needs the sibling `../matchbox` checkout, the `wasm32-unknown-unknown` target and `wasm-bindgen-cli` 0.2.114). Rebuild with `bash tools/build-runtime.sh` and check the shipped WASM with `npm run test:playground`.
