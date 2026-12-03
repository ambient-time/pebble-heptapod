# Native Heptapod review evidence

I retain the 0.1.2 reports and the screenshots they name; the source is now
0.1.5. These captures predate the optional digital clock and do not validate
the current source or its settings. `validation.json` pins the historical PBW
and source ZIP hashes and records six native target profiles. Each report names
ten time and rollover captures. Emery also has eight one-second motion
frames. Only files named by a report are evidence for its PBW hash;
other retained motion captures belong to earlier releases.

`contact-sheet.png` arranges the 0.1.2 hero, quarter-hour, and evening
captures at native dimensions. It is a derivative review sheet, not a new
render. `emery-motion.gif` sequences the eight 0.1.2 Emery frames at one
second per frame.

`independent-build.json` summarizes the independent source rebuild of 0.1.2.
`correction.json` records the 0.1.2 comparison with 0.1.1; its pinned reference
hashes describe those historical files.

To refresh the evidence, I run the six emulator tests and `make package` as
shown in the main README. Packaging writes reports and captures to
`evidence/<version>/` and distribution files to ignored `build/release/`.

These are emulator observations, not physical-watch readability, battery,
CloudPebble import, or store-publication evidence.

MIT. See [LICENSE](../LICENSE).
