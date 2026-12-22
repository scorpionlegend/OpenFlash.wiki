> [[Home]] · [[Project Overview]] · [[Architecture]] · [[Runtime Components]] · [[Development Roadmap]] · [[Testing and Compatibility]] · [[Development Guidelines]]

# IncrediMail Compatibility

The first real-world compatibility target: **IncrediMail 2.0 and 2.5**, the
legacy Windows email client.

## Why IncrediMail

IncrediMail was a heavily animated desktop email client. Its interface,
notifications, animated characters and stationery depended on Flash content
embedded through the Flash ActiveX control. Making it work requires the entire
stack - SWF parsing, timeline, graphics, AVM1, runtime APIs and Windows
hosting - to behave correctly in a real, unmodified application.

## What is known, and what is not

Known:

- IncrediMail 2.x is a 32-bit Windows application from the Flash 6-8 era.
- It used Flash for animated UI elements and rich email content.

Not determined yet - these are research tasks, not assumptions:

- The exact Flash Player version and ActiveX interface surface it expects.
- Which SWF versions and ActionScript features its content uses.
- Which APIs (host script, `fscommand`, `ExternalInterface`, storage) it calls.
- How it reacts to a missing or substituted Flash control.
- Which of its features use Flash versus other technologies.

Nothing in this page should be treated as verified until it is tested against
the real application.

## Research plan

1. Set up clean Windows virtual machines (XP and later) for IncrediMail 2.0
   and 2.5.
2. Instrument the host: log COM calls, properties, script calls and file
   accesses while running with the original Flash control.
3. Collect the SWF content IncrediMail plays (interface, characters,
   notifications, stationery).
4. Document each integration point in a compatibility matrix.
5. Reproduce them one at a time in OpenFlash and validate in the real app.

## Planned scope

- Animated interface components.
- Notifications.
- Animated characters.
- Stationery and visual content in emails.
- Validation against the original applications.

## Current status

**Not started.** No IncrediMail installation has been analyzed, and no
compatibility claim is made. This page will be updated with verified findings.

## Testing requirements

- A documented manual test script per IncrediMail feature.
- A compatibility matrix with pass/fail/known-issue states.
- Crash and hang monitoring.
- Regression runs whenever the runtime or Windows layer changes.

## Risks

- Obtaining legal copies of IncrediMail and its content.
- Reproducing old Windows environments.
- Undocumented, quirky host behavior.
- Content that depends on Adobe servers that no longer exist.

## Related pages

- [[Windows Compatibility]] - the hosting layer this target exercises
- [[ActionScript Virtual Machines]] - AVM1 is the priority here
- [[Testing and Compatibility]] - how results are tracked
- [[Development Roadmap]] - Phase 11
