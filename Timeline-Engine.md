> [[Home]] · [[Project Overview]] · [[Architecture]] · [[Runtime Components]] · [[Development Roadmap]] · [[Testing and Compatibility]] · [[Development Guidelines]]

# Timeline Engine

Component page for the `openflash-timeline` crate - the playback model that
owns the display list and drives frames over time.

## Purpose

Flash movies are not just static scenes: they are timelines of frames. The
timeline engine manages the display hierarchy (movie clips, sprites, buttons),
applies frame commands, advances playback at the SWF frame rate, and emits the
events that ActionScript and the rest of the runtime react to.

## Planned scope

- **Frame management** - frame boundaries, labels, frame counts and `ShowFrame`.
- **Movie clips** - `MovieClip` objects as containers with their own timelines.
- **Sprites** - nested timelines without names, and their depth ordering.
- **Animation playback** - play, stop, loop and advance.
- **Frame navigation** - `gotoAndPlay`, `gotoAndStop`, `nextFrame`,
  `prevFrame` and label-based navigation.
- **Timeline events** - enter-frame, frame scripts, load events, and the
  ordering guarantees between them.

## Planned model

- A **display list tree** of display objects with parent/child relationships,
  depth slots and cached transforms.
- Frame commands from SWF control tags (`PlaceObject`, `RemoveObject`,
  `ShowFrame`...) are applied to the tree each frame.
- Each movie clip instance keeps its own playhead, so nested clips animate
  independently.
- A **deterministic clock** abstraction: tests drive frames manually, the real
  runtime drives it from a platform timer.
- Frame scripts execute in a defined order relative to frame changes and
  entering frames.

## Technical direction

- Fixed-timestep playback with explicit catch-up rules when the host falls
  behind.
- No hidden global state: every timeline belongs to a movie instance.
- The timeline engine owns object identity; the VMs refer to display objects
  through handles instead of duplicating state.
- Event dispatch goes through the event system in `openflash-api`.

## Current status

**Planned.** The crate currently defines a validated `FrameRate` type.
No display list or playback logic exists yet.

## Testing requirements

- Unit tests for frame counting, labels and `goto` semantics.
- Fixture SWFs with nested clips and timeline scripts.
- Deterministic playback tests using a manual clock.
- Ordering tests for frame events and script execution.

## Dependencies

- `openflash-swf` for timeline tags.
- `openflash-api` for events and display APIs.
- `openflash-avm1` / `openflash-avm2` for frame scripts.
- `openflash-gfx` renders the resulting display list.

## Related pages

- [[SWF Engine]] - source of frame commands
- [[Graphics Engine]] - renders the display list
- [[ActionScript Virtual Machines]] - executes frame scripts
- [[Flash Runtime APIs]] - events and display APIs
