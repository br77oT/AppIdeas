# TTS Server: product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, API, audio pipeline, data, deployment and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:
- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later. Many "Should" items fix a gap in the original; section 14 explains each gap.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.
- `<server>` is the server's base URL, by default `http://localhost:4006`.

---

## 1. Purpose and users

### 1.1 What it is

TTS Server is a local HTTP service that turns a short piece of text into speech. A caller sends text and a voice id, and gets back one complete WAV or MP3 file. Every render is kept on disk, so the same request is instant the next time.

What it offers:
- **two speech engines behind one API**: Piper (a local command-line program with local voice models) and Kokoro (a better-sounding model running in a Docker container that this server calls);
- **one voice list** covering both engines, each voice tagged with its engine, gender and language;
- **speed control**, with an optional "smooth speed" mode that keeps fast speech clear;
- **effect presets** (warm, radio, audiobook, pitch shifts and so on);
- **per-voice metadata**: description, notes, rating, a loudness correction in dB, and a hidden flag that removes a voice from every caller's picker;
- **a disk cache** with statistics and a clear command;
- **a Socket.IO interface** as an alternative to HTTP;
- **a small test page** at `/`.

### 1.2 Users

The users are mostly other programs, all on the same machine or local network:
- **The Bookr reader**, the main caller, which reads books aloud sentence by sentence (see `bookrreader-spec.md`).
- **The library backend**, which serves the reader and proxies `/tts/*` to this server (see `bookrlibrary-spec.md`). It also calls the server directly when it pre-generates chapter audio.
- **A browser extension and a userscript** that read any web page aloud.
- **Several other local apps** (planners, editors, notebooks, tutors) that add a "read aloud" button through a small proxy of their own.
- **The owner**, who uses the test page to check the server, and the reader's voice audition page to rate and tune voices.

There are no accounts and no auth.

### 1.3 Goals

1. One stable, simple endpoint that any app can call with a plain GET.
2. Repeat requests answered from disk, without touching an engine.
3. Engines are interchangeable. A caller needs only a voice id, never an engine name.
4. No machine-learning dependencies in the server process itself.
5. A stopped engine is reported clearly and differently from a failed render, so a reader can pause instead of skipping sentences.

### 1.4 Non-goals

The server does none of the following. Callers must not expect it:
- **No text splitting.** One request gives one clip. The caller splits a document into sentences.
- **No word or sentence timings.** Nothing in any response says when a word is spoken. Callers highlight per sentence by sending one sentence per request and watching the clip start and end.
- **No streaming.** The whole clip is rendered before the first byte is sent.
- **No markup** (SSML), no pronunciation dictionary, no language detection.
- **No joining of clips**, no chapter files, no job queue. The library backend builds chapter audio itself.
- **No internet calls** at run time. Only the install scripts download anything.

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Engine** | A speech generator behind the API. Two exist: `piper` and `kokoro`. Each can list its voices, name its default voice, say whether it owns a voice id, and turn text into a WAV. |
| **Piper** | An offline neural speech program, run as a command. Each voice is an `.onnx` model file plus an `.onnx.json` description. It runs on the CPU. |
| **Kokoro** | The Kokoro-82M model, served by the Kokoro-FastAPI container through an OpenAI-compatible API, on port 8880. It runs on a GPU or the CPU. |
| **Sidecar** | The separately run Kokoro container. The server only makes HTTP calls to it; it never starts or stops it. |
| **Voice id** | The string that names a voice, such as `en_US-lessac-high` (Piper) or `af_heart` (Kokoro). Unique across engines. |
| **Default voice** | The voice used when a request names none. `af_heart` as shipped. |
| **Clip / render** | One finished audio file for one request. |
| **Native speed** | Speed applied by the engine itself while speaking. |
| **Smooth speed** | An opt-in mode: the engine speaks at no more than 1.5×, and the rest of the speed-up is a pitch-preserving time-stretch. |
| **Native speed cap** | The 1.5× limit used by smooth speed. |
| **Effect** | A named ffmpeg audio filter preset, such as `podcast`. |
| **Gain offset** | A loudness correction in dB, stored per voice and applied to every render of that voice. |
| **Voice metadata** | The description, notes, rating, gain offset and hidden flag stored per voice id. |
| **Hidden (nuked) voice** | A voice removed from the normal voice list. Its model stays, and a request that names it still works. |
| **Audition page** | The reader app's page for comparing, rating, hiding and levelling voices. It lives in the reader, not here, but this server stores its data. |
| **Cache key** | A hash of everything that affects a clip. It is also the cache file's name. |

---

## 3. Recommended stack and runtime shape

Recommended (this is what the original uses; equivalents are fine):
- **Server:** Node 22 with Express, as plain JavaScript with no build step. One process, one port (4006).
- **Sockets:** Socket.IO 4 on the same port. It also serves its own browser client at `/socket.io/socket.io.js`.
- **Audio processing:** the `ffmpeg` command, ideally built with the `rubberband` filter.
- **Piper:** the `piper` command, for example from the `piper-tts` Python package.
- **Kokoro:** the Kokoro-FastAPI container image, in its GPU or CPU version.
- **Storage:** plain files. No database.

Runtime shape:
- The Node process holds no models. "Local" Piper still means **one new `piper` process per render**, which loads the model each time.
- Each audio step that needs ffmpeg is one more short-lived process.
- All audio passes through pipes and memory. There are no temporary audio files.

