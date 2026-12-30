# Mobile glass scene parity

## Goal

Make the phone hero use the same rich, interactive 3D glass-wiping scene as the laptop hero, while keeping the existing phone-sized composition and allowing normal page scrolling.

## Confirmed project state

- The hero currently chooses a separate lightweight `PhoneGlass` effect on handheld screens and the React Three Fiber `HeroScene` on larger screens.
- `HeroScene` already has a portrait layout, a capped pixel ratio, and a `pan-y` touch setting.
- The 3D scene is lazy-loaded and only animates while the hero is near the screen; the no-WebGL fallback and reduced-motion behavior are already present.

## Build steps

1. Route handheld and desktop browsers with WebGL to the same lazy-loaded `HeroScene`.
2. Keep the existing portrait-specific window composition, reduced-motion handling, near-screen pause, scroll-linked day transition, no-WebGL fallback, and vertical page scrolling.
3. Check and tune touch wiping only as needed so a finger can clear the glass without trapping vertical page scroll.
4. Verify the phone-sized preview shows the 3D glass and water details, reacts to touch, and continues the scroll transition; verify laptop behavior remains intact.

## Technical details

- Keep the implementation in the existing homepage and scene structure; no new route, service, or stored data is needed.
- Reuse the existing React Three Fiber scene and its portrait layout rather than loading both scene implementations.
- Preserve the scene's existing pixel-ratio cap as the first phone performance guard; avoid removing visual details unless testing reveals a real device issue.
- Run the existing tests and inspect the mobile and desktop previews after the change.

## Trade-offs

The phone will render the same 3D effects as laptop, matching the user's choice. Older phones may use more battery or render less smoothly than with the lightweight shader.