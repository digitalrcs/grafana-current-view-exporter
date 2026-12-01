# Changelog

## 1.3.1 - 2026-12-01

- Patch cross-spawn and zod; use upstream react-use 17.6.1 to replace its vulnerable cookie dependency.
- Patch ws, websocket-driver and websocket-extensions development dependencies for newly indexed security advisories.
- Bundle versioned multi-page catalog documentation with source and distribution validation.

## 1.3.0 - 2026-11-05

- Add browser-local PDF download alongside PNG for current-panel and whole-dashboard captures.
- Reuse the frozen capture without another dashboard traversal or datasource request.
- Paginate landscape A4 output at panel-row boundaries and scale oversized rows intact; include page numbers.
- Load pdf-lib only when PDF is requested, support cancellation, and retain PNG download if PDF conversion fails.
- PDFs are image-based snapshots and inherit existing capture-readiness and image-resolution limitations.

## 1.2.5 - 2026-10-30

- Fix tall-dashboard capture on Grafana 12.4.0 by selecting the document scroller when body overflow is propagated to the viewport.
- Reject stalled or incomplete dashboard traversal instead of reporting success with only the initially visible panels.
- Defer offscreen panel shells until they enter the viewport; verify rendered chart traces in every cell of the regression PNG.
- Add a fresh, unscrolled 16-panel TestData regression dashboard and verify all 16 captures, PNG height, and scroll restoration.
- Pin Grafana 12.4.0 and 13.3.0 in the browser-test matrix in addition to dynamically resolved versions.
- Keep the supported minimum at Grafana 12.4.0.

## 1.2.4 - 2026-10-30

- Prepare the first Community-signed release after Grafana's review approval.
- Require signing configuration for release builds instead of silently producing an unsigned archive.
- Update the Help build label and signed-release submission instructions; capture behavior is unchanged.
- Include the previously merged brace-expansion security patch and plugin-update workflow repair.
- Upgrade the signing tool to v4 and the CI/release runtime to Node 24; remove the vulnerable basic-ftp dependency and update source-map-js to 1.2.2 after security preflight.
- Leave the reviewer's optional catalog installation-text and theme-token improvements for a future version.

## 1.2.3 - 2026-09-27

- Expand the packaged catalog README with illustrated examples, installation and usage instructions, capture scope, privacy boundaries, and practical limitations.
- Align the repository README with the catalog guide and distinguish the shared demo from the standalone reviewer environment.
- Refresh the catalog gallery with an actual exported dashboard PNG and current capture controls, using only the bundled Grafana TestData example.
- Document Update submission for the existing Grafana review instead of creating a duplicate submission.
- Refresh qs to 6.16.0 and react-router-dom to 6.30.6 within existing dependency ranges to address release-preflight security findings.

## 1.2.2 - 2026-09-18

- Include all catalog-review fixes from the v1.2.1 source tag, whose release was blocked by dependency validation.
- Update transitive fast-uri to 3.1.8 and js-yaml to 4.3.2 / 3.15.2 to resolve the five high-severity advisories reported by Grafana's release validator.

## 1.2.1 - 2026-09-18 (source tag only; not published)

- Declare an open-ended Grafana minimum version (`>=12.4.0`) for catalog compliance.
- Fix dashboard capture when all panels fit on screen and no ancestor currently overflows.
- Select the dashboard's own scroll viewport instead of unrelated sidebar or dialog scrollbars, and correct document-scroll coordinates.
- Replace the duplicate app-page heading with three-step instructions, bundled screenshots, and capture behavior guidance.
- Resolve the correct app-page title both with and without a trailing slash in its URL.
- Add regression tests for non-scrolling dashboards, unrelated scrollbars, and responsive app instructions.

## 1.2.0 - 2026-08-13

- Replace the verbose export dialog with compact Help, Cancel, Capture current panel, and Capture dashboard controls.
- Move capture behavior, materialized-panel details, and exporter build information behind the Help control.
- Keep capture progress, failure details, and PNG download actions contextual to the active export.
- Add current catalog screenshots for the compact, Help-expanded, and successful dashboard-capture states.

## 1.1.1 - 2026-08-12

- Support Grafana 12.4 and 13.0 panel DOM identities through the legacy `data-viz-panel-key` fallback.
- Prefer modern `data-viz-panel-id` roots when both generations of panel identity are present, preventing duplicate snapshots.
- Make the E2E scroll-restoration assertion follow the actual scrollable panel ancestor across Grafana versions.

## 1.1.0 - 2026-08-12

- Add progressive whole-dashboard capture from the current browser session.
- Preserve layout using dashboard scroll-container coordinates and restore the original viewport in `finally`.
- Retain compressed panel PNG blobs, then compose a bounded final PNG with automatic downscaling for browser canvas limits.
- Continue past individual panel failures and report discovered, captured, and failed panel counts.
- Keep the proven current-panel zero-requery path available alongside the new dashboard action.
- Add a self-contained Grafana TestData reviewer environment, catalog screenshot, public documentation, and Community-submission guidance.

## 1.0.1 - 2026-08-12

- Resolve Grafana scenes panels by normalized ID, scene path, or a unique exact materialized title.
- Display the exporter build in the capture dialog so stale browser bundles are apparent.

## 1.0.0 - 2026-08-12

- Scaffold the Grafana app plugin with official plugin tools.
- Add the supported dashboard panel-menu extension and Grafana-native modal.
- Discover and visually order materialized panels through an isolated adapter.
- Add observable loading, error, resize, mutation, canvas, and SVG stability checks.
- Prefer Grafana 13's alpha panel screenshot service with an `html-to-image` fallback.
- Capture and download one already-rendered panel as a PNG Blob.
- Add unit tests and a browser E2E zero-datasource-request assertion.
- Integrate the plugin into the shared DigitalRCS Grafana 13.1.3 environment on port 3001.
- Normalize Grafana scenes DOM identities such as `panel-2` to panel-menu context ID `2`.
