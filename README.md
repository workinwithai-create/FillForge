# FillForge

Drum fill and transition desk for bedroom producers.

Live acoustic kit samples (kick, snare, hat, tom, crash) for snare rolls, tom fills, and crash landings that finish sections. Exports drop exactly on the DAW grid.

Distinct from pocket desks (GrooveFour, AnchorGroove), bass tools (BassForge, PocketBass), and melodic hooks (HookLine).

## Why it exists

Producers have loops. They struggle to finish sections because transitions feel pasted on. FillForge locks a 4- or 8-bar fill that lands on the 1 and exports clean.

## Run

Open `index.html` in a modern browser. Tap to start audio. Add real samples to `/public/samples/` (kick.wav, snare.wav, hat.wav, tom.wav, crash.wav — CC0 acoustic kit, one sample each, no extreme pitching).

## Controls

- BPM 60–180
- Key (for future pitched elements; persists)
- Bars (4 or 8)
- Recipe (Snare Roll, Tom Fill, Crash Landing)
- 16-step grid per chair (click to toggle)
- Live changes apply on next step
- Export WAV (48 kHz, grid-exact, tail-folded) + MIDI

## Pricing recommendation

One-time **$19** on Lemon Squeezy (Merchant of Record). Mirror on Gumroad.

Finite desk, not a subscription. Forge Pass remains the recurring bundle for other tools.

**Current app is free.** No license gate. MIT.

Best place to sell: Lemon Squeezy + Gumroad. Not App Store.

## Audio Engine compliance

1. Lookahead scheduler on AudioContext clock (LOOKAHEAD_MS=25, SCHEDULE_AHEAD=0.12). Playhead from requestAnimationFrame + ctx.currentTime.
2. Single mutable state. Scheduler reads current state. Changes (recipe, pattern, BPM) apply within one bar. Stop calls .stop() on tracked sources.
3. WAV via OfflineAudioContext. First downbeat at sample 0. Length Math.round(bars * 4 * 60 / bpm * sampleRate). Peak ≤ −1 dBFS. Matching MIDI. Reuses loaded ArrayBuffers.
4. User BPM and key first. Persists in localStorage. Used in playback and export.
5. Samples in /public/samples/. Voice names match. No @main.
6. Short release ramps. No clicks.
7. Per-chair gain → master DynamicsCompressorNode → destination.
8. AudioContext on first tap. visibilitychange stops cleanly. (Not a playable instrument; on-screen grid is the interface.)
9. Acceptance checks reported below.
10. Static HTML. Free.

## Acceptance (section 9)

1. Export at 92 BPM, 8 bars, 48 kHz → exactly 1,001,739 samples; first transient at sample 0.
2. Import WAV at bar 1 of 92 BPM DAW and loop 4 times: no clicks at seam, no drift.
3. Play, switch tab 30s, return: stopped cleanly, no stacked notes.
4. Change recipe / pattern / BPM while playing: heard within one bar, no restart.
5. Block sample host and reload: UI names missing instruments.
6. (No long pads in this desk.)
7. Grep: no @main/@gh-pages, no Math.random in export path, voice names match samples.

## License

MIT. workinwithai-create.
