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

Match pipebook with data (added 2026-12-19, second method added the same day)
- Load the pipebook, then click Match with data. There are two methods (the
  box next to the button):
  * Weld spikes + fit (new, the default). It does not use the odometer
    distances of the pipebook; it finds the welds in the raw arm signals and
    lays the pipebook over them one moving stretch at a time.
  * Direct (first version). Looks up every pipebook weld in the welds the
    viewer found, at the position the line-up gives (needs a line-up).
- Why the new method: on the 26 in run the odometer counts also while the tool
  stands still, so a line-up made from the odometer is wrong between the moving
  stretches, and the viewer's own weld finder (60% of sensors jumping together)
  finds only a few welds. A weld shows as a short, very large kick of almost
  all arms together, about 11 m apart. The new detector measures, for every
  row, how many times its usual noise the typical arm moves away from its own
  slow baseline, and takes the isolated peaks that stand out from the level
  around them (only where the arms show the tool is moving). Weld spikes at
  least 4.5x the usual level are used (choose 3.5x sensitive or 7x strict).
  The detector uses the 30 working arms of the 26 in tool (F4, F8, F12 absent,
  F3, F7, F11 with two or three sensors); it is built in the loader.
- What it does with them: stretches = spikes with no gap over 40 m (at least 4
  welds). In each stretch the pipebook welds are laid over the spikes (the
  first three spikes are tried as the anchor, the scale and the search window
  follow the odometer, which reads long or short by a few percent). Result per
  pipebook weld: Match (spike within the set distance, default 1.5 m), Weak /
  partial (only a weak spike there), Not seen (the tool did move there), Cannot
  judge (the tool did not move at that odometer position). Spikes with no
  pipebook weld are listed as Not in pipebook. The table of stretches above
  the result table shows, per stretch, the odometer scale (here 0.92 to 0.93:
  the odometer reads 7 to 8% short), how well a pipebook with the SAME pipe
  lengths IN RANDOM ORDER fits (the honest check) and whether another pipe or
  position fits just as well.
- Pipe shift allowed: 0 uses your line-up (only scale and phase are fitted in
  each stretch); 10 or 50 let a stretch slide along the pipebook; "anywhere"
  tries every position (also used when there is no line-up). Because pipes are
  almost the same length, many places fit equally well, so the weld spacing is
  confirmed but the pipe numbers are not; the stretch table says so.
- Use fit as line-up: every matched weld becomes a line-up point, so the blue
  pipebook welds on the chart sit on the weld spikes inside the stretches.
- Bends (both methods): each bend pipe is checked two ways and compared with
  the plain (straight) pipes of the same stretches: (1) a shift of the sensor
  lines over the bend that goes one way on one side of the pipe and the other
  way on the opposite side, and (2) the change of direction in PITCH/YAW
  across the pipe (only while the tool moves). A bend is judged only when the
  usual direction noise of plain pipes is clearly below its angle; otherwise
  it is Cannot judge. Seen in both = Match, in one = Weak / partial, in none =
  Not seen. Pipes that turn more than plain pipes although the pipebook has no
  bend there are listed as Not in pipebook.
- Only the measured datalog values are used. Added weld, bend and wave signals
  (display only) are ignored by the match.
- Click a row in the table to go there on the chart; ticks, ~ and crosses at
  the top of the chart show the result at each weld, coloured boxes at each
  bend, and a purple bar at the top shows each moving stretch. Save match
  report downloads both tables as a CSV.
- Copies from before the changes: EGP_Stack_Viewer.html.before_match (before
  the first method) and EGP_Stack_Viewer.html.before_match2 (before the new
  method); README.txt.before_match2.
- Bend check with a chance figure (added 2026-12-21): the summary now says how many
  pipebook bends show a turn or sensor shift above the plain-pipe level, how often
  a plain pipe passes the same test, and how likely this many hits are by luck.
  To make it a real test, pin one known bend, tee or marker first (Line up row:
  the ODDO of that point and its pipe), then click Match with data again. With
  the automatic line-up a low score does not show the pipebook is wrong.
- Odometer max_oddo (added 2026-12-21): new choice in the Odometer box. It is the
  highest of the four wheel counts, restarts in every log file, so the viewer
  joins the files end to end. Inside a moving stretch it reads about 0.98 to 0.99
  of the pipebook length (ODDO2 about 0.92), but it also counts while the tool
  stands still. Choose it before loading the logs.
- Copies from before this change: EGP_Stack_Viewer.html.before_match4, README.txt.before_match4.
