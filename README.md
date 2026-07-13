# ⚽ GOLAZO

**Give any moment the World Cup treatment.** Golazo is an AI hype commentator: describe any moment in your life — your kid's first goal, the Friday deploy that worked, the sourdough that finally rose — and hear it called like the winning goal of a World Cup final, in the commentary style and language of your choosing.

## Why

Passion is the commentator's voice cracking on the word *GOL*. But that voice only shows up for ninety minutes on television. The moments that actually make up our lives — small victories nobody broadcasts — get silence. Golazo puts a commentary booth in everyone's pocket.

It's also a small love letter to accessibility: grassroots matches, kids' leagues, and everyday triumphs never get called. Now they can be.

## How it works

1. **Describe the moment** (or tap a preset: "Grandpa beat me at chess again").
2. **Pick a booth style** — *The Legend* (measured British gravitas), *La Radio* (Latin American fire, GOOOOOL mandatory), or *The Poet* (golden-age radio lyricism).
3. **Pick a language** (9 supported) and crank the **intensity dial** from 1 to 10.
4. Hit **To the booth!** — Gemini writes 60–110 words of broadcast-grade commentary that streams in word-by-word like a live feed, next to a blinking REC dot.
5. Hit **Hear it** — ElevenLabs voices it with expressive settings tuned for a commentator's energy. No ElevenLabs key? The Web Speech API steps in as the backup announcer.

Your last 8 commentaries are saved locally as **Match highlights**.

## Tech

- Single `index.html`. No framework, no build step, no backend. Deploy on any static host.
- **Google AI (Gemini 2.0 Flash)** via the `generateContent` REST API. The prompt encodes the style brief, language, an intensity scale, a word budget, and one hard rule: *never mock the smallness of the moment — its smallness is what makes it great.*
- **ElevenLabs** `eleven_multilingual_v2` for the voice, with `stability` lowered and `style` raised so the delivery actually sounds like someone standing up in the booth.
- All data and API keys stay in `localStorage` (with an in-memory fallback for sandboxed previews). Your only network calls are your own, direct to Gemini and ElevenLabs.

## Run it

1. Open `index.html` anywhere, or host it statically.
2. Click **AI settings**, paste a free [Google AI Studio](https://ai.google.dev) key (and optionally an [ElevenLabs](https://elevenlabs.io) key).
3. Bring a moment. Leave a champion.

## Design notes

Broadcast graphics, not app chrome: chalk white, pitch green, ticker yellow, and a hard black keyline everywhere. Anton in full italic skew for the headline speed, Archivo for body, Martian Mono for the ticker and metadata. The signature is the live-feed treatment of the output — scrolling ticker up top, blinking REC, commentary typing itself out at broadcast pace. `prefers-reduced-motion` disables the ticker, the blink, and the typewriter.

## License

MIT — take it to the booth.
