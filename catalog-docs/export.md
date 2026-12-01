---
title: 'Export a panel or dashboard'
description: 'Capture rendered panels and inspect the result before downloading.'
sidebar_position: 2
---

1. Open your dashboard and choose the time range and variables.
2. Expand the sections you want to include and wait for charts, tables, and other panel content to finish rendering.
3. Open a panel's menu and select **Extensions → Export current dashboard**.
4. Choose **Capture current panel** for that panel, or **Capture dashboard** for the dashboard's panels. Select **Help** for behavior and status details.
5. When **Capture ready** appears, check any warnings and select **Download PNG** or **Download PDF**.

Choose the capture scope without leaving the dashboard. During capture, **Cancel capture** stops the operation; dashboard capture restores the original scroll position.

### Check the result before sharing

The dashboard completion dialog box reports the image dimensions, captured panel count, and any warnings. A failed panel does not stop the remaining panels from being captured, so a completed image can still be partial. Open the downloaded PNG and confirm that the panels and text you need are present.

The filename is based on the selected panel or dashboard title. The screenshots above show the export controls and completion state; the first image on this page is the downloaded PNG itself.

## Review the exported content

The output contains captured panel areas and their layout. It omits surrounding Grafana navigation, dashboard headings, variable controls, and the time picker. Expand the sections you need before capture. Internal table pagination and collapsed content are not expanded automatically.

Refer to [Capture behavior](capture-behavior.md) for query activity and compatibility limits, and [PDF output](pdf.md) for converting the same capture.

## Illustrated example

![An actual four-panel PNG export from the synthetic reviewer dashboard.](img/export-dashboard-example.png)

An actual four-panel PNG export from the synthetic reviewer dashboard.
