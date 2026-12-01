---
title: 'Capture behavior and privacy'
description: 'Understand progressive capture, query activity, included content, and browser-local processing.'
sidebar_position: 4
---

## Query activity

**Current-panel capture** uses the selected panel's rendered content. **Dashboard capture** scrolls through the dashboard, captures panels as they become available, and combines their images into one PNG.

The exporter does not call Grafana render endpoints, reload the dashboard, request a refresh, or invoke data source APIs directly. This avoids deliberately starting a separate dashboard-rendering session just to create an image.

It is not a guarantee of zero network traffic or a single instant in time. Grafana can run a panel's normal initial query when scrolling brings a previously unloaded panel into view. Scheduled refreshes, live data, and third-party panel behavior can also change content during capture.

For a more consistent image, let panels settle and manually turn off automatic refresh while exporting, if appropriate for your workflow. The exporter does not pause refresh for you.

## Included content

The dashboard image contains the **captured panel areas and their layout**. It does not add Grafana's navigation, dashboard heading, variable controls, or time picker around the panels.

Capture reflects the content rendered inside each panel. It does not expand collapsed rows, visit other dashboard tabs, advance a table's pagination, or export underlying query rows. Before capturing, expand the desired sections and make important content visible. Enlarge panels when long text or internal scrollbars would otherwise hide part of the result.

## Compatibility limits

- **PNG and image-based PDF output.** There is no JPEG, scheduled report, or server-side export workflow.
- **Panel rendering matters.** The plugin uses Grafana's panel screenshot service when available, with a DOM-based fallback. Some third-party panels, WebGL content, cross-origin images, or custom fonts may not capture as expected.
- **Large dashboards may be reduced in size.** Final images are automatically downscaled when they exceed the composer's browser-canvas limits. A warning identifies that reduction; available browser memory still matters.
- **Capture is progressive, not atomic.** Different panels can be captured at different moments. Inspect the result when working with rapidly changing data.
- **A successful download is not a visual-quality guarantee.** Always inspect exported images before using them in a report.

## Privacy

Captured panel images are processed and composed in your browser. This plugin has no backend or telemetry and does not upload captured images to an external rendering service.

Normal Grafana, data source, and panel-asset requests can still occur. Browser-local generation does not make the dashboard offline. Downloaded PNGs and PDFs may contain sensitive information; review them and follow your organization's sharing policy.
