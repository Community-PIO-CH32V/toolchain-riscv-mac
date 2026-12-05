# toolchain-riscv (WCH GCC 15.2.0, macOS Apple Silicon)

WCH's patched RISC-V GCC 15.2.0 (`riscv32-wch-elf-`), taken from MounRiver
Studio 3.0.0, packaged for PlatformIO.

Supports C++20 modules and C++23, and accepts WCH's
`__attribute__((interrupt("WCH-Interrupt-fast")))` as well as the `xw` and
bitmanip extensions.

## Known limitation: C++ exceptions do not work

`libstdc++.a` and `libsupc++.a` in this toolchain are built **without unwind
tables**: `eh_throw.o` has no `.eh_frame` section in any multilib. There is
therefore no FDE for `__cxa_throw`, unwinding stops at once, and every `throw`
reaches `std::terminate`. It links cleanly, so the failure appears only at run
time.

If you need working exceptions, use a stock `riscv-none-elf` GCC (xpack's
build has the unwind tables) or clang.

## Provenance

MounRiver Studio 3.0.0 (MounRiver_Studio_MacOS_ARM64_V300.tar.gz),
`MounRiver Studio 3.app/Contents/Resources/app/resources/darwin/components/WCH/Toolchain/RISC-V Embedded GCC15`,
compiler ident `GCC: (g5115c7e44-dirty) 15.2.0`. WCH builds it with the xPack
build scripts.

Changes: `share/info`, `share/man` and `share/doc` are removed. WCH's
`riscv32-wch-elf/bin/ld.bfd` loads `libzstd` from Homebrew
(`/opt/homebrew/opt/zstd/lib`), and the bundled `libzstd.1.dylib` copies give
that path as their install name; both now point at the copy next to them
(`@loader_path`), and the changed files are re-signed ad hoc. Everything else,
including the target libraries (newlib, libgcc, libstdc++), is WCH's files,
unmodified. Requires macOS 14 or newer, like WCH's build.

The `fix/gcc15` branch has WCH's files as shipped and the workflow
(`.github/workflows/package.yml`) that makes these changes, tests the result
on an Apple Silicon runner without Homebrew's zstd, and pushes it to the
`gcc15` branch.