Suggested modules:
- configuration;
- HTTP and socket layer;
- engine registry, plus one module per engine;
- Piper voice files;
- voice metadata;
- effects (every ffmpeg call);
- cache.

### 3.1 The life of a request

1. Read the parameters and fill in the defaults. No text: 400.
2. Choose the voice: the one named, else the default voice.
3. Work out the gain offset: the request's, else the voice's stored one, else 0.
4. Compute the cache key. If caching is on and the file exists, send it and stop.
5. Normalise the text (section 5.1).
6. Find the engine that owns the voice, and render a WAV.
7. If smooth speed left a remainder, time-stretch the clip.
8. Apply the effect and the gain offset together, in one ffmpeg pass.
9. If MP3 was asked for, encode it.
10. If caching is on, write the file.
11. Send the audio with its headers.

Steps 7, 8 and 9 are skipped when they have nothing to do. A plain WAV request therefore never uses ffmpeg. An MP3 with an effect at 2× smooth speed uses three ffmpeg processes.

---

## 4. Engines and voices

### 4.1 Engine registry

The registry must:
- keep the engines in a fixed order, Piper first, then Kokoro;
- join the voice lists of all enabled engines, in that order;
- send each request to the first enabled engine that owns the voice id;
- fall back to the configured default engine (`kokoro`) when no engine owns the id, and to the first enabled engine if the default one is disabled;
- fail with "No TTS engine available" when every engine is disabled.

Adding an engine should need only one new module and one registry entry.

**Choosing the default voice**, in order:
1. the configured default voice, if an engine owns it;
2. the default engine's own default voice;
3. the first enabled engine that has a default voice;
4. none. A synthesis request without a voice then gets 400 "No voice available".

A hidden voice can still be the default.

### 4.2 Piper

**Voice discovery.** The server lists every `*.onnx` file in the voices folder. The id is the file name without its extension. The folder is read again on each listing and lookup, so a newly copied model appears without a restart.

**Voice details** come from the file name, `<language>_<REGION>-<speaker>-<quality>`:
- `en_GB-cori-high` gives language `en`, region `GB`, speaker `cori`, quality `high`.
- A missing quality is reported as `medium`.

**Gender** is inferred from the name, in this order:
1. it contains `female` or `_f_`: female;
2. it contains `male` or `_m_`: male;
3. it contains a known speaker name:
   - female: lessac, amy, alba, cori, jenny, jenny_dioco, semaine, southern_english_female, libritts, libritts_r, ljspeech, kathleen, kristin;
   - male: alan, joe, ryan, kusal, aru, northern_english_male, danny, elliot, bryce, norman, tom;
4. otherwise `unknown`.

**Order.** Should be female, then male, then unknown, and by name within each. (The original intends this but gets it wrong; see section 14.)

**Default Piper voice:** the configured default voice if Piper has it, else the first in the list.

**Rendering:**
- Start `piper` with the model path, raw output to standard output, and a length scale of 1 ÷ speed. Write the text to its standard input and close it.
- Collect the raw samples. Add a standard 44-byte WAV header: 22,050 Hz, mono, 16-bit.
- A non-zero exit code is an error: "Piper exited with code <n>".
- Piper's messages go to the server log.
- For a multi-speaker model, the first speaker is always used. There is no speaker parameter.
- If asked for a voice Piper does not have, it uses its default voice. This happens only when Kokoro is disabled, since otherwise unknown ids go to Kokoro.

The sample rate is fixed in configuration, not read from the model. A rebuild must read `audio.sample_rate` from the voice's `.onnx.json`, because low-quality Piper voices use 16,000 Hz and would play too fast.

### 4.3 Kokoro

**Connection settings:** base URL (default `http://localhost:8880`), an optional bearer token, model name (`kokoro`), default voice (`af_heart`), an optional fixed voice list, and a timeout of 30 s.

**Voice discovery.** At startup, in the background, the server calls `GET <kokoro>/v1/audio/voices`. The answer may be:
- an object with a `voices` list, or a bare list;
- of strings, or of objects with an `id` or a `name`.

A failure is logged and is not fatal. A fixed voice list, if configured, is shown until the live list replaces it.

The original fetches this list **only once**. If the container is down when the server starts, Kokoro voices stay missing from the list until the server restarts, although requests that name them work. A rebuild must fetch again: on a successful probe, after a successful render while the list is empty, or on a timer while it is empty.

**Voice details** come from the id's first two letters:

| First letter | Language | Region |
|---|---|---|
| a | en | US |
| b | en | GB |
| e | es | |
| f | fr | |
| h | hi | |
| i | it | |
| j | ja | |
| p | pt | BR |
| z | zh | |

The second letter is the gender: `f` or `m`. The speaker is the part after the first underscore. Quality is always `high`. An id that does not fit the pattern gets language `en` and gender `unknown`.

**Ownership.** Kokoro owns an id that is in its list, or that looks like a Kokoro id: a letter, then `f` or `m`, an underscore, and a letter. The second rule must exist, so that requests work before the list has loaded.

**Rendering:** `POST <kokoro>/v1/audio/speech` with:
```
{model, input: text, voice, response_format: "wav", speed}
```
- Speed is limited to 0.25–4.0.
- The bearer token is sent as an `Authorization` header when one is set. Kokoro-FastAPI ignores it; other gateways may need it.
- The WAV is passed on unchanged. Kokoro produces 24,000 Hz audio, so **the two engines have different sample rates** and a caller that joins clips must resample.

