> [[Home]] · [[Project Overview]] · [[Architecture]] · [[Runtime Components]] · [[Development Roadmap]] · [[Testing and Compatibility]] · [[Development Guidelines]]

# ActionScript Virtual Machines

Component page for the `openflash-avm1` and `openflash-avm2` crates - the two
ActionScript execution engines used by Flash content.

## Why two VMs

Flash shipped two generations of ActionScript, and legacy content uses both:

| VM | Language | Era | Used by |
| --- | --- | --- | --- |
| **AVM1** | ActionScript 1 and 2 | Flash Player 4-8 | Early games, animations, IncrediMail-era applications |
| **AVM2** | ActionScript 3 | Flash Player 9+ | Later games and rich applications |

AVM1 is the higher priority for the initial targets. AVM2 is required for
broad compatibility.

## AVM1 (`openflash-avm1`)

### Planned scope

- Bytecode interpretation for the AVM1 instruction set.
- An execution environment per movie clip, with the global scope chain.
- Variables and objects with prototype-based inheritance.
- Functions, method calls and event handlers.
- Built-in classes and globals (`MovieClip`, `String`, `Array`, `Math`,
  `Date`, `XML`, `Sound`, `Key`, `Mouse` and friends).

### Technical direction

- A stack machine with a tagged value type (undefined, null, boolean,
  number, string, object reference).
- Flash's odd coercion rules are behavior to reproduce, not bugs to fix -
  covered by conformance tests.
- Objects are garbage-collected; the memory strategy is shared with AVM2
  where practical.
- Deep integration with the display list: `MovieClip` methods operate on real
  timeline objects.

## AVM2 (`openflash-avm2`)

### Planned scope

- ABC (ActionScript Bytecode) parsing and verification.
- Bytecode execution with a scope chain and exception handling.
- The class-based object model: classes, traits, interfaces, namespaces.
- Memory management for short-lived objects and long-lived application state.
- Runtime APIs exposed as native classes (`flash.display`, `flash.events`,
  `flash.net`, `flash.utils` and more over time).
- Domain memory, `ByteArray` and embedded asset classes.

### Technical direction

- A well-defined value representation and a tracing GC.
- Native methods implemented in Rust and registered in a class registry.
- Performance work (profiling, optionally a JIT) only after correct
  interpretation exists.

## Shared design points

- The VMs never own the display list; they call into `openflash-api` through
  explicit handles.
- Errors in content code become ActionScript exceptions, not Rust panics.
- Deterministic execution for tests: no wall-clock or randomness without an
  injectable source.

## Current status

**In progress for AVM1; planned for AVM2.** `openflash-avm1` decodes AVM1
action records and runs a bounded interpreter for the computational subset
(stack operations, arithmetic, comparisons, variables, registers, branching
and array/object construction). Timeline, display-list, function and
runtime-API actions report `Unsupported`. `openflash-avm2` is still a stub
exporting `AVM_VERSION = 2` and reporting `Planned`; no ABC interpreter exists.

## Testing requirements

- Opcode-level unit tests.
- ActionScript conformance scripts with expected outputs.
- Real-world content tests once a corpus exists.
- Differential testing against documented Flash behavior.
- Fuzzing of bytecode inputs: no panics, bounded execution.

## Related pages

- [[Timeline Engine]] - frame scripts and clip methods
- [[Flash Runtime APIs]] - the API surface the VMs call
- [[SWF Engine]] - source of action tags
- [[Testing and Compatibility]] - conformance strategy
