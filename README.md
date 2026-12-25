# Display Hz & Dead Pixel Tester

Zero-dependency browser utility for verifying monitor refresh rates (`Hz`), measuring frame interval jitter (`ms`), testing motion clarity, and inspecting LCD/OLED panels for stuck pixels or uniformity banding.

## Features

- **Live Refresh Rate Telemetry:** Uses `requestAnimationFrame` delta sampling to detect active output refresh rates (60Hz through 360Hz) and frame jitter.
- **Fullscreen Panel Uniformity Mode:** Cycles pure black, pure white, primary RGB subpixel colors, and 50% neutral gray for OLED gray-banding inspection.
- **Motion Clarity Track:** Smooth horizontal frame-paced motion bar at 480, 960, and 1440 px/s.
- **Keyboard Controls:** `Left`/`Right` arrows cycle colors, `Space` toggles HUD visibility, and `Esc` exits fullscreen.

## License

MIT License
