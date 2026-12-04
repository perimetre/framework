---
'@perimetre/ui': patch
---

Drop the optional `@googlemaps/google-maps-services-js` peer dependency. No component imports it: `FieldGooglePlacesAutocomplete` loads Google Maps in the browser through `@googlemaps/js-api-loader`. The package pins `query-string` 7, which pulls in `decode-uri-component` 0.2.2, flagged by GHSA-vcc3-ghjq-m6fr and GHSA-qr28-fpjm-wq7f with no fix on that line. Apps that installed it only for `@perimetre/ui` can remove it.

Move `@ladle/react` from `dependencies` to `devDependencies`. It runs the package's story server and no shipped code imports it, so apps no longer install Ladle and its dependencies with `@perimetre/ui`. Apps that run Ladle must list `@ladle/react` in their own `devDependencies`.