**Errors:**
- No connection, or no response headers within 30 s: the engine counts as **down**. The API answers 503 with `code: "engine_down"` (section 8.3).
- Any HTTP error from Kokoro: an ordinary failure, "Kokoro sidecar error: HTTP <status> - <first 200 characters>".

**Probe:** the same voices call with a 1.5 s limit. Any successful answer means up.

### 4.4 Voice object

```
{
  id: string            "af_heart"
  name: string          the same as id
  engine: string        "piper" | "kokoro"
  gender: string        "female" | "male" | "unknown"
  language: string      two-letter code
  region: string        "US", "GB", "BR" or ""
  speaker: string       "heart"
  quality: string       Piper: from the file name; Kokoro: "high"
  hidden?: true         only when hidden voices were asked for
}
```

The model's file path must never appear in any response.

### 4.5 Voice metadata

Any voice id may have an entry:

| Field | Type | Rules |
|---|---|---|
| description | string | Cut to 2,000 characters. |
| rating | "good", "ok", "bad" or null | Anything else becomes null. |
| gainDb | number | Limited to −18…+18 and rounded to the nearest 0.5. Not a number becomes 0. |
| hidden | boolean | |
| notes | list of `{ts: number, text: string}` | `ts` is the creation time in milliseconds and also the note's id. Text is trimmed and cut to 4,000 characters. |

Behaviour:
- The gain offset applies to **every** render of that voice, for every caller.
- Changing it changes the cache key, so old clips are not reused. They stay on disk.
- Voices with no offset keep the same cache key as if the feature did not exist.
- Hiding a voice removes it from `GET /api/voices` and from nothing else.
- Metadata can be stored for an id that no engine has.

---

## 5. Text and audio processing

### 5.1 Text preparation

Text preparation is deliberately small. These characters are replaced, because engines pronounce them oddly:

| Input | Becomes |
|---|---|
| Curly, low and reversed double quotes, double prime (U+201C–U+201F, U+2033, U+2036) | `"` |
| Curly, low and reversed single quotes, prime (U+2018–U+201B, U+2032, U+2035) | `'` |
| En dash, em dash (U+2013, U+2014) | `-` |
| Ellipsis character (U+2026) | `...` |

Nothing else changes. There is no trimming, and no handling of numbers, abbreviations, links, code, emoji or markdown. Callers must remove anything they do not want spoken.

Piper treats each line of input as a separate piece of speech. Callers should replace line breaks inside a sentence with spaces.

The cache key uses the text **before** this step, so curly-quoted and straight-quoted versions of a sentence are stored separately.

### 5.2 Speed

- `speed` is a multiplier; 1.0 is normal. The original does not check the range, beyond Kokoro's own 0.25–4.0 limit. A rebuild should reject or limit values outside 0.25–4.0 for both engines.
- **Normal mode:** the engine does all of it. Kokoro under-delivers at high speed: in one measurement, 2× gave about 1.85× and 3× about 2.32×. Words also start to run together above about 1.5×.
- **Smooth mode** (`smoothSpeed`): when the speed is above the cap of 1.5, the engine renders at 1.5 and ffmpeg stretches the result by speed ÷ 1.5. At 3×, that is 1.5 native and a 2.0 stretch. Pitch is kept. The result is close to the exact speed asked for, so it is both clearer and a little faster than normal mode.
- At or below 1.5×, smooth mode changes nothing.

**Stretching** uses ffmpeg's `rubberband` filter when it exists (checked once at startup), with crisp transients and the quality pitch setting. Otherwise it uses a chain of `atempo` steps, each between 0.5 and 2.0.

Many callers always ask for speed 1 and change the playback rate in the browser. That gives one cached clip for all speeds, and instant speed changes.

### 5.3 Volume

`volume` is accepted and is part of the cache key, but **no engine applies it**. It has no effect on the sound. A rebuild should either implement it as an ffmpeg gain or remove it. Until then, callers should set the volume on their audio element.

### 5.4 Effects

| id | Name | Description | ffmpeg filter |
|---|---|---|---|
| none | None | | none |
| warm | Warm | Adds bass warmth | `bass=g=4:f=100:w=0.6,treble=g=-1` |
| bright | Bright | Clearer, more present | `treble=g=3:f=3000,bass=g=1` |
| room | Room | Subtle room ambience | `aecho=0.8:0.88:40:0.3` |
| hall | Hall | Larger space reverb | `aecho=0.8:0.9:60\|80:0.3\|0.2` |
| chorus | Chorus | Richer, fuller voice | `chorus=0.5:0.9:50\|60:0.4\|0.3:0.25\|0.2:2\|1.5` |
| radio | Radio | Broadcast style compression | `compand=attacks=0.1:decays=0.3:points=-80/-80\|-45/-15\|-27/-9\|0/-7,bass=g=2,treble=g=1` |
| podcast | Podcast | Warm, compressed, professional | `compand=attacks=0.2:decays=0.5:points=-80/-80\|-50/-20\|-30/-10\|0/-5,bass=g=3:f=100,aecho=0.8:0.9:30:0.2` |
| audiobook | Audiobook | Clear, gentle warmth | `bass=g=2:f=80,treble=g=1:f=4000,aecho=0.8:0.9:25:0.15` |
| deeper | Deeper | Pitch down ~1.5 semitones | `rubberband=pitch=0.917:pitchq=quality` |
| higher | Higher | Pitch up ~1.5 semitones | `rubberband=pitch=1.09:pitchq=quality` |

(The `\|` in the table is a plain `|`.)

