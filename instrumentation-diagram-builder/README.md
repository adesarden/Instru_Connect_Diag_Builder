# Instrumentation Connection Diagram Builder

A simple web-based tool for creating instrumentation connection diagrams using LabVolt devices.

## How to use

1. Open `index.html` in a modern browser (Chrome, Firefox, Edge, Safari).
2. Drag devices from the left panel onto the canvas.
3. Use **Select / Move** mode to move or resize devices.
4. Use **Draw lines** mode to connect devices (straight or freehand).
5. Click **Capture & Generate Moodle HTML** to export the diagram as an image + HTML snippet you can paste into Moodle.

## Project structure

```
.
├── index.html          # Main application (≈18 KB)
├── devices/            # Device images (compressed PNGs)
│   ├── 1.png … 23.png
└── README.md
```

## Notes

- Fully offline / standalone — no internet required after download.
- Original single-file version was ~5.1 MB due to embedded base64 images.
- Images have been extracted and lightly compressed (≈22% smaller).
- Safe to upload to GitHub or host as a GitHub Page.
