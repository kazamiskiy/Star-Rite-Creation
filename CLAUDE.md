# CLAUDE.md — AI Assistant Guide for Star-Rite-Creation

## Project Overview

**IPA Formant Synthesizer (mimaV1 v2.0)** — A self-contained, client-side web application for speech synthesis using formant techniques (Klatt + Fujisaki models). It converts IPA (International Phonetic Alphabet) phoneme sequences into audible speech audio using digital signal processing implemented entirely in vanilla JavaScript.

The UI is in Japanese. There is no backend, no build system, and no external dependencies.

## Repository Structure

```
Star-Rite-Creation/
├── CLAUDE.md                          # This file
├── .github/
│   └── workflows/
│       └── index.html                 # The entire application (single-file SPA)
└── .git/
```

The project consists of a **single 886-line HTML file** at `.github/workflows/index.html` containing all HTML, CSS, and JavaScript inline.

## Architecture

### File Layout Within `index.html`

| Section       | Lines (approx) | Description                                |
|---------------|----------------|--------------------------------------------|
| HTML          | 393–467        | UI structure: controls, logs, diagnostics  |
| CSS           | 9–390          | Dark theme, responsive two-column grid     |
| JavaScript    | 474–884        | DSP engine, phoneme DB, UI logic           |

### Core JavaScript Classes

- **`Resonator`** (~line 478) — Second-order resonator filter for formant modeling. Methods: `set(freq, bandwidth)`, `tick(input)`, `reset()`.
- **`GlottalSource`** (~line 484) — Simulates vocal fold vibration using the Liljencrants-Fant glottal pulse model. Methods: `gen(f0, voicing, aspiration)`, `reset()`.
- **`FormantEngine`** (~line 503) — Main synthesis engine. 5-formant cascade/parallel resonators, glottal source, frication filter, DC-blocking, radiation filter, parameter smoothing. Methods: `setVowel()`, `setVowelNow()`, `tick()`, `synth(nsamples)`.

### Key Functions

- **`parseIPA(input)`** (~line 607) — Tokenizes IPA strings into phoneme objects. Handles multi-character symbols (affricates, diphthongs, ligatures), prolongation (ː), and silence markers (`_`, `#`).
- **`textToIPA(text)`** (~line 626) — Converts orthographic text to IPA using loaded language rules (longest-match-first parsing with optional post-processing regex).
- **`synthSequence(ipaStr, options)`** (~line 646) — Orchestrates full synthesis pipeline: parses IPA, drives the `FormantEngine` per-phoneme (vowels, stops, nasals, fricatives, approximants, taps, trills, affricates, diphthongs), returns `{ samples: Float32Array, sampleRate: 44100 }`.
- **`encodeWAV(samples, sr)`** (~line 740) — Encodes audio samples to 16-bit PCM mono WAV format.

### Phoneme Database (`DB`)

Embedded in-memory database (~line 556) containing:
- **11 vowels** (i, e, a, o, u, ɯ, ɛ, ə, ɪ, ʊ, ɔ) with F1–F4 formant frequencies and bandwidths
- **23 consonants** (stops, nasals, fricatives, approximants, taps, laterals) with type, voicing, formant loci, burst/frication parameters
- **6 affricates** (ts, dz, tʃ, dʒ, tɕ, dʑ) defined as stop+fricative pairs
- **3 diphthongs** (oʊ, aɪ, eɪ) defined as start+end vowel transitions

Extensible at runtime via `data.json` file upload.

### Language Rules (`LANG`)

Loaded at runtime via `lang-*.json` file upload. Expected format:

```json
{
  "rules": { "<spelling>": "<IPA>", ... },
  "postProcess": [{ "pattern": "...", "replace": "..." }, ...]
}
```

## Technology Stack

| Layer       | Technology                        |
|-------------|-----------------------------------|
| Language    | Vanilla JavaScript (ES6+)         |
| Markup      | HTML5                             |
| Styling     | CSS3 (custom properties, grid)    |
| Audio       | Web Audio API (`AudioContext`)     |
| Export      | WAV encoding (RIFF/PCM)           |
| Fonts       | JetBrains Mono, Fira Code, Noto Sans JP |

**No frameworks, no npm packages, no build tools, no TypeScript.**

## Development Workflow

### Running Locally

Serve `index.html` from any HTTP server. Examples:

```sh
# Python
python3 -m http.server 8000 --directory .github/workflows

# Node.js (npx)
npx serve .github/workflows
```

Then open `http://localhost:8000` in a browser.

### No Build Step

There is no build, transpile, or bundle step. Edit the HTML file directly.

### No Tests

There is no test framework or test suite. Manual testing is done through the browser UI by:
1. Loading the page
2. Entering IPA sequences or text (with language files loaded)
3. Clicking Play and listening to output
4. Checking the synthesis log for errors

### No Linting / Formatting

No ESLint, Prettier, or other code quality tools are configured.

## UI Parameters (Default Values)

| Parameter           | Range       | Default |
|---------------------|-------------|---------|
| F0 (pitch)          | 50–400 Hz   | 120 Hz  |
| Vowel duration      | 50–500 ms   | 150 ms  |
| Consonant duration  | 30–300 ms   | 80 ms   |
| Transition time     | 10–100 ms   | 40 ms   |
| Volume              | 0–100       | 0.60    |

Audio output: 44100 Hz sample rate, mono, 16-bit PCM.

## Coding Conventions

- **Single-file architecture**: All code lives in one HTML file. Keep it that way unless there is a strong reason to split.
- **No external dependencies**: The project deliberately avoids npm packages and CDN imports. All DSP and UI logic is self-contained.
- **CSS custom properties**: Theming uses CSS variables defined on `:root`. Modify those for visual changes.
- **Japanese UI**: All user-facing text is in Japanese. Maintain this convention.
- **Embedded phoneme data**: The default phoneme database is hardcoded in JavaScript. External data files extend but do not replace it (they merge via `Object.assign`).
- **Caution with line references**: Since everything is in one file, be precise about which section (HTML/CSS/JS) you are editing.

## Important Notes for AI Assistants

1. **File location is unusual**: The app lives at `.github/workflows/index.html`, not in a typical `src/` or root location.
2. **No package.json**: Do not attempt to run `npm install` or similar commands — they will fail.
3. **No .gitignore**: None exists. Be careful not to commit unnecessary files.
4. **Single commit history**: The repo has one commit on `master`. Work on feature branches as directed.
5. **DSP code is sensitive**: The `Resonator`, `GlottalSource`, and `FormantEngine` classes implement precise acoustic models. Changes to filter coefficients, sample generation, or synthesis parameters require understanding of digital signal processing fundamentals.
6. **Browser-only testing**: There is no CLI or automated test path. Validate changes by opening the page in a browser.