- An unknown effect name is treated as `none`, without an error. The `X-Effects` header says what was used.
- The two pitch effects need a `rubberband` build of ffmpeg. They have no fallback.

### 5.5 Gain

The gain offset is an ffmpeg `volume` filter in dB, placed after the effect in the same pass. An offset under 0.05 dB either way is ignored.

### 5.6 Output formats

| Format | Type | Details |
|---|---|---|
| wav (default) | `audio/wav` | 16-bit. The engine's own sample rate: 22,050 Hz for Piper, 24,000 Hz for Kokoro. |
| mp3 | `audio/mpeg` | 128 kbps. |

- Only the exact value `mp3` gives MP3. Everything else, including a typo, gives WAV.
- **WAV length caveat.** A WAV that has passed through ffmpeg was written to a pipe, so its header may hold a placeholder length instead of the real one. Kokoro may do the same. Callers should decode to the end of the data and not trust the header. A rebuild should correct the header before sending.

---

## 6. Caching

### 6.1 Key and files

- The key is an MD5 hash of a JSON object with these fields, in this order: text, voice, speed, volume, format, effects, smooth.
- When the voice has a gain offset, the volume field becomes `<volume>@<gain to one decimal>dB`, for example `1@3.0dB`.
- The file is `<key>.wav` or `<key>.mp3`, all in one flat folder, created at startup if missing.
- A clip does not record its text, voice or date. The folder cannot be browsed by meaning.

### 6.2 Behaviour

- Caching is on unless the request turns it off. With caching off, the clip is neither read from nor written to the cache, so an existing entry is **not** refreshed.
- Entries never expire, and there is **no size limit**. The folder only shrinks when someone clears it.
- The key covers neither the engine nor the server's settings. After changing an effect's filter, the MP3 bitrate or the speed cap, or replacing a model, the old clips are still served until the cache is cleared.
- Only successful renders are stored.

A rebuild should:
- add a size limit that removes the least recently used clips;
- put the engine that really spoke, and a settings version, in the key;
- write to a temporary file and rename it, so a crash cannot leave half a clip.

---

## 7. Queueing and concurrency

- There is **no queue and no limit**. Every request that misses the cache starts at once: one `piper` process, or one Kokoro call, plus any ffmpeg processes.
- Two identical requests at the same time both render. The later one overwrites the same cache file.
- A request is not cancelled when its caller disconnects. The render finishes and is cached. The reader depends on this being harmless: a preload it abandons still warms the cache.
- There is no priority. A sentence wanted now competes with preloads.
- Cache reads and writes, and voice folder listings, are synchronous and briefly block other requests.
- The only time limit is Kokoro's 30 s, and it stops once response headers arrive. Piper and ffmpeg can run for ever.

Callers limit themselves. The reader can send about 20 preloads at once, and the audition page keeps two renders in flight.

A rebuild should add:
- one shared render for identical requests in progress;
- a limit per engine (for example 2 for Kokoro and the core count for Piper), with waiting requests in order;
- a `priority` hint so live playback goes ahead of preloads;
- time limits on Piper and ffmpeg, killing the process when they pass.

---

## 8. HTTP API

### 8.1 General rules

- No authentication. Every origin is allowed (CORS `*`), with methods GET, POST, PUT, DELETE, OPTIONS and the `Content-Type` request header. Any OPTIONS request answers 200.
- JSON bodies are limited to 100 KB. GET requests are limited by Node's 16 KB header size, so text over a few thousand characters must use POST.
- Errors the app raises are JSON: `{error: string}`. A malformed or oversized JSON body gets the framework's HTML error page (400 or 413) without CORS headers; a rebuild should return JSON.
- An unknown path gets the framework's 404 page.

| Method and path | Purpose |
|---|---|
| `GET /` | Test page |
| `GET /api/health` | Is the server up, and optionally the engines |
| `GET /api/config` | Settings and effect list |
| `GET /api/effects` | Effect list |
| `GET /api/voices` | Voice list |
| `GET`, `POST /api/tts` | Make speech |
| `GET /api/voice-meta` | All voice metadata |
| `PUT /api/voice-meta/:id` | Change one voice's metadata |
| `POST /api/voice-meta/:id/notes` | Add a note |
| `DELETE /api/voice-meta/:id/notes/:ts` | Delete a note |
| `GET /api/cache/stats` | Cache size |
| `DELETE /api/cache` | Delete every cached clip |

### 8.2 `GET` and `POST /api/tts`

The two forms behave the same. GET takes query parameters; POST takes a JSON object. Numbers and booleans may be sent as strings.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| text | string | required | What to say. An empty value is an error. |
| voice | string | the default voice | A voice id. |
| speed | number | 1.0 | Speed multiplier. Zero or not a number becomes 1.0. |
| volume | number | 1.0 | Has no audible effect (5.3). |
| format | string | `wav` | `wav` or `mp3`. |
| effects | string | `none` | An effect id. |
| smoothSpeed | boolean | false | On for `true`, `1`, `"true"` or `"1"`. |
| useCache | boolean | true | Off for `false`, `"false"` or the **string** `"0"`. In a JSON body the number 0 leaves it on. |
| gainDb | number | the voice's stored offset | Overrides the offset for this request only. `0` means no offset. Not limited. Used to preview a level before saving it. |

**Success: 200** with the audio as the body, and these headers, all readable by cross-origin pages:

