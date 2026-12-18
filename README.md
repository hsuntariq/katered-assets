# katered-assets

Static assets for the Katered app, served by GitHub Pages (free CDN).
Public by design: the app downloads these files at runtime.

Layout: `/v1/models`, `/v1/videos`. Never overwrite a published
version folder; add `v2/` and bump `ASSET_VERSION` in the app instead.
