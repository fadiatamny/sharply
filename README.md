# Sharply

Train your ear, one note at a time.

Sharply is a planned local-first music ear-training app. It will use one
responsive Vue web interface, with Vite for development and builds, TypeScript
in the proposed stack, and Tauri as a native wrapper. Vue was chosen to retain
existing knowledge. The interface aims to work across platforms, with web and
Linux/Android release builds envisioned later; packaging and platform-specific
work are not early priorities.

## First-release experience

Listen to individual notes and identify each from four choices. Replay as often
as needed, get correct or incorrect feedback (including the correct answer),
and move automatically to the next note after a short delay. Practice continues
until you stop: there is no fixed question count, time limit, replay limit, or
score.

Consecutive correct answers build a streak; a wrong answer breaks it. A best
streak is kept locally. Its period and other reset and persistence rules remain
to be decided.

Core practice is intended to work offline once the app and any required audio
assets are available locally. There is no current backend or account
requirement; optional sync is only a potential future feature. Additional
subjects and challenge variants are future possibilities, not first-release
requirements.

## Open decisions

- Generated sounds versus recorded audio.
- Note pool, including range, octaves, accidentals, and answer choices.
- Streak and best-streak periods, resets, and persistence details.
- Screen design and interaction details.

The user will choose an initial design and functional/component library and
customize them as desired. No specific library has been chosen or is required.

These product choices should be settled with the user before defining tasks.
Milestone 1 scope and the board task list are not yet agreed. Browser-based
testing with Playwright is planned; Tauri-specific checks will be added only if
needed.

Sharply is in planning; the experience described here is not yet implemented.
Additional planning documents in `.docs/` are Git-ignored and may not be
available in public copies of the repository.
