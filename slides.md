---
theme: default
favicon: '/favicons/favicon-32x32.png'
colorSchema: dark
aspectRatio: 16/9
canvasWidth: 980
title: esp-serial-flasher in ace
info: |
  ## esp-serial-flasher in ace
  Should ace talk to the chip through esp-serial-flasher? Options, pros and cons (esp-ace#65).
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
---

# esp-serial-flasher in ace

<span style="font-size: 2rem;">Talking to the chip: Go or C?</span>

<div class="mt-6 opacity-70">
  <a href="https://github.com/espressif/esp-ace/pull/65">espressif/esp-ace#65</a>
</div>

<div style="position: absolute; bottom: 2rem; left: 0; width: 100%; text-align: center;">
  Jaroslav Burian
</div>

<!--
Goal of the talk: decide which direction ace takes for ROM communication, not to merge the PR as is.
-->

---

# The problem: one protocol, three implementations

<div class="grid grid-cols-4 gap-4 mt-8 text-left text-sm">
  <div class="border border-gray-500 rounded-lg px-4 py-3">
    <div class="text-lg font-bold">esptool</div>
    <div class="opacity-60 mb-2">Python</div>
    ROM protocol, SLIP<br>stub loading<br>per-chip data<br>resets, eFuses
  </div>
  <div class="border border-gray-500 rounded-lg px-4 py-3">
    <div class="text-lg font-bold">esp-serial-flasher</div>
    <div class="opacity-60 mb-2">C</div>
    ROM protocol, SLIP<br>stub loading<br>per-chip data<br>resets, eFuses
  </div>
  <div class="border border-red-400 rounded-lg px-4 py-3">
    <div class="text-lg font-bold">ace</div>
    <div class="opacity-60 mb-2">Go</div>
    ROM protocol, SLIP<br>stub loading<br>per-chip data<br>resets, eFuses
  </div>
  <div class="border-2 border-dashed border-yellow-400 rounded-lg px-4 py-3">
    <div class="text-lg font-bold text-yellow-400">Linux chip</div>
    <div class="opacity-60 mb-2">coming next</div>
    SLIP, <b>custom USB OTG protocol</b><br>stub loading<br>per-chip data<br>resets, eFuses<br><b>Linux-specific features</b>
  </div>
</div>

<div class="mt-10 text-left">

- Every chip, stub, protocol or feature: done once per implementation
- Linux chip: which tool supports it is open, a library serves any of them

</div>

<!--
The Linux chip isn't an ESP-IDF target, so it's open whether ace, esptool or a new tool supports it.
-->

---

# Using esp-serial-flasher at all

<div class="grid grid-cols-2 gap-8 mt-4 text-left text-sm">
<div>

### <span class="text-green-400">Pros</span>

- **One implementation** for all tools (esptool, esptool-js prototypes exist)
- **Close to esptool parity**, incl. eFuses
- **No new hardware CI**, only integration tests
- **We own both sides**: fixes via ace help everyone
- **Proven** in production
- **purego goes away**
- **Saves time now**, switching later only touches `espdev`

</div>
<div>

### <span class="text-red-400">Cons</span>

- **Enables cgo** (only WebAssembly avoids it):
  - breaks the "no C code" goal
  - C compiler for CI, contributors, source builds
  - cross builds need zig, macOS a Mac runner
  - static linking per platform
  - C memory bug crashes ace
- **Library changes needed**: errors, reset, cancelling (needed by esptool-js too)
- **Longer support chain**: esp-stub-lib → esp-flasher-stub → esp-serial-flasher → vendored copy in ace

</div>
</div>

<!--
Pros, details:
- One implementation: a fix or a new chip lands once and reaches every tool. esptool has a local branch on the library via a Python binding, esptool-js has an open PR with the library as WebAssembly.
- Parity: stub/ROM, secure download, compressed write, read, erase, MD5, full eFuse API. Burning eFuses is irreversible, better done by one tested implementation.
- Proven: used in production, no dynamic allocation.
- purego: with cgo enabled, port listing calls the OS APIs directly.
- Saves time: we're under time pressure; use the library now and revisit later instead of burning time on a Go rewrite.

Cons, details:
- Static linking: glibc vs. musl on Linux.
- Library changes: detailed error codes, reset hooks, cancelling, edge cases. They should land anyway.
- Support chain: a new flash option may need a library change, a release and a bump in ace.
- Most of the cons are from Peter's review.

Line count, if it comes up: about -3,600 / +2,650 production lines (Peter's numbers), ~1,900 of the removed were rewritten in C. The PR description's -8.3k/+3.4k includes tests. Less code isn't claimed as a pro here.

Chip data, if it comes up:
- The chip YAML stays for elf2image, the target catalogue, later size and core dump, whatever flasher ace uses.
- ESP32-E22 isn't drift, the library just doesn't support it yet. A vendored update fixes it.
- chipNames in loader.go goes away once the library exposes chip names; esf.c can include every stub the library ships. Then a new chip = library update + YAML for the non-flash parts.
- The chip ID in the YAML is needed by elf2image (image header, no device connected), independent of the flasher.
- espdev reads the chip ID from the YAML only because the library doesn't return the raw ID from GET_SECURITY_INFO. Exposing it removes that lookup.
-->

---

# Option 1: esp-serial-flasher via cgo, as in the PR

<div class="text-sm opacity-70 mt-1">Library and ports in C</div>

<div class="grid grid-cols-2 gap-8 mt-6 text-left text-sm">
<div>

### <span class="text-green-400">Pros</span>

- One self-contained binary
- Easy to debug C with normal tools
- Monitor and loader share one serial port

</div>
<div>

### <span class="text-red-400">Cons</span>

- All cgo cons
- Serial, reset and listing **rewritten in C** (~1,500 lines)

</div>
</div>

<!--
Library vendored unmodified, compiled as one unity-build C file. Serial port, reset sequences and port listing are written in C too.
-->

---

# Option 2: esp-serial-flasher via cgo, ports in Go

<div class="text-sm opacity-70 mt-1">Library in C, ports in Go</div>

<div class="grid grid-cols-2 gap-8 mt-6 text-left text-sm">
<div>

### <span class="text-green-400">Pros</span>

- Serial, reset, port listing **stay in Go**
- Only the vendored library is C
- One self-contained binary
- Fits the planned **sans-I/O core**

</div>
<div>

### <span class="text-red-400">Cons</span>

- All cgo cons
- Calls cross both ways (Go → C → Go), until sans-I/O

</div>
</div>

<!--
The library's port callbacks (read, write, timer, reset) are exported Go functions. Serial, reset and listing are the code ace already had, and loader and monitor share one serial implementation.
With sans-I/O, Go only steps the protocol, no callbacks from C into Go.
-->

---

# Option 3: esp-serial-flasher as WebAssembly

<div class="text-sm opacity-70 mt-1">Library as <code>.wasm</code> run by <a href="https://github.com/tetratelabs/wazero">wazero</a>, ports in Go</div>

<div class="grid grid-cols-2 gap-8 mt-6 text-left text-sm">
<div>

### <span class="text-green-400">Pros</span>

- **Keeps the goal**: plain `go build`
- Serial port in Go
- C memory bug becomes a Go error
- wazero comes anyway for plugins

</div>
<div>

### <span class="text-red-400">Cons</span>

- `.wasm` artifact in repo, CI rebuilds and compares
- Slower on 32-bit ARM (interpreted)
- Harder to debug C
- Calls cross both ways, until sans-I/O

</div>
</div>

<!--
The .wasm is embedded with go:embed; the library's port functions are Go host functions.
A C compiler is needed only when the library is updated, to rebuild the .wasm.
On 32-bit ARM wazero interprets, so compressing large images is slower there.
-->

---

# Alternative: keep our own Go implementation

<div class="text-sm opacity-70 mt-1">Extend the existing Go ROM protocol with flashing, security, eFuses…</div>

<div class="grid grid-cols-2 gap-8 mt-6 text-left text-sm">
<div>

### <span class="text-green-400">Pros</span>

- Pure Go, simplest build
- Shortest support chain
- Full control, Go-native errors and cancelling
- Basics already written

</div>
<div>

### <span class="text-red-400">Cons</span>

- **One more implementation** for every chip, stub, protocol and feature
- eFuses: hard and irreversible
- Own hardware CI with every chip
- **Linux chip** (USB OTG protocol, Linux features): ace or a new tool?

</div>
</div>

<!--
Basics (connect, chip ID, MAC, security info) were written by Peter.
Every new tool repeats the "one more implementation" cost.

Other options from the PR, not covered in detail: a separate ace-flash binary with JSON output (two binaries, serial code twice) and a shared library loaded with purego (not self-contained, still needs C, C bugs still crash ace).
-->

---

# Side by side

<table class="mt-4 text-sm">
<thead>
<tr><th class="text-left"></th><th><span class="opacity-60">Option 1</span><br>cgo, C ports</th><th><span class="opacity-60">Option 2</span><br>cgo, Go ports</th><th><span class="opacity-60">Option 3</span><br>WebAssembly</th><th><span class="opacity-60">Alternative</span><br>Pure Go</th></tr>
</thead>
<tbody>
<tr><td>Keeps "no C code" goal</td><td>no</td><td>no</td><td><b class="text-green-400">yes</b></td><td><b class="text-green-400">yes</b></td></tr>
<tr><td>One protocol implementation</td><td><b class="text-green-400">yes</b></td><td><b class="text-green-400">yes</b></td><td><b class="text-green-400">yes</b></td><td>no</td></tr>
<tr><td>Serial port in Go</td><td>no</td><td><b class="text-green-400">yes</b></td><td><b class="text-green-400">yes</b></td><td><b class="text-green-400">yes</b></td></tr>
<tr><td>C bug can't crash ace</td><td>no</td><td>no</td><td><b class="text-green-400">yes</b></td><td><b class="text-green-400">yes</b></td></tr>
<tr><td>Easy debugging</td><td><b class="text-green-400">yes</b></td><td>partly</td><td>harder</td><td><b class="text-green-400">yes</b></td></tr>
<tr><td><b>New chip or feature done once</b></td><td><b class="text-green-400">yes</b></td><td><b class="text-green-400">yes</b></td><td><b class="text-green-400">yes</b></td><td>no</td></tr>
</tbody>
</table>

<style>
td, th { padding-top: 0.35rem !important; padding-bottom: 0.35rem !important; }
</style>

---
layout: center
---

# Let's decide

<div class="text-left text-xl leading-loose mt-6">

1. Shared library or our own Go implementation?
2. Is "no C code in ace" a hard requirement?
3. If the library: cgo now, ports in Go, or straight to WebAssembly?

</div>

---

# Backup: sans-I/O core in esp-serial-flasher

<div class="text-sm opacity-70 mt-1">Planned. The library only does the protocol. The caller does all reading, writing and waiting.</div>

<div class="grid grid-cols-2 gap-6 mt-4 text-left">
<div>

**Today: the library drives**

```c
esp_loader_flash_write(&loader, data, size);
// inside, the library calls back:
//   port->write(cmd)
//   port->read(buf, 1000)  // blocks
//   port->delay_ms(10)
```

<div class="text-sm opacity-80">Library → port callbacks, can't be stopped mid-call</div>

</div>
<div>

**Sans-I/O: the caller drives**

```c
esf_start_flash_write(&core, data, size);
while (!esf_done(&core)) {
    out = esf_poll(&core, now());
    serial_write(out.tx, out.tx_len);
    n = serial_read(buf, out.deadline);
    esf_feed(&core, buf, n, now());
}
```

<div class="text-sm opacity-80">"Send these bytes, answer by time T": no I/O, no waiting in the library</div>

</div>
</div>

<div class="mt-4 text-left text-sm">

- Serial port, timing and cancelling live in the caller (Go for ace), calls go **one way only**
- The blocking API stays on top, current users aren't affected

</div>

<!--
The sans-I/O API is a sketch, not real yet.
Catch: today's straight-line code (send, wait, read register, delay) becomes explicit states, a sizeable rewrite. SPI and SDIO need more than bytes in/out, so serial first.
-->
