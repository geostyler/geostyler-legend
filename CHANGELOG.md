## [6.0.0](https://github.com/geostyler/geostyler-legend/compare/v5.2.1...v6.0.0) (2026-12-11)

### ⚠ BREAKING CHANGES

* **deps:** Node.js ^22.22.2 or >=24.15 is now required.

### Bug Fixes

* adds timeout in test for legend renderer ([b71c5ab](https://github.com/geostyler/geostyler-legend/commit/b71c5ab567f002bf1048c24e76279f33fc68d649))
* **test:** add explicit font size in svg rendering ([aba5d1c](https://github.com/geostyler/geostyler-legend/commit/aba5d1cdc9844a299b77312e11fd39a914deb2b1))
* **test:** add missing arguments in method call ([33816bf](https://github.com/geostyler/geostyler-legend/commit/33816bf9b78b3d7e89a45d73211886d01ab44b35))
* **test:** remove null cast as number for maxWidth ([bb3c769](https://github.com/geostyler/geostyler-legend/commit/bb3c769e8f9c442114309498ee27bb65ff45279e))
* **types:** build new LegendConfiguration for legends from configs ([c52bbb8](https://github.com/geostyler/geostyler-legend/commit/c52bbb8f8ad7bdf18291ec240f40dfd046d86939))
* **types:** fix d3 selection typing in SvgOutput ([092eba9](https://github.com/geostyler/geostyler-legend/commit/092eba9e870220dfb27aad9d796933900f4f1f52))
* **types:** initialize canvas and context in PngOutput constructor ([c672852](https://github.com/geostyler/geostyler-legend/commit/c672852e9fc69c396ad6568310e93ff93ed54e30))
* use bun test as test command ([2e59652](https://github.com/geostyler/geostyler-legend/commit/2e59652dab1dbc7d060c327354688085703a37d0))

### Build System

* **deps:** update dependencies ([a0492b4](https://github.com/geostyler/geostyler-legend/commit/a0492b4e2d089c5dabe08784a1cb2bb33ce3c5ec))

## [5.2.1](https://github.com/geostyler/geostyler-legend/compare/v5.2.0...v5.2.1) (2026-02-02)

### Bug Fixes

* add trusted publisher workflow and update dependencies ([#515](https://github.com/geostyler/geostyler-legend/issues/515)) ([4c852bb](https://github.com/geostyler/geostyler-legend/commit/4c852bbaf62f9fb4a9088ab302c53e83507a3334))

## [5.2.0](https://github.com/geostyler/geostyler-legend/compare/v5.1.1...v5.2.0) (2025-08-14)

### Features

* fit content column width ([#508](https://github.com/geostyler/geostyler-legend/issues/508)) ([ad328c2](https://github.com/geostyler/geostyler-legend/commit/ad328c2f049632b50f8e32e672f6e60b91321b58))

### Bug Fixes

* **legend-item-ellipsis:** fix minor code to improve quality ([dee9705](https://github.com/geostyler/geostyler-legend/commit/dee97050bc5d8031166e8f3dc4313c012fa5bcb9))
* **legend-item-font-size:** update README with the new param ([070c091](https://github.com/geostyler/geostyler-legend/commit/070c0917ffbdddcca71d2f4dfef282b09d662049))
* **legend-item-overflow:** edit tests to match with additions ([7de42e8](https://github.com/geostyler/geostyler-legend/commit/7de42e8db66b11cd7c227e33d55a9c216bd311b9))
* **legend-item-overflow:** implement legend item overflow ([7d40e3f](https://github.com/geostyler/geostyler-legend/commit/7d40e3fd460036e45d62baf91184a1b662be6de1))

## [5.1.1](https://github.com/geostyler/geostyler-legend/compare/v5.1.0...v5.1.1) (2025-07-21)

### Bug Fixes

* ensure style images are loaded before legend icons rendering ([cc0867d](https://github.com/geostyler/geostyler-legend/commit/cc0867ddcf8a3d1a46dbae71d9a2d79d861bb516))

## [5.1.0](https://github.com/geostyler/geostyler-legend/compare/v5.0.1...v5.1.0) (2025-07-04)

### Features

* add icon size parameter in renderer configuration options object ([e94c803](https://github.com/geostyler/geostyler-legend/commit/e94c8039d88ffa106195453be3866aecf603b568))
* update dependencies and switch to bun ([33f3756](https://github.com/geostyler/geostyler-legend/commit/33f37560598a53de809da306689124c88221a480))
* update geostyler-openlayer-parser dependency ([06e2ba7](https://github.com/geostyler/geostyler-legend/commit/06e2ba737f290bee5fd0219d220f2b8ec2c52aa6))

### Bug Fixes

* add some basic type checks ([25eb984](https://github.com/geostyler/geostyler-legend/commit/25eb9845b03c180122417acb8ce8ec75138bc46f))
* **doc:** provide an updated sample code and document parameters ([4aff953](https://github.com/geostyler/geostyler-legend/commit/4aff9532c66dbb0a40832ed8599c37d3f2b03533))

## [5.0.1](https://github.com/geostyler/geostyler-legend/compare/v5.0.0...v5.0.1) (2024-11-27)


### Bug Fixes

* update geostyler dependencies ([b5bcebc](https://github.com/geostyler/geostyler-legend/commit/b5bcebce21eccd607839cce75e1b924cecd1c974))

## [5.0.0](https://github.com/geostyler/geostyler-legend/compare/v4.0.1...v5.0.0) (2024-06-25)


### ⚠ BREAKING CHANGES

* Switches to an esm build, so you might need to
adapt your imports and reconfigure your bundler.
* Built file locations are different, so you may need
to update your imports.

### Features

* add semantic release ([5a3df14](https://github.com/geostyler/geostyler-legend/commit/5a3df14ddadcf63a99e38582a757959cef4858bd))
* use vite & esm build ([634d9d4](https://github.com/geostyler/geostyler-legend/commit/634d9d4796680ca7956b3b33a4efd76ec7a5379a))


### Bug Fixes

* cleanup package.json ([6dc07c9](https://github.com/geostyler/geostyler-legend/commit/6dc07c9fd6171a6691368085af48878032bfff69))
* **deps:** update dependency @types/d3-selection to v3.0.10 ([0297309](https://github.com/geostyler/geostyler-legend/commit/02973093295a4bb53814a1f879af4b941587fb86))
* exclude src folder in build ([26bc5dc](https://github.com/geostyler/geostyler-legend/commit/26bc5dcae43ff3e3c505e27ea5b76f5eea50d3bf))
* remove coveralls ([f901018](https://github.com/geostyler/geostyler-legend/commit/f90101886b499d61d66779ccc1f93e5e95a2b295))
* remove coveralls ([9b1256a](https://github.com/geostyler/geostyler-legend/commit/9b1256a41f5ad1e390d3a167a26584f8cead7502))
* remove dependabot ([94f8442](https://github.com/geostyler/geostyler-legend/commit/94f8442bdca41fe7f7f08f2bc466e44814e8289d))

## [5.0.0-next.4](https://github.com/geostyler/geostyler-legend/compare/v5.0.0-next.3...v5.0.0-next.4) (2024-06-25)


### Bug Fixes

* remove coveralls ([f901018](https://github.com/geostyler/geostyler-legend/commit/f90101886b499d61d66779ccc1f93e5e95a2b295))

## [5.0.0-next.3](https://github.com/geostyler/geostyler-legend/compare/v5.0.0-next.2...v5.0.0-next.3) (2024-06-25)


### Bug Fixes

* remove coveralls ([9b1256a](https://github.com/geostyler/geostyler-legend/commit/9b1256a41f5ad1e390d3a167a26584f8cead7502))

## [5.0.0-next.2](https://github.com/geostyler/geostyler-legend/compare/v5.0.0-next.1...v5.0.0-next.2) (2024-06-21)


### Bug Fixes

* exclude src folder in build ([26bc5dc](https://github.com/geostyler/geostyler-legend/commit/26bc5dcae43ff3e3c505e27ea5b76f5eea50d3bf))

## [5.0.0-next.1](https://github.com/geostyler/geostyler-legend/compare/v4.0.1...v5.0.0-next.1) (2024-06-21)


### ⚠ BREAKING CHANGES

* Switches to an esm build, so you might need to
adapt your imports and reconfigure your bundler.
* Built file locations are different, so you may need
to update your imports.

### Features

* add semantic release ([5a3df14](https://github.com/geostyler/geostyler-legend/commit/5a3df14ddadcf63a99e38582a757959cef4858bd))
* use vite & esm build ([634d9d4](https://github.com/geostyler/geostyler-legend/commit/634d9d4796680ca7956b3b33a4efd76ec7a5379a))


### Bug Fixes

* cleanup package.json ([6dc07c9](https://github.com/geostyler/geostyler-legend/commit/6dc07c9fd6171a6691368085af48878032bfff69))
* **deps:** update dependency @types/d3-selection to v3.0.10 ([0297309](https://github.com/geostyler/geostyler-legend/commit/02973093295a4bb53814a1f879af4b941587fb86))
* remove dependabot ([94f8442](https://github.com/geostyler/geostyler-legend/commit/94f8442bdca41fe7f7f08f2bc466e44814e8289d))
