# Learn Arabic, word by word

**Live site:** https://learnarabic-xi.vercel.app/

A simple Arabic learning app for complete beginners, especially Telugu speakers. It starts with the alphabet. Then it teaches one word at a time with:

- the Arabic word and how to pronounce it, in English letters and in Telugu letters
- its meaning in English and Telugu
- a short tip to help you remember it
- audio for every letter, vowel sound, word and verse

## What's inside

### 1. Alphabet (start here)
| Step | What you learn |
|---|---|
| 1. Letters | All 28 letters, grouped by shape (for example ب ت ث). Each one shows its name, its sound in English and Telugu, its 4 shapes (alone, start, middle, end) and an example word. |
| 2. Letter quiz | See a letter in any of its shapes and pick its sound. Letters you get wrong come back sooner. |
| 3. Vowel marks | Fatḥa, kasra, ḍamma, long vowels, sukūn, shadda and tanwīn, taught like Telugu గుణింతాలు (బ బి బు బా బీ బూ). Sukūn works like పొల్లు and shadda like ఒత్తు. Also covers hamza and tā marbūṭa. |
| 4. Vowel quiz | Read a letter with a vowel mark and choose how it sounds. |
| 5. Joining letters | How letters connect, the 6 letters that never join the next one (ا د ذ ر ز و), and a practice round where you join letters into words. |

### 2. Flashcards
You see the Arabic word, guess its meaning, then check. Tap **Again** or **I knew it**. Words you miss come back sooner (a simple Leitner system with boxes 0 to 4).

### 3. Quiz
Choose the correct meaning out of 4 options.

### 4. Read a surah
Surah **Al-Fatiha** and **Al-Ikhlas**, with the meaning under every word plus the meaning of each full verse in English and Telugu. Tap a word to hear it, or ▶ to hear the whole verse.

### 5. All words
A searchable list of every word in the selected set.

## Word sets

| Set | Words | Why |
|---|---|---|
| Telugu words from Arabic | 18 | Words you already know, like కలం (qalam), హక్కు (ḥaqq), జవాబు (jawāb) and ఇనాం (inʿām). The easiest place to start. |
| Everyday Arabic | 35 | Greetings, family, pronouns, and everyday words |
| Al-Fatiha | 24 | Every word of the surah |
| Al-Ikhlas | 12 | Every word of the surah |
| Common Quran words | 24 | Very frequent words such as مِنْ, فِي, قَالَ, رَبّ |

You can show meanings in **English + Telugu**, **English** only, or **తెలుగు** only.

## Files

```
index.html   the whole app (HTML, CSS and JavaScript in one file, no build step)
audio.json   384 audio clips as base64 MP3, keyed by the exact Arabic text
README.md    this file
```

Fonts load from Google Fonts: Amiri (Arabic), Noto Sans Telugu and Outfit.

## How it works

- **Progress** is saved in the browser's `localStorage` under the key `ar-wbw-v1`. It stays on that device and browser only. If you clear your browser data, your progress is lost.
- **Audio:** `speak(text)` looks up the text in `audio.json` and plays that clip. If the clip is missing, it falls back to the browser's own Arabic voice (`speechSynthesis`), if the device has one.
- **Keyboard:** Space shows the meaning, 1 = Again, 2 = I knew it, Enter = next question, ← and → move between letters.

## Run it locally

```bash
npx serve .
# or
python3 -m http.server 8000
```

Use a local server rather than opening `index.html` directly, because the page loads `audio.json` with `fetch`.

## Deploy on Vercel

This is a static site, so there's nothing to build. Put `index.html` and `audio.json` in the project root and deploy:

```bash
npx vercel --prod
```

## Adding words

Each word is one array in `index.html`:

```js
["قَلَم", "qalam", "ఖలమ్", "pen", "కలం", "Telugu కలం is this exact word."]
// [Arabic, transliteration, Telugu-letter pronunciation, English, Telugu meaning, memory tip]
```

- Add words to a set inside `DECKS`, or add a new set: `mySet: {name: "My set", words: [...]}`.
- Surahs live in `SURAH`. Each verse has its words plus a full `en` and `te` meaning. The flashcard set for a surah is built from its words automatically.
- Write the Arabic **with vowel marks** so the audio is pronounced correctly.

After you add words, regenerate `audio.json` (see below). Until you do, new words fall back to the browser voice, which may be silent on some devices.

## Regenerating audio

The clips are made offline with the Piper voice `ar_JO-kareem-medium`, using `sherpa-onnx`.

```bash
pip install "sherpa-onnx==1.12.40" soundfile numpy   # 2.x has no espeak front end for this model
curl -LO https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-ar_JO-kareem-medium.tar.bz2
tar xjf vits-piper-ar_JO-kareem-medium.tar.bz2
```

Then:

1. Collect every Arabic string the app can play: all Arabic string literals in the script, plus each letter + vowel combination, and each surah verse with its words joined by spaces.
2. Synthesize each one with speed `0.8`.
3. Convert to mono MP3 with `ffmpeg` (`-af adelay=150|150,apad=pad_dur=0.15 -ac 1 -ar 22050 -b:a 40k`). The short silence at the start and end keeps very short sounds from being cut off.
4. Save as `{ "<arabic text>": "data:audio/mpeg;base64,..." }` in `audio.json`.

The keys must match the text passed to `speak()` exactly, including vowel marks.

## Notes

- The audio is a computer voice. It's fine for practice, but for Quran recitation, listen to a qāriʾ as well.
- Telugu pronunciation guides are approximate. Sounds like ع, ح, ق and the heavy letters (ص ض ط ظ) have no exact Telugu match, so the guide describes them instead.