| Header | Value |
|---|---|
| Content-Type | `audio/wav` or `audio/mpeg` |
| X-Cache | `HIT` or `MISS` (`MISS` also when caching is off) |
| X-Format | `wav` or `mp3` |
| X-Effects | the effect used |
| X-Voice | the voice **asked for**, or the default voice |
| X-Gain-Db | the gain offset used, to one decimal |

The response has a length and an ETag but no `Cache-Control`. Range requests are not supported.

**Examples:**
```
GET <server>/api/tts?text=Hello%20world&voice=af_heart&format=mp3

POST <server>/api/tts
{"text": "Hello world.", "voice": "en_GB-cori-high", "speed": 2, "smoothSpeed": true, "format": "mp3"}
```

### 8.3 Errors from `/api/tts`

| Status | Body | When |
|---|---|---|
| 400 | `{error: "Text is required"}` | No text. |
| 400 | `{error: "No voice available"}` | No voice named and no default exists. |
| 503 | `{error: string, code: "engine_down", engine: "kokoro"}` | Kokoro refused the connection or took over 30 s to answer. |
| 500 | `{error: string}` | Everything else: Kokoro returned an error (including for an unknown voice), Piper or ffmpeg failed or is missing, the text was not a string. |

`code: "engine_down"` is part of the contract. Callers use it to pause and offer to start the engine. The original's message also mentions a button in the reader; a rebuild should keep the message neutral and let callers word their own help.

There is no automatic fallback from Kokoro to Piper. With the shipped default voice, a request that names no voice fails while Kokoro is down.

### 8.4 Health and settings

**`GET /api/health`** → `{status: "ok", port, engines: [{id, enabled}]}`. Always 200 while the server runs.

**`GET /api/health?probe=1`** adds `up: boolean` to each engine. Kokoro is really asked, with a 1.5 s limit. An enabled Piper always reports `up: true`, even with no program or voices. A disabled engine reports false. The overall status stays 200 and `ok` even when an engine is down, so callers must read `engines`.

**`GET /api/config`** →
```
{
  port, cacheDir, voicesDir,
  defaultSpeed: 1.0, defaultVolume: 1.0, defaultVoice: string | null,
  defaultFormat: "wav",
  sampleRate: 22050, numChannels: 1, bitsPerSample: 16, mp3Bitrate: 128,
  effects: [{id, name, description}],
  engines: [{id, enabled}]
}
```
`cacheDir` and `voicesDir` are full paths on the server's disk. A rebuild should leave them out, or send them only to loopback callers.

**`GET /api/effects`** → the same `effects` list.

### 8.5 Voices

**`GET /api/voices`** → a list of voice objects (4.4): Piper first, then Kokoro, without hidden voices.

**`GET /api/voices?includeHidden=1`** (or `true`) → all voices. Hidden ones carry `hidden: true`.

### 8.6 Voice metadata

- **`GET /api/voice-meta`** → an object keyed by voice id: `{"<id>": {description?, rating?, gainDb?, hidden?, notes?}}`. Unset fields are absent.
- **`PUT /api/voice-meta/:id`** with any of `{description, rating, gainDb, hidden}` → the whole updated entry. Fields not sent are kept. Unknown fields, including `notes`, are ignored. A body that is a list gets 400 "JSON object body required".
- **`POST /api/voice-meta/:id/notes`** `{text}` → the new note `{ts, text}`. Empty text: 400 "Note text required".
- **`DELETE /api/voice-meta/:id/notes/:ts`** → `{success: true}`, or 404 "Note not found".

### 8.7 Cache

- **`GET /api/cache/stats`** → `{count, wavCount, mp3Count, totalSize (bytes), totalSizeMB (string, two decimals)}`. It reads every file's size, so it gets slower as the cache grows.
- **`DELETE /api/cache`** → `{success: true, deleted: n}`. Deletes every `.wav` and `.mp3` in the cache folder at once, with no confirmation.

### 8.8 Socket.IO

Same port, default path, any origin allowed.

| Direction | Event | Payload |
|---|---|---|
| to server | `tts` | `{text, voice?, speed?, volume?, format?, effects?, useCache?, requestId?}` |
| to client | `tts:audio` | `{requestId, audio (base64), format, effects, cacheHit, cacheKey}` |
| to client | `tts:error` | `{requestId, error}` |
| to server | `voices` | none |
| to client | `voices:list` | the voice list, without hidden voices |

- Replies go only to the socket that asked. They may arrive out of order, so `requestId` must be used to match them.
- The stored gain offset is applied, and cache entries are shared with HTTP.
- Differences from HTTP in the original: no smooth speed, no `gainDb` override, no `engine_down` code in errors, and values must have the right type (a string `"false"` for `useCache` counts as true).
- No known caller uses it except the test page. A rebuild may drop it. If kept, it must share one code path with HTTP.

---

## 9. How callers use it

### 9.1 Recommended pattern

1. Load `GET /api/voices` for the picker, grouped by `engine`, and `GET /api/config` for `defaultVoice`. Both can be kept for a few minutes.
2. Split the text into sentences, clean each one, and skip empty ones.
3. Request each sentence as MP3, with caching on.
4. While one plays, request the next ones to warm the cache.
5. Highlight the sentence while its clip plays. For multi-voice text, request each part with its own voice and play them in turn.
6. On 503 `engine_down`, pause and say which engine is down. Poll `/api/health?probe=1` until it is up. On a refused connection, say that the server itself is down.

### 9.2 Who calls what

