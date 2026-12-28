# Changelog

Below are the changes that have been made to `mate-window-snap`.

## Version 1.0.45

12/27/2026

### Documentation

- Add the reverse-direction KP4 cross-monitor illustration.

## Version 1.0.44

12/27/2026

### Documentation

- Add clearance below the KP6 title by shifting the monitor composition down.

## Version 1.0.43

12/27/2026

### Documentation

- Increase the spacing between the cross-monitor title and KP6 label.

## Version 1.0.42

12/27/2026

### Documentation

- Enlarge the cross-monitor KP6 label and space the footer notes.

## Version 1.0.41

12/27/2026

### Documentation

- Extend the cross-monitor illustration vertically to fill its canvas.

## Version 1.0.40

12/27/2026

### Documentation

- Remove excess bottom padding from the cross-monitor slide.

## Version 1.0.39

12/27/2026

### Documentation

- Match the cross-monitor slide height and footer layout to the other diagrams.

## Version 1.0.38

12/27/2026

### Documentation

- Change the KP6 arrow and label to the START accent orange.

## Version 1.0.37

12/27/2026

### Documentation

- Ensure the KP6 title label uses the same navy color as its arrow.

## Version 1.0.36

12/27/2026

### Documentation

- Place the KP6 shortcut label beneath the cross-monitor slide title.

## Version 1.0.35

12/27/2026

### Documentation

- Distinguish the cross-monitor arrow and KP6 label with a navy accent.

## Version 1.0.34

12/27/2026

### Documentation

- Separate the KP6 arrow label from its path.

## Version 1.0.33

12/27/2026

### Documentation

- Label the cross-monitor arrow with Super + KP6 and match its color.

## Version 1.0.32

12/27/2026

### Documentation

- Crop excess space below the cross-monitor slide footer.

## Version 1.0.31

12/27/2026

### Documentation

- Remove redundant cross-monitor text and tighten the footer spacing.

## Version 1.0.30

12/27/2026

### Documentation

- Align the explicit cross-monitor arrowhead with the curve.

## Version 1.0.29

12/27/2026

### Documentation

- Draw the cross-monitor arrowhead explicitly for consistent rendering.

## Version 1.0.28

12/27/2026

### Documentation

- Use a renderer-compatible scale for the enlarged cross-monitor arrowhead.

## Version 1.0.27

12/27/2026

### Documentation

- Enlarge the cross-monitor arrowhead and align the Finish legend with its snap region.

## Version 1.0.26

12/27/2026

### Documentation

- Raise the cross-monitor arrow and increase its arrowhead size.

## Version 1.0.25

12/27/2026

### Documentation

- Center the cross-monitor labels and reduce the arrowhead size.

## Version 1.0.24

12/27/2026

### Documentation

- Draw the cross-monitor transition arrow between the centers of the START and FINISH regions.

## Version 1.0.23

12/25/2026

### Documentation

- Extend cross-monitor snap regions to the full half-screen width.

## Version 1.0.22

12/25/2026

### Documentation

- Show the cross-monitor START and FINISH windows filling their complete half-screen snap regions.

## Version 1.0.21

12/25/2026

### Documentation

- Rename the cross-monitor illustration title.

## Version 1.0.20

12/25/2026

### Documentation

- Restyle the cross-monitor illustration to match the README snap diagrams.

## Version 1.0.19

12/23/2026

### Documentation

- Give the KP5 full-area action its own diagram and reorganize the README illustrations.

## Version 1.0.18

12/23/2026

### Documentation

- Add a diagram of snap positions and cross-monitor movement to the README.

## Version 1.0.17

11/12/2026

### Fixed

- Keep Evince half snaps, maximize snaps, and monitor crossings within their target areas without changing other applications.

## Version 1.0.16

11/07/2026

### Fixed

- Limit GTK frame and monitor-crossing adjustments to Pinta windows, preserving previous behavior for other applications.

## Version 1.0.15

11/04/2026

### Fixed

- Use window-manager frame extents without changing GTK client-side decoration handling.

## Version 1.0.14

10/15/2026

### Fixed

- Windows crossing monitors fill the destination monitor's full usable height, removing the gap at the bottom.

## Version 1.0.13

10/13/2026

### Fixed

- Snap and cross-monitor moves fit each monitor's usable area, so a second Super+KP4 no longer bounces the window back to the right monitor.

## Version 1.0.12

10/12/2026

### Fixed

- Fit cross-monitor moves inside the destination's usable area so Marco no longer pushes the window back.
- Removed the direct X11 move fallback added in 1.0.10.

## Version 1.0.11

10/12/2026

### Changed

- Debug mode also appends to `/tmp/mate-window-snap.log` and logs ignored key events.

## Version 1.0.10

10/12/2026

### Fixed

- Apply a direct X11 move/resize fallback for cross-monitor transfers.

## Version 1.0.9

10/12/2026

### Fixed

- Keep cross-monitor resize requests within the destination monitor while preserving window size.

## Version 1.0.8

10/12/2026

### Added

- Opt-in terminal diagnostics for key handling and monitor-crossing decisions.

## Version 1.0.7

10/12/2026

### Fixed

- Expand snap requests by client-side frame extents so the visible window fills the target.

## Version 1.0.6

10/12/2026

### Changed

- Snap windows to full monitor bounds instead of excluding panel work areas.

## Version 1.0.5

10/12/2026

### Added

- Scripts to disable and restore Marco's conflicting keypad shortcuts.

## Version 1.0.4

10/6/2026

### Fixed

- Removed the GTK frame-extents adjustment that reduced the requested snap size.

## Version 1.0.3

10/5/2026

### Fixed

- Account for advertised window-frame extents when snapping so windows align with the requested bounds.

## Version 1.0.2

10/3/2026

### Fixed

- Removed the duplicate direct X resize request so Marco applies the requested window geometry.

## Version 1.0.1

9/29/2026

### Added

- Keyboard snapping for the focused window with Super+numeric keypad shortcuts.
- Side-by-side multi-monitor snapping and work-area detection that keeps MATE panels visible.
- `--version` option for identifying the installed version.