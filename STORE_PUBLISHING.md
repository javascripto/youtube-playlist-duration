# Store publishing

The `Publish Browser Stores` workflow is triggered after a GitHub Release is
published. It can also be run manually with an existing release tag.

The workflow never stores credentials in the repository. Configure these
GitHub Actions secrets before enabling automatic store submissions:

## Chrome Web Store

- `CWS_PUBLISHER_ID`
- `CWS_EXTENSION_ID`
- `CWS_CLIENT_ID`
- `CWS_CLIENT_SECRET`
- `CWS_REFRESH_TOKEN`

The Chrome Web Store API cannot create the first store item. Upload the first
version and complete the Store listing and Privacy tabs in the Developer
Dashboard manually. After that, the workflow uploads the ZIP and submits it
for review through the API.

## Firefox Add-ons (AMO)

- `AMO_JWT_ISSUER`
- `AMO_JWT_SECRET`

The Firefox manifest already has a stable `browser_specific_settings.gecko.id`.
The workflow uses `web-ext@10.8.0` with the listed channel and the metadata in
`amo-metadata.json`. Mozilla still controls review and publication status.

## Update behavior

The release version is defined by `package.json`. The build copies that version
into both generated manifests, so future releases only need a version bump in
`package.json` before pushing to `main`.
