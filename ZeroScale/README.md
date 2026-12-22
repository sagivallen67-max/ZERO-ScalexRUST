# ZeroScale (Clean-Room Rust GPU Window Scaler)

A lightweight, clean-room Windows desktop scaling utility written in pure Rust (`Win32` + `Direct3D 11` + `Windows.Graphics.Capture` / `DXGI Desktop Duplication` + `Direct2D/DirectWrite`).

Built from scratch for **minimal RAM usage** and **minimal added latency** on Windows 10/11 — zero .NET CoreCLR, zero WPF, zero Electron, zero WebView2, zero per-frame heap allocations, and zero CPU frame readback during live scaling.

## Quick Start

1. Run `zeroscale.exe`.
2. Choose an algorithm (for integrated GPUs like Intel HD 630, **SGSR-1**, **CAS**, or **Bicubic** run fastest; **FSR 1.0** gives sharper directional upsampling at slightly higher GPU cost).
3. Press **Start Scaling** (or **`Ctrl+Alt+S`** while focused on any windowed/borderless app/game).
4. Press **`Ctrl+Alt+S`** again to stop immediately. Click **To Tray** to minimize to the system tray.

## Clean-Room Note

- Zero proprietary code, binaries, shaders, assets, or neural weights were copied or extracted from any commercial app.
- All shaders are clean-room HLSL implementations based on standard signal-processing math and published open specifications (Nearest, Bilinear, Fast 5-tap Catmull-Rom Bicubic, Lanczos-2 anti-ringing, AMD FidelityFX CAS, SGSR-1 edge-directed luma scaling, AMD FidelityFX FSR 1.0 EASU+RCAS).
- **Latency honesty:** True 0.00 ms latency is physically impossible in any capture-and-re-present pipeline. ZeroScale minimizes added latency using:
  - Free-threaded `Windows.Graphics.Capture` draining straight to the **newest frame** (stale queued frames are discarded immediately).
  - Zero-copy SRV caching (no staging texture / CPU readback).
  - `DXGI_SWAP_EFFECT_FLIP_DISCARD` (`BufferCount = 2`) with `DXGI_SWAP_CHAIN_FLAG_FRAME_LATENCY_WAITABLE_OBJECT`, `SetMaximumFrameLatency(1)`, and optional `DXGI_PRESENT_ALLOW_TEARING`.
  - Just-in-time sampling right after waiting on the swapchain waitable handle.
  - Optional midpoint frame blend (`frame_blend = 1`) is **off by default** because linear blending adds ~0.5 frame latency and is not optical-flow/ML frame generation.

## CLI Options

- `zeroscale.exe --bench` — Runs real GPU timestamp benchmarks (`1280x720 -> 1920x1080` and `960x540 -> 1920x1080`), pixel-correctness checks, and working-set RAM measurements.
- `zeroscale.exe --algo <name>` — Override startup shader (`nearest`, `bilinear`, `bicubic`, `lanczos2`, `cas`, `sgsr1`, `fsr1`).
- `zeroscale.exe --version` — Print version.
- `zeroscale.exe --help` — Print CLI help.

## Measured Benchmarks (Intel Core i5-7500 · Intel HD Graphics 630 · Win 11 Build 26200)

- **Binary size:** **457 KB** (0.44 MB) single `.exe` (vs. 174.66 MB / 429 files for .NET 9 WPF bundle).
- **Idle GUI RAM:** **2.64 MB private / 16.54 MB working set**.
- **Active live WGC + D3D11 + Direct2D/DirectWrite + FSR 1.0:** **15.49 MB private / 42.25 MB working set** (`Zero-copy SRV: true`, `ALLOW_TEARING: true`).
- **GPU Pass Latency (`zeroscale.exe --bench`):**

| Algorithm | 1280×720 → 1920×1080 | 960×540 → 1920×1080 | Notes |
|---|---:|---:|---|
| `nearest` | 0.716 ms | 0.480 ms | Crisp pixel-art / integer |
| `bilinear` | 0.732 ms | 0.490 ms | Hardware bilinear |
| `cas` *(default)* | **1.758 ms** | **1.203 ms** | Best speed/sharpness balance, single-pass |
| `sgsr1` | 2.082 ms | 1.430 ms | Edge-directed single-pass |
| `bicubic` | 2.582 ms | 1.081 ms | 5-tap Catmull-Rom fast |
| `lanczos2` | 5.592 ms | 3.242 ms | Anti-ringing sinc |
| `fsr1` | 7.320 ms | 6.349 ms | 2-pass EASU + RCAS (heaviest on iGPU) |
| Midpoint blend | 1.236 ms | — | Optional (`frame_blend = 1`, +0.5 frame latency) |

## Configuration

Settings persist to `zeroscale.ini` right next to `zeroscale.exe`.
