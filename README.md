# ZERO-ScalexRUST(BETA)
ZeroScale is a clean-room, ultra-low-RAM GPU spatial upscaler made with RUST for Windows 10/11 written in Rust and Direct3D 11. Built for minimal memory overhead and low display latency, it scales windowed and borderless games to fullscreen using zero-copy GPU capture and custom HLSL shaders.

This is still under testing,report if you have encountered a bug email to (sagivallen44@gmail.com).

✨ Key Features

• Dual Capture Backends:
	• Windows.Graphics.Capture (WGC): Targets individual windows (HWND) with optional yellow border removal (Win11) and cursor capture toggle.
	• DXGI Desktop Duplication: Full-monitor capture fallback.
• 7 Built-in Spatial Upscaling Shaders:
	• Nearest / Integer Pixel — Crisp pixel-art scaling
	• Bilinear — Hardware-accelerated smoothing
	• Bicubic (Catmull-Rom) — Fast 5-tap bicubic filtering
	• Lanczos-2 — Sharp 16-tap scaling with anti-ringing clamp
	• AMD CAS — Contrast Adaptive Sharpening
	• SGSR-1 — Lightweight edge-directed upscaling tuned for iGPUs
	• AMD FSR 1.0 — Full 2-pass EASU (Edge-Adaptive Spatial Upsampling) + RCAS (Robust Contrast-Adaptive Sharpening)
• Low-Latency Presentation:
	• Zero-copy D3D11 texture pipeline (IDirect3DDxgiInterfaceAccess)
	• DXGI_SWAP_EFFECT_FLIP_DISCARD with ALLOW_TEARING (VRR / lowest latency) and configurable max_frame_latency
	• Built-in FPS limiter & experimental midpoint frame blending
• Minimal Footprint & Tooling:
	• Lightweight native Win32 control panel & system tray integration (zeroscale.ini config)
	• Direct2D / DirectWrite performance overlay (FPS, frame time, GPU ms, RAM usage)
	• Built-in CLI hardware benchmark (--bench) and WGC smoke test (--smoke-test)

🚀 Quick Start

1. Download zeroscale.exe from the Assets section below.
2. Launch zeroscale.exe to configure your upscaling algorithm, capture backend, and sharpness.
3. Click Start Scaling (or press Ctrl + Alt + S) and focus your target game window.
4. (Optional) Run zeroscale.exe --bench in a terminal to benchmark shader frame times and memory usage on your GPU.

⚠️ Beta Notes & Known Limitations

• Windowed / Borderless Only: Target games must run in Windowed or Borderless Windowed mode (Exclusive Fullscreen is not supported by desktop/window capture overlays).
• Experimental Frame Blend: Midpoint frame blending (frame_blend) uses simple temporal interpolation without motion vectors and may show ghosting in fast-motion scenes.
• HDR: Currently optimized for SDR (8-bit / 10-bit SDR) pipelines; HDR highlight tone-mapping is planned for a future release.
• Windows SmartScreen: Because this beta binary is unsigned, Windows Defender SmartScreen may show a warning on first launch—click More info → Run anyway if prompted.

📋 System Requirements

• OS: Windows 10 (version 1903+) or Windows 11
• GPU: Any Direct3D 11-capable GPU (Intel HD/UHD/Iris, AMD Radeon, NVIDIA GeForce)