| Caller | How |
|---|---|
| Bookr reader | Through the library backend's `/tts` proxy. GET, MP3, cached, with `speed` and `smoothSpeed`. Preloads up to 20 sentences ahead, refilling when fewer than half are left. Checks health with a 3 s limit, adding `probe=1` after an engine-down error. |
| Reader's audition page | Voices including hidden ones, metadata, config, cache statistics. Renders with speed, effects and smooth speed, and shows `X-Cache` and `X-Gain-Db`. Can pre-render all its samples, two at a time. |
| Library backend, `/tts` proxy | Removes the `/tts` prefix and forwards any method, headers and body. Requires a login. Returns 502 `{error}` when this server is unreachable. |
| Library backend, chapter audio | POST, WAV, **caching off**, for Kokoro voices only; it runs Piper itself. Checks health first, then resamples and joins the clips. |
| Browser extension, userscript | Call this server directly, at an address the user can change. The extension asks for WAV at speed 1 and changes speed in the browser; the userscript can use smooth speed. |
| Other local apps | A small server-side client and a proxy route. Typically GET, MP3, speed 1, a 30 s limit, 5 s for the voice list and a five-minute voice cache. A port check tells "down" from "failed". The browser sets the playback rate. |

These calls must keep working unchanged: `GET` and `POST /api/tts`, `GET /api/voices`, `GET /api/config` (`defaultVoice`), `GET /api/health`, and the `X-Cache` header.

Proxying is preferred over calling from the browser. It keeps requests on one origin, works over HTTPS, and leaves one place to set the address.

### 9.3 Starting and stopping the services

This server has no control endpoints. The library backend offers the reader localhost-only routes to start or restart this server and the Kokoro container, and to switch Kokoro between GPU and CPU. `bookrlibrary-spec.md` covers them. Two things must agree between the projects: this server's folder name, and the Kokoro container names (see section 14).

---

## 10. Data model and persistence

| Data | Where | Notes |
|---|---|---|
| Settings | a configuration file in the project | Read once at startup. Some values come from the environment (12.2). |
| Voice metadata | `data/voice-meta.json` | One JSON object keyed by voice id. Read at startup and kept in memory. Every change rewrites the file through a temporary file and a rename. |
| Cached clips | the cache folder, outside the project | Disposable. Safe to delete at any time. |
| Piper voices | the voices folder | `<id>.onnx` and `<id>.onnx.json`. Read only. |
| Kokoro voices | inside the container | |
| Test page setting | browser storage, key `tts-autoplay` | `true` or `false`. |

Rules for a rebuild:
- Voice metadata holds the owner's own notes. Keep it out of version control and out of container images, and back it up.
- If the metadata file exists but cannot be read, stop or set the bad file aside. The original silently starts empty, and the next save then destroys the old data.

---

## 11. Test page

One page at `/`, a single HTML file with no build step. It is for checking the server, not for daily use.

### 11.1 Content

The title "TTS Server", then three cards.

**Server Configuration.** A two-column table: Port, Voices Dir, Sample Rate, Channels, Bit Depth, Default Format, MP3 Bitrate, Effects ("11 presets").

**Cache Directory.**
- The cache folder's path in a grey monospace strip.
- Four figures: Total Files, WAV Files, MP3 Files, Total Size (scaled to B, KB, MB or GB).
- **Refresh Stats**, and **Clear All Files** in red. Clearing asks "Clear all cached audio files? This cannot be undone." and then says how many files were deleted.

**Text to Speech.**
- A text area with a sample sentence already in it.
- Four selects in one row:
  - Voice, grouped by engine, each shown as "<name> (<gender>)";
  - Speed: 0.5, 0.75, 1.0, 1.25, 1.5 and 2.0;
  - Format: WAV or MP3;
  - Effects, with each description as a tooltip.
- Checkboxes: **Use Cache** (on) and **Auto-play when generated** (remembered in the browser).
- **Generate (HTTP)** and **Generate (Socket)**.
- A status box, and an audio player that appears after the first clip.

### 11.2 Behaviour

- Empty text shows "Please enter some text" in red.
- While working, the pressed button is disabled and the status reads "Generating..." or "Generating via Socket...".
- On success: "Generated in <n>ms (<FORMAT>, FX: <effect>, Cache: HIT|MISS)", without the FX part when there is no effect. The cache figures refresh.
- On failure: "Error: <message>".

Should: start on the server's default voice (the original starts on the first in the list), offer smooth speed, show engine status from the probe, and say so when the voice list cannot be loaded.

### 11.3 Look

| Element | Value |
|---|---|
| Page | background `#f5f5f5`, one centred column, at most 900px wide, 2rem padding |
| Font | the system sans-serif stack; monospace for paths and settings values |
| Cards | white, 8px radius, 1.5rem padding, 1rem apart, shadow `0 1px 3px rgba(0,0,0,0.1)` |
| Headings | page `#1e293b`; card `#334155`, 1.1rem, with a thin line below |
| Labels | `#475569`, medium weight |
| Borders | `#e2e8f0`; inputs have a 6px radius |
| Primary button | `#2563eb`, hover `#1d4ed8` |
| Secondary button | `#64748b`, hover `#475569` |
| Danger button | `#dc2626`, hover `#b91c1c` |
| Disabled button | `#94a3b8` |
| Status: info | `#0369a1` on `#e0f2fe` |
| Status: success | `#166534` on `#dcfce7` |
| Status: error | `#991b1b` on `#fee2e2` |
| Figures | `#f8fafc` boxes, values 1.5rem semi-bold, labels 0.8rem `#64748b` |

