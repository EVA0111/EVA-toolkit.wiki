# Laserdisc and tape

Captures of laserdisc, VHS and other analog sources have faults a DVD doesn't. These tools were made for a laserdisc restoration and work on
any NTSC capture. They are **all off** at the start; switch on only what you can see.

They sit in the step they belong to. **Find a setting** at the top of the Filtering page takes you there.

## In Telecine & interlacing

| Tool | Use it when | What it does |
|---|---|---|
| **Field jitter** | vertical edges have a fine zipper, and clean frames are taken for combed | moves the two fields of each frame onto one line before the combing check. Frames where something really moves are left alone |
| **Analog dropouts** | short bright or dark streaks on single lines | removes streaks that the frames before and after confirm |
| **Small combing** | a mouth or an eye shows stacked lines while the rest is clean | rebuilds only those spots from one field |
| **Video overlays** | sparkles, effects or captions were added later and are combed in most frames | go to its first frame and press **+ Overlay starts here**, then to its last frame and press **End here**. In that part the combed, moving areas of every frame are rebuilt |
| **Replaced frames** | one frame is broken, often the first one after a cut | go to the frame and press **`X`**: it shows the next frame instead. `Shift+X` takes the one before. Press again to undo |
| **Combing repair: Thorough** | faint combing at cuts, in pans and credits | looks much closer, and matches the frame again before it repairs. Slower |
| **Anti-aliasing: Thin sloped lines only** | beads or stair-steps on wires, bars and cables | smooths thin sloped lines and nothing else |

## In Colour alignment

| Tool | Use it when | What it does |
|---|---|---|
| **Colour steadying** | colour boils around outlines or in flat areas | averages the colour along the motion with 3 frames before and after. Brightness stays exactly as it is. On a laserdisc it halved the colour flicker |

## In Temporal stabilizer

| Tool | Use it when | What it does |
|---|---|---|
| **Pan shimmer** | thin lines glitter in slow camera moves | averages lines along the move, only where the frames agree. *Pans + zooms* also steadies outlines in slow zooms |
| **Video noise pattern** | every other line is lighter, a fine dot pattern, or rows that flicker | takes the pattern out of the grain in flat areas. The grain itself stays |
| **Moving credits** | the letters of scrolling text shimmer | averages the text along its motion |
| **Credit rolls** | the letters of a long credit roll flicker | builds one clean strip from all frames of the roll and scrolls that. Go to its first frame and press **+ Roll starts here**, then to its last frame and press **End here**. **Build now** makes the strip for the preview (a few minutes); otherwise the export makes it |

## A good order

1. **Analyze**, then look at some moving scenes frame by frame.
2. Zipper on edges in still scenes too? **Field jitter**. Streaks? **Analog dropouts**.
3. Then **Auto** on *Composite artifacts*, *Halos* and *Colour alignment*.
4. Combing left? **Thorough**, then **Small combing**.
5. **Temporal stabilizer** last. Add **Pan shimmer** and **Video noise pattern** if you still see them.
6. Go through the cuts and press `X` on broken frames.
