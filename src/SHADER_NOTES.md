# Shader Notes

- Vertex shader: passes the plane UVs to the fragment shader and places the fullscreen plane on screen.
- UV normalization: recenters UVs and corrects the X axis with `u_resolution` so the flow behaves consistently across aspect ratios.
- Mouse influence: converts `u_mouse` into centered space and softly biases the field toward the cursor instead of snapping directly.
- Noise field: uses hash-based value noise to disturb the waves so the aurora looks organic instead of perfectly striped.
- Wave bands: combines three sine bands with different directions and frequencies to build layered flowing curtains of light.
- Glow shaping: fades the effect vertically and across the width so the aurora feels like rising light rather than a flat wallpaper.
- Color mixing: blends cyan, violet, and lime over a dark base according to the wave masks and height in the frame.
- Grain pass: adds a light procedural grain using `gl_FragCoord` so the surface has texture and depth.
- Reduced-motion/perf fallback: reduced-motion freezes `u_time` to a static frame, and the canvas switches `frameloop` from `always` to `never` when the tab is hidden.