There are no icons and no dark theme.

---

## 12. Non-functional requirements

### 12.1 Security

The original listens on every network interface, with no login and CORS open to all sites. Anyone on the network, and any web page open in the owner's browser, can make speech, read and change voice notes, hide voices and clear the cache.

A rebuild must:
- listen on loopback by default, with an explicit setting to open it to the network;
- limit changing calls (metadata, cache) to loopback or a token, and check their `Origin`;
- allow cross-origin reads only from a configured list, which must be able to include the browser extension;
- limit text length (for example 5,000 characters), speed, gain and concurrent renders;
- check the type of every parameter, so that no request can crash the process;
- reject metadata ids that collide with built-in object names such as `__proto__` and `constructor`;
- start external programs with argument lists, never through a shell (the original does this for Piper and ffmpeg);
- log text lengths, not text. The original logs the first 50 characters of each render, so logs contain pieces of whatever is being read.

A server reachable from the internet also needs a login and rate limits in front of it.

### 12.2 Environment variables

| Variable | Purpose | Default |
|---|---|---|
| PORT | Port | 4006 |
| PIPER_PATH | The Piper program | `piper` on the path |
| PIPER_VOICES_DIR | Piper voices folder | the user's local data folder, `piper-voices` |
| FFMPEG_PATH | The ffmpeg program | `ffmpeg` on the path |
| KOKORO_ENABLED | `false` turns Kokoro off | on |
| KOKORO_URL | Kokoro's address | `http://localhost:8880` |
| KOKORO_API_KEY | Bearer token for Kokoro | a placeholder, not a secret |
| KOKORO_MODEL | Model name sent to Kokoro | `kokoro` |
| KOKORO_DEFAULT_VOICE | Kokoro's own default voice | `af_heart` |

Only in the configuration file: default voice, default engine, Piper on or off, cache folder, Kokoro timeout and fixed voice list, speed cap, sample format, MP3 bitrate, effects. A rebuild should add variables for the cache folder, the default voice and the listen address.

### 12.3 Limits

| Limit | Value |
|---|---|
| JSON body | 100 KB |
| GET request line and headers | 16 KB |
| Text length | none |
| Concurrent renders | none |
| Cache size | none |
| Kokoro speed | 0.25–4.0 |
| Kokoro response | 30 s |
| Kokoro probe | 1.5 s |
| Description, note | 2,000 and 4,000 characters |
| Stored gain | −18…+18 dB, in steps of 0.5 |

### 12.4 Robustness

Must:
- start and serve the test page, cached clips and Piper voices when Kokoro is down;
- start when the voices folder is missing (an empty list);
- survive a failing Piper or ffmpeg, including one that exits before reading all its input. An unhandled pipe error must not end the process;
- keep the port rule: never kill whatever holds the port. If the port is taken, say so and exit. The original kills the holder at startup, whoever owns it.

### 12.5 Launcher convention

The server has no launcher of its own. The parent project's `startup-ui.sh` starts it together with the library backend:
- It starts this server first and waits up to 20 s for the port. The reader still starts if this server does not.
- It is idempotent: if this project's server already holds 4006, it is left alone.
- **4006 is reserved for this server.** The launcher ends any other process holding it, on start and on `--stop`. This is a deliberate exception to the machine's rule of checking the owner first.
- `--stop` stops both servers. `--status` and `--port` refer to the library backend only.
- The server runs detached and logs to `tts.log` in the parent project.

`startup-ui.notes.md` in the parent project records both ports. After editing the code, the server must be restarted.

### 12.6 Performance

- A cache hit costs one file read.
- A Kokoro sentence on a GPU is usually well under a second. The container takes about 15 s to load its model after a start.
- Piper's time includes loading the model for each clip. A rebuild could keep one Piper process per recently used voice.

---

## 13. Installation, deployment, tests and build order

### 13.1 Installing the engines

Three scripts, all safe to run again:
- **Piper:** installs `piper-tts` with pip if the command is missing, then downloads three voices from the public Piper collection: `en_US-lessac-medium`, `en_US-amy-medium`, `en_GB-alan-medium`.
- **Extra voices:** ten more English voices at medium quality. Male: `en_US-joe`, `en_US-ryan`, `en_US-kusal`, `en_GB-aru`, `en_GB-northern_english_male`. Female: `en_GB-alba`, `en_GB-cori`, `en_GB-jenny_dioco`, `en_GB-semaine`, `en_US-libritts_r`.
- **Kokoro:** runs the container with Docker.
  - Picks the GPU image when an NVIDIA card answers, else the CPU image. `--gpu` and `--cpu` force one.
  - Waits until the voices endpoint answers, 300 s by default, and prints the container's recent log if it fails.
  - Other options: `--port`, `--name`, `--image`, `--recreate`, `--timeout`, `--status`, `--stop`, `--help`. The first run downloads several GB.

### 13.2 Kokoro by compose

The parent project's `docker-compose.yml` defines Kokoro under two profiles, `gpu` and `cpu`. Both use port 8880 and the same container name, `kokoro-tts`, and restart unless stopped. Only one can run at a time. The voices are the same on both; the CPU is slower. Piper has no container.

```
docker compose --profile gpu up -d
docker compose --profile cpu up -d
```

### 13.3 The server in a container

A Dockerfile (Node 22 slim) and a `deploy/` folder describe a hosted copy:
- container port 4006, published as 4016, restarted always, on its own network, behind a reverse proxy;
- Kokoro reached at port 8880 on the Docker host;
- a start script that takes the old container down, rebuilds and starts it.

