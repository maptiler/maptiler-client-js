# MapTiler Client Changelog

## 3.4.1
### Others
- Deprecates the `AI` map style variant
- `expandMapStyle` now types its `style` parameter as `string` (was implicit `any`)
- `npm install` no longer runs format, lint and tests; these now run before publish via `prepublishOnly`

## 3.4.0
### New Features
- Adds `timezone` to available types in Geocoding API

## 3.3.0
### New Features
- Static maps created without a `style` now use Streets v4 (`MapStyle.STREETS`).
- Adds `defaultMapStyle`, the style used when no style is provided.

## 3.2.0
### New Features
- Adds new API client module for MapTiler Routing API (Directions)

## 3.1.0
### New Features
- Adds support for api.maptiler.eu API endpoint via `config` object

### Bug Fixes
- Fixes links in Readme

### Others
- Security dependency updates

## 3.0.2
### Bug Fixes
- Correctly maps Outdoor v4 mapstyle tou `OUTDOOR_V4` namespace.

### New Features
- None

### Others
- Removes version from `.name` field in mapstyle config.

## 3.0.1

### Bug Fixes
- Fixes content of published npm package to contain only necessary files (no change for UMD)

## 3.0.0

### ⚠️ Breaking Changes
- The default styles of Satellite, Hybrid, Dataviz, Outdoor, Winter, Backdrop, Aquarelle, Ocean, Top, Base and Landscape all point to v4 as their default style. V2 styles are still available under under the `_V2` suffixed namespace eg `MapStyle.STREETS_V2.DEFAULT`.

### New Features
- Adds new option `adjustSearchParams` to all functions in `geocoding` module

### Bug Fixes
- Fixes `elevation.batch` skipping the last kernel (group of coordinates) when smoothing the result
- Fixes language helpers `toLanguageInfo` and `areSameLanguages` not working with keys from `Language` enum (like `"ENGLISH"`)
- Fixes language helper `areSameLanguages` to always return boolean (it could return `null` before)

### Others
- Default value of `types` option of Geocoding API Client changed, TSDoc now links to API docs instead of listing the default types explicitly

## 2.7.0

### New Features
- Updates styles to Planet V4.
  - Added:
    - satellite-v4
    - satellite-v4-dark
    - hybrid-v4
    - hybrid-v4-dark
    - dataviz-v4
    - dataviz-v4-dark
    - dataviz-v4-light
    - outdoor-v4
    - outdoor-v4-dark
    - winter-v4
    - winter-v4-dark
    - backdrop-v4
    - backdrop-v4-dark
    - backdrop-v4-light
    - aquarelle-v4
    - aquarelle-v4-dark
    - aquarelle-v4-vivid
    - ocean-v4
    - ocean-v4-dark
    - topo-v4
    - topo-v4-dark
    - topo-v4-pastel
    - topo-v4-topographique
    - base-v4
    - base-v4-dark
    - base-v4-light
    - landscape-v4
    - landscape-v4-dark
    - landscape-v4-vivid
    - openstreetmap-dark
  - Deprecated:
    - Toner


### Bug fixes
- `math.latitudeToMercatorY` now always returns a value that is valid in Web Mercator context.

### Others
- Switches from explicit exported types to inferred types for the `MapStyle`export.
- Adds testing for type and member exports.

## 2.6.0
### New Features
- Bumps 'Streets' & 'Landscape' styles (and their variants) to new v4 styles.
- Adds the new 'Base' style and its variants.
- Namespaces V4 and V2 Styles and adds mechanism for switching to defaults.

### Bug Fixes
None

### Others
- Adds custom deprecation warnings.
- Deprecates the older v2 styles and adds warnings regarding their usage.

## 2.5.1
### New Features
None

### Bug Fixes
None

### Others
`Hybrid` map style is no longer deprecated.

## 2.5.0
### New Features
- `at` and `batch` functions compute elevation on the server using MapTiler Elevation API by default
- Elevation supports Node.js: computed on server when `bufferToPixelData` is not provided
- Added `computeOn` option to force client/server elevation processing
- Added `canParsePixelData` function to check if elevation can be computed on the client

### Bug Fixes
- `bufferToPixelData` can be undefined

### Others
None

## 2.4.0
### New Features
- Added `elevation` option to Geolocation API

### Bug Fixes
None

### Others
None

## 2.3.2
### New Features
None

### Bug Fixes
None

### Others
Added deprecation warning and field for styles that will be deprecated in the future.

## 2.3.1
### New Features
None

### Bug Fixes
- Fixed default export for new styles

## 2.3.0
### New Features
- Additional new map styles as part of the MapStyle Object

### Bug Fixes
None

### Others
None

## 2.2.1
### Bug Fixes
- Fixed incorrect `geocoding: false` for some more languages

## 2.2.0
### New Features
- Exposing ISO languages and non-ISO language separately
### Others
- fixing typos
- languages are now ordered alphabetically

## 2.1.0
### New Features
- Added `continental_marine` and `major_landform` to geocoding type
### Bug Fixes
- Fixed Czech language geocoding flag
### Others
- Languages are now listed in the Client library
- Improved geocoding types and limit documentation

## 2.0.0
### New Features
- Added `matching_text` and `matching_place_name` properties to geocoding feature response
- Added `road` to geocoding `types`
### Others
- Languages are now listed in the Client library

## 1.8.1
### Bug Fixes
- The QuickLRU dependency is not CJS compatible to it is now fully bundled into the CJS bundle
### Others
- Moved somes wrongly positioned deps into devDep

## 1.8.0
### New Features
- Rework of the elevation API to be improve developper experience (new module `elevation`)
- Expoing some geo math with the new `math` module
- synchronized geocoding types with current geocoding API
- added `excludeTypes` option to geocoding API

## 1.7.0
### New Features
- DEM elevation API (https://github.com/maptiler/maptiler-client-js/pull/24)
### Bug Fixes
- `geocoding.byId` can now be used with the apiKey (https://github.com/maptiler/maptiler-client-js/pull/27)
- the Typescript types are now properly exported (https://github.com/maptiler/maptiler-client-js/pull/25)
### Others
- the Typescript `moduleResolution` is now `"Bundler"` (used to be `"Node"`) (https://github.com/maptiler/maptiler-client-js/pull/28)
- updated some dev-dependencies (https://github.com/maptiler/maptiler-client-js/pull/28)
