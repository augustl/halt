# HALT

What would an operating system look like if all values were immutable?

HALT is a research project. The plan is to build **one runtime that can run as a normal process on Linux or macOS, or boot with a small kernel on its own**. We can try ideas quickly on the host, then explore which services the standalone system actually needs.

Today the x86_64 kernel boots with Limine, writes a greeting to the serial port and halts. The runtime and hosted executable are planned. The [research plan](docs/plan.md) starts with a test of how two snapshots can share data.

## Boot the current kernel

You need Make, Git, Clang, LLD, the LLVM tools, xorriso and QEMU for x86_64. On macOS with the Xcode command line tools and Homebrew, install the remaining tools with `brew install llvm lld xorriso qemu git`.

From the project root, check the tools and start QEMU. The first build fetches Limine from GitHub.

```sh
make doctor
make run
```

Look for `HALT C kernel: hello world from x86_64 long mode` in the terminal. The CPU then stays halted. Close the QEMU window to exit.

## Background

I wrote [An immutable operating system](https://augustl.com/blog/2014/an_immutable_operating_system/) in 2014. Someone [submitted it to Hacker News](https://news.ycombinator.com/item?id=7166173), which explains how this little project got so many stars.

See [Working on HALT](AGENTS.md) for development and writing conventions.
