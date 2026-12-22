# HALT research plan

Build the immutable runtime first. The first experiment should show that a reader can keep an old snapshot while another part of the system builds a new one from the same data. Run that experiment both as a normal program and inside the bootable kernel.

## One runtime, two ways to run it

The runtime defines an abstract machine with immutable values and atoms. An atom holds the current value. A reader gets a complete snapshot and can keep using it after a writer replaces the atom's value.

- **Hosted.** A process on Linux or macOS supplies memory and handles I/O. Use a native compiler, debugger, sanitizers and host threads for quick experiments. We can test the memory model without an emulator or a bytecode interpreter.
- **Standalone.** The existing x86_64 kernel can supply a static memory arena and report results over serial. Boot it in QEMU from the beginning. Add paging, interrupts or scheduling when an experiment needs them.

Compile the same C11 runtime and deterministic tests for both environments. Start with a contiguous arena supplied by the caller. Keep platform calls out of the runtime. One host process can then simulate several HALT processes.

The deeper OS question is which services we can simplify or leave out once the runtime controls all access to values. For example, can two isolated processes share a graph of values without giving either process the ability to inspect unrelated memory? We can test the rules on the host before deciding how to enforce them on hardware.

## Next experiments

Only the [boot demo](../README.md#boot-the-current-kernel) works today. Each step below describes a result to demonstrate.

### 0. Make failures visible

Add `make test` for hosted tests and `make test-kernel` for headless QEMU. Have the kernel report success or a failed assertion over serial. The QEMU test must exit successfully only after it sees the success message. Verify that a deliberate failure and a timeout both return a nonzero exit status.

Use `-mgeneral-regs-only` for early kernel C code. In a boot experiment, Clang used SSE instructions to copy a 32-byte struct. The kernel had SSE disabled and the CPU triple-faulted. Add that copy as a regression test.

Pin the Limine version and use its header for the request markers. Make sure a linker script change relinks the kernel and a boot configuration change rebuilds the ISO.

### 1. Share part of a value

Start with integers, immutable byte sequences and pairs in a fixed heap. Try opaque integer handles so programs can refer to values without knowing their addresses. Report exhaustion explicitly.

Build two pairs, `(1, payload)` and `(2, payload)`. Verify that both still read correctly and that the heap stores the payload once. Run this case on the host and in the kernel.

### 2. Publish a snapshot through an atom

Add creation, read and compare-and-set. Have two writers read the same initial snapshot. After one publishes a replacement, the other's stale update must fail. A reader that kept the original must still see it intact.

Test that sequence in both environments. Use host threads to stress publication with concurrent readers and writers. Check that the fields in each snapshot always belong to the same update.

### 3. Reclaim only unreachable values

Start with a stop-the-world tracing collector and explicit roots. Make acquiring a snapshot safe even if collection starts as the reader obtains it.

Hold the first pair, publish the second and force collection. Both pairs must survive. Drop the first pair and collect again. Its storage should become available while the shared payload stays alive. Try relocation once this works.

### 4. Fork and share deliberately

Model two HALT processes and the capabilities each holds. Try copying private atoms on fork while sharing their immutable values. Give the child explicit access to one shared atom. Check that a private update stays private, an authorized shared update is visible and a read-only recipient cannot publish a replacement.

Measure what fork copies as the value graph grows and as the number of atoms grows. Use the results to decide what to investigate next.

## Decisions to leave open

The long-term language direction is Lisp-like. Let the experiments inform the value encoding, execution model, collector and hardware isolation strategy.

Defer durable storage until a program needs to survive a restart. A useful first question is what must survive together when an atom changes and the machine loses power. Define that recovery guarantee before choosing a file system, an append-only store or a database.
