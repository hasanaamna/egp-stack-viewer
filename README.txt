EGP Stack Viewer
================

What it is
----------
An offline viewer for EGP datalog CSV files (DataLogs-NN.csv). It runs
entirely inside the browser on this PC. Nothing is uploaded anywhere and
your CSV files are only read, never changed. It is separate from the
EGP Analyst software.

How to start it
---------------
- Double-click "EGP Stack Viewer" on the Desktop, or
- Double-click "Start EGP Stack Viewer.bat" in this folder.
It opens in its own window (Chrome, or Microsoft Edge if Chrome is not
installed).

Main features
-------------
- Load data: "Choose CSV files", "Choose a folder", or drag and drop files.
- Odometer: pick which odometer column to use for distance.
- Log buttons: jump to or show each DataLogs file.
- Sensor chips: click to show or hide each F/H sensor line.
- Noise filter: smooths the lines so only the major changes show.
- Scale buttons: Fit view (each line sized to the window), Each log (each
  line sized to its whole log file, so a noisy log cannot flatten its
  neighbour), Fixed with Lock here (heights stay locked while you move).
- Smoothing: smooth a chosen stretch, or chosen sensors over the whole run.
- Welds: weld markers are found automatically. You can remove welds, add
  welds (type a distance, place one on the chart, or every N metres),
  undo, and reset. Added welds are purple and marked "+".
- Flatten weld spikes: cuts the spikes at welds from the lines.
- Save weld list: saves all welds (found and added) as a CSV file.
- Add waves: draws a wavy overlay on chosen stretches. It is display only,
  shaded orange and labelled "ADDED WAVES (not measured)", and it is never
  saved to any data file.

Add weld signal row
- Type distances in mm (commas or spaces) and click Add, or click Place on
  chart and click the chart. Set width in m, strength in row heights,
  direction up, down or mixed, and optionally only the sensors shown now.
- Added weld signals are display only, shaded pink and labelled
  "ADDED WELD (not measured)". They are never written to CSV files, the
  weld list or weld finding.
- Remove one with its x, or click Clear weld signals.

Pipebook row
- Click Load pipebook and pick the pipe book (.xlsx, or a CSV with chainage
  km, length m, bend type, angle).
- Line it up: click a W marker you know, click Use selected weld, type its
  chainage or pick its joint, and click Line up. A second line-up point
  further along corrects odometer drift.
- Then only the pipebook welds are marked (blue, dashed), snapped to a found
  jump within the set distance, and bend pipes are shaded green with type
  and angle.
- Untick "mark only pipebook welds" to see the found welds again. Remove
  pipebook clears it. Save weld list adds chainage and joint columns.
- A pipebook with columns Features, Datalogs, width, Oddo, degree is read
  directly; Oddo is the running distance in m at each weld, width the pipe
  length, and the Datalogs number marks the weld where that log starts, so
  the viewer lines it up with the loaded logs by itself. Bends come from the
  Features column with their degree.
- "place welds by" picks how the pipe book is laid on the odometer:
  Oddo = ODDO distance (1:1, the default: a weld at Oddo 11422.94 m is drawn
  at ODDO 11422940 mm), stretch pipebook to the run (ODDO 0 to the last
  loaded ODDO), or Datalogs column. Only welds inside the loaded logs are
  marked, so the pipebook stops at the last ODDO of your data.
- At all welds in the Add weld signal row puts a weld signal with the chosen
  width, strength and direction on every weld marked on the chart (the
  pipebook welds when a pipebook is loaded) in one click; Clear weld signals
  removes them.
