# RAM Watch demo
<!-- #codex -->

[Watch the GIF](images/ram-watch-demo.gif) · 30 December 2026 UTC · English · 1160 × 820 · 13.75 seconds · silent loop

## Recording

Codex captured the installed RAM Watch v2.0 panel on Yury's Mac. A Swift helper used macOS Accessibility to open Memory details, close it and press Mark slowdown. Window-only capture with macOS screencapture excluded the desktop. Freeze Guard stayed in Dry run.

The recording shows a deliberate marker during normal use. The earlier incident involving 725 processes is a separate part of the project history.

## Edit and verification

Codex assembled the GIF with ImageMagick 7.1.2-35. No generated UI, simulated readings or audio. The source was 48 captures at four per second. Eight distinct panel states were kept in order, with a longer hold on the saved sample. The captions and orange outlines are overlays. A process-detail line was masked for privacy.

The marker at 16:11:39 UTC was checked against the local event log. The caption rounds CPU to one decimal place, divides used memory by total memory and converts swap bytes to decimal GB. The final live CPU reading differs because monitoring continued after the click.

The public copy is linked above. Source captures, intermediate edits and recording scripts stay outside this repository. Yury requested a demonstration of the running app after reviewing the sample screenshots. Codex checked all eight exported states and adjusted the outline to keep the memory details legible.
