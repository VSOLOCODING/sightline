# Sightline

Youtube video for help : https://www.youtube.com/watch?v=qD2FDiKuA3M
---
**An offline video eye tracker by ezcool entites.**

Sightline analyzes faces and eye movement in uploaded videos. Choose a section, select a person, and explore estimated gaze direction with adjustable overlays. The app runs locally in your browser.

> **About gaze estimates:** Sightline can estimate eye movement and gaze direction. It cannot reliably determine the exact object or point a person is looking at. The gaze target is a visualization, and results can be wrong.

## Contents

- [Getting started](#getting-started)
- [Features](#features)
- [How to use Sightline](#how-to-use-sightline)
- [Understanding the results](#understanding-the-results)
- [Exporting results](#exporting-results)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Troubleshooting](#troubleshooting)
- [Privacy](#privacy)
- [Support](#support)
- [License and credits](#license-and-credits)

## Getting started

1. Download `Sightline.html` from this repository or its release.
2. Open the file in a recent version of Chrome or Edge.
3. Upload a video and choose a start and end point using the timeline markers, sliders, or time fields.
4. Select **Analyze section**. When analysis finishes, select a face to inspect it.

No account, installation, or internet connection is needed after downloading the HTML file. Video playback and MP4 export depend on the codecs supported by your browser.

## Features

- Detect up to five faces at once and choose whose results to view.
- Merge face tracks when the same person receives multiple numbers.
- View eye positions, estimated gaze lines, motion trails, and an eye movement chart.
- Adjust overlays independently and set a known gaze reference for a fixed camera shot.
- Export measurements as CSV or render the selected section as an MP4 video with the chosen overlays.
- Process video locally, without uploading it to a server.

## How to use Sightline

### Choose a section

After uploading, use the **Start** and **End** controls above the player. You can type times in seconds, move the sliders, or drag the two markers on the video's timeline. The displayed timestamps include milliseconds.

For example, set **Start** to `120` and **End** to `150` to analyze the section from two minutes to two minutes and thirty seconds. Select **Analyze section** to begin. Use **Choose another section** to analyze a different part later.

Sections of up to 30 seconds use up to 30 analysis samples per second. Longer sections use fewer samples to speed up processing. The app shows progress and an estimated time remaining.

### Pick a person

Select a face in the video or choose its numbered button under **Track**. The selected person's overlays, chart, and measurements will appear. Choose **All faces** to show everyone again.

Face numbers represent estimated tracks. A person may get another number after a cut, overlap, or long absence. If that happens, use **Merge faces** after analysis and choose the number to keep. Two tracks that appear in the same frame cannot be merged.

### Adjust the overlays

Use the switches in the **Overlays** panel to show or hide the face box, iris markers, gaze direction, and motion trails independently. The **Line length** slider adjusts the gaze line. Select **Show eye close-ups** for a closer view of the detected eyes.

### Set a gaze reference

For a fixed camera shot, you can align the visualization to a point you know the person is looking at.

1. Select the person and pause on a frame where their eyes are clearly visible.
2. Select **Set gaze reference**.
3. Click the known point in the video.

The marker follows from that reference as the estimated eye and head positions change. It can still drift, so recheck it as the person moves and set a new reference after a camera cut. Select **Clear** to remove it.

## Understanding the results

The gaze marker shows an **estimate**, not an exact point of attention. A reference point can help align the marker for a fixed camera shot, but the estimate can drift when the camera or person moves. Set a new reference after a camera cut.

Small faces, side profiles, covered eyes, poor lighting, and rapid movement can make tracking unreliable. A dashed marker can indicate an estimated eye position between clear detections. Face numbers can change or be assigned incorrectly after cuts or overlaps.

The eye movement chart shows how far an iris moves from the midpoint between the eye corners, as a percentage of eye width. Use the **Both eyes** menu to view the available eyes together or separately. Click the chart to move to a moment in the video. The chart and CSV use the original readings, so gaps can appear there even when the visual overlay is smoothed.

Sightline isn't a calibrated research or medical eye tracker.

## Exporting results

### CSV measurements

Select **Export CSV** after analysis to download the measurements. The file includes timestamps, face numbers and boxes, eye states, iris positions, relative movement, and estimated gaze directions. Select one person to export their track, or choose **All faces** to export all tracks.

### Annotated MP4

Choose the person and overlays you want, then select **Export video**. Sightline renders the analyzed section with your current overlay settings and audio when supported. It uses direct encoding, so export doesn't have to wait for the video to play in real time.

Export speed depends on the section length, video resolution, and your device. MP4 export requires browser support for the necessary video and audio codecs.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` | Play or pause |
| `←` / `→` | Step between analysis samples |
| `G` | Toggle the gaze overlay |
| `O` | Show or hide overlays |
| `F` | Enter or exit fullscreen |
| `M` | Mute or unmute |

## Troubleshooting

**My video won't open.** Try a recent version of Chrome or Edge and an H.264 MP4 or a browser-supported WebM. Some codecs aren't available in every browser.

**No face or eye is detected.** Try a section where the face is larger, better lit, and less obstructed. A face in profile may only have its eye region marked, and an eye may be too small or hidden to measure.

**One person has several numbers.** After analysis, use **Merge faces** to combine tracks that belong to the same person. Automatic matching can make mistakes, especially around cuts or overlaps.

**The marker isn't on the object I expect.** The line is an estimate, and the point at its end is a visualization. For a fixed camera shot, try setting a known gaze reference and rechecking it as the person moves.

**Analysis or export is slow.** Try a shorter section or a lower-resolution video. Processing speed depends on the video and your computer.

## Privacy

Sightline processes video locally in your browser. Replacing the video or closing the page clears the analysis from the app. Files you choose to export are saved through your browser.

## Support

If you would like to support the project, you can send Bitcoin to the address below. The app also includes a QR code under **Support**.

```text
bc1qk4x8pnn2jj66pz8g5t0uu7ner026rrlhx9wq70
```

## License and credits

Sightline's own code is offered under the MIT License. The full license appears in the app under **How it works → Credits and licenses → Sightline**. Copyright © 2026 ezcool entites.

Sightline bundles third-party components with their own terms, including MediaPipe, OpenCV YuNet, ONNX Runtime Web, Mediabunny, Manrope, and IBM Plex Mono. Their notices and license text are available in the same section of the app. Mediabunny is licensed under MPL 2.0, and its source location is included in its license tab.

Before redistributing the bundled app, verify the terms of the separate Google Face Landmarker model bundle and make sure the third-party notices and source availability requirements are met.