As written, the image has **no Piper, no voices and no ffmpeg**. Only plain Kokoro WAV works: MP3, effects, gain and smooth speed all fail. It also has no volumes for metadata or the cache, so both are lost on every rebuild. A working image must install ffmpeg (with rubberband) and, if wanted, Piper and its voices. It must mount storage for metadata and the cache, have a health check on `/api/health`, and fail the build when a package install fails.

### 13.4 Tests

- **Cache test** (`npm test`): needs a running server. It clears the cache, makes ten clips with different voices, and expects ten misses and then ten hits.
- **Engine test** (`npm run test:engines`): needs no running server. It renders through Piper (skipped if there are no voices) and Kokoro. If Kokoro is not running, it starts a small stand-in that checks the request body. It confirms that each result is a WAV. `TEST_TEXT`, `OUT_DIR` and `KOKORO_URL` adjust it.

A rebuild should also test parameter handling, cache keys, the 503 contract, gain, smooth speed and metadata, against a temporary cache folder and a stand-in engine.

### 13.5 Suggested build order (milestones)

Each milestone ends with something usable.

**M1. Piper over HTTP.** The server, configuration, Piper voice discovery, `GET` and `POST /api/tts` in WAV, `/api/health`, `/api/voices`, error answers.
Exit: a GET in a browser plays a sentence.

**M2. MP3 and cache.** ffmpeg encoding, cache keys, the response headers, statistics, clearing, a size limit.
Exit: a repeated request says `X-Cache: HIT`.

**M3. Kokoro.** The registry, default voice rules, voice list refresh, the 503 `engine_down` contract, the probe, the install script and compose file.
Exit: callers switch engine only by changing the voice id, and stopping the container gives a clear 503.

**M4. Sound.** Text preparation, effects, smooth speed, correct WAV headers.

**M5. Voice metadata.** The file, the four endpoints, gain, hidden voices, the `gainDb` preview.
Exit: the reader's audition page works fully.

**M6. Load and safety.** Shared identical renders, per-engine limits, time limits, parameter checks, loopback and origin rules.
Exit: 50 requests at once neither crash the server nor delay a live sentence badly.

**M7. Test page, launcher and deployment.** Plus Socket.IO, only if a caller needs it.

---

## 14. Known oddities not to copy

**Audio and voices**
- **Volume does nothing.** It is documented, accepted and part of the cache key, but never applied.
- **Kokoro's voice list loads only once,** at startup (4.3). Start order therefore decides whether pickers show Kokoro voices.
- **The wrong voice can be cached.** With Kokoro disabled, a request for a Kokoro voice is spoken by Piper's default voice, labelled in `X-Voice` as the requested one, and cached under that name. It is still served after Kokoro is turned back on. Return an error for an unavailable voice, or report and cache the voice really used.
- **An unknown voice is a 500,** because it is passed to Kokoro and refused there. Use 400 with a clear message.
- **Voice order is wrong.** The sort means to list female voices first, but treats their rank of zero as missing. Male voices come first, and female and unknown voices tie.
- **The Piper sample rate is assumed** to be 22,050 Hz, so 16,000 Hz voices play too fast.
- **"Not running" may mean "slow".** A long text on the CPU that passes 30 s gets the same `engine_down` answer as a stopped container.
- **Smooth speed at or below 1.5× stores a duplicate.** The sound is identical, but the cache key differs.

**Safety**
- **The server kills whatever holds its port at startup.** Its fallback method also matches programs merely connected to that port, so it can kill a caller. Fail with a message instead.
- **Some requests can crash the process.** A socket `tts` event with no payload, or a POST whose `effects` or `speed` is a specially shaped object, raises an error outside the error handling. An ffmpeg or Piper process that exits early can do the same through its input pipe.
- **A note posted to an id such as `__proto__`** alters every object in the process until restart.
- **Full disk paths are exposed** by `/api/config`, and Piper model paths by the socket's `voices:list`, although the HTTP voice list removes them on purpose.
- **Voice metadata is kept in version control** and copied into the container image, although it holds personal notes.

**Operations**
- **`npm test` clears the real cache** on the live server's port.
- **`TTS_PORT` does not move the server.** The launcher uses it for its own checks but does not pass it on, although the notes say it works. The server reads `PORT`.
- **The library backend looks for this server in its old folder name.** Since the folder was renamed, its start route answers "not found", and its restart route refuses, or reports success without starting anything.
- **Container names disagree.** The compose file calls both Kokoro containers `kokoro-tts`; the library backend expects the CPU one to be `kokoro-tts-cpu`. A CPU container made by compose is therefore reported as GPU.
- **An older start script in the parent project** clears ports by name pattern and port number. Use `startup-ui.sh`.
- **The container copy cannot do MP3 or Piper** (13.3), and its package install hides failures. Its compose file also mounts a shared folder that nothing uses.

**Documentation**
- **The README is out of date.** It calls Piper the default engine and Kokoro optional, while the code enables Kokoro and uses a Kokoro default voice. It leaves out effects, smooth speed, gain, metadata, `engine_down` and half the headers, says the default voice is "the first available", and shows a model path in the voice list.
- **The project notes say the server does not answer `/`.** It does, with the test page.
- **HTTP and socket requests have separate copies of the same logic,** which have already drifted apart (8.8).
- **An unneeded `crypto` package is installed.** The function it names is built into Node.
