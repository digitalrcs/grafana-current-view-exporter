---
title: 'Troubleshooting'
description: 'Diagnose missing export controls, incomplete captures, and download failures.'
sidebar_position: 5
---

## The export action is missing

Confirm the app is enabled for your Grafana organization and that you use Grafana 12.4 or later. Open a dashboard panel menu and look under **Extensions** for **Export current dashboard**. The app is not listed as a panel visualization. Restart Grafana after replacing plugin metadata and reload the browser page.

## Panels are missing or incomplete

Expand collapsed sections and make the required content visible before capture. Dashboard capture scrolls progressively, but it does not visit other tabs, advance table pages, or expand collapsed rows. Enlarge panels whose internal scrollbars hide content.

Review captured and failed panel counts, warnings, and the downloaded image. Failed panels can leave a partial image. A stalled scroll, unresolved loading state, or rendering failure is not a successful complete capture. Retry after the dashboard settles and report the exact warning if it persists.

## An image is blank or text is difficult to read

Some third-party panels, WebGL content, cross-origin assets, or custom fonts may not capture correctly. Try **Capture current panel** to isolate the affected visualization. Large dashboard images can be downscaled to browser canvas limits; check warnings and use a smaller capture when labels are unreadable.

## Values change while exporting

Capture is progressive, not a single instant. Grafana can load lazy panels during scrolling and scheduled refreshes can continue. If appropriate, manually disable automatic refresh and wait for charts to settle. The exporter does not pause refresh for you.

## PDF conversion fails

The PNG remains available after a conversion error or **Cancel PDF**. Download it and inspect it before retrying. PDF pages contain images rather than searchable text. Oversized rows are scaled to fit a page; refer to [PDF output](pdf.md).

If these checks do not resolve the problem, [report an issue](https://github.com/digitalrcs/grafana-current-view-exporter/issues) with Grafana and plugin versions, browser details, and a sanitized reproducer. Omit credentials, customer records, and sensitive dashboard content.